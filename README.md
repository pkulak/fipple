# fipple

fipple records meetings on Linux and turns them into a transcript and a summary. Bind `fipple toggle` to a hotkey, press it when the meeting starts and again when it ends, and a few minutes later you'll have a folder like this:

```
~/Meetings/2026/11/12/1430 Q3 planning/
├── transcript.md
├── summary.md
└── assets/
    ├── mic.ogg
    ├── desktop.ogg
    ├── mic.json
    └── desktop.json
```

It records your default microphone and default output as two separate tracks so the transcript can tell your words from everyone else's. Transcription, titling, and summarizing go through [OpenRouter](https://openrouter.ai), so there are no local models to download, but you need an OpenRouter account. PipeWire is required.

## Setup

### Home Manager

The flake provides a Home Manager module that installs `fipple` (bundled with `pw-record`, `ffmpeg`, and `ffprobe`) and runs the daemon as a systemd user service:

```nix
{
  inputs.fipple.url = "github:pkulak/fipple";
}
```

```nix
{
  imports = [ inputs.fipple.homeManagerModules.default ];
  services.fipple = {
    enable = true;
    settings.api_key_command = "cat /run/agenix/openrouter";
  };
}
```

`services.fipple.settings` generates `~/.config/fipple/config.toml` and restarts the daemon when it changes. Because the generated file lives in the world-readable Nix store, point `api_key_command` at a secret file rather than putting your key inline.

### Cargo

Install the binary (requires Clang and version 2 of PulseAudio's [webrtc-audio-processing](https://gitlab.freedesktop.org/pulseaudio/webrtc-audio-processing) development package):

```sh
cargo install --git https://github.com/pkulak/fipple
```

If your distribution only ships version 1 of `webrtc-audio-processing`, build it from source instead (also requires Meson and Ninja):

```sh
cargo install --git https://github.com/pkulak/fipple --features bundled
```

Make sure `pw-record`, `ffmpeg`, and `ffprobe` are installed, write `~/.config/fipple/config.toml` with at least `api_key_command`, then copy [`fipple.service`](fipple.service) to `~/.config/systemd/user/` and enable it:

```sh
systemctl --user enable --now fipple
```

## Usage

All client commands talk to the running daemon.

| Command | What it does |
| --- | --- |
| `fipple toggle` | Starts recording, or stops if one is already running (best for a hotkey) |
| `fipple start` | Starts recording; errors if one is already running |
| `fipple stop` | Stops recording and queues the meeting for processing; errors if nothing is recording |
| `fipple status` | Shows the current recording, active processing job, queue, and failed meetings |
| `fipple process <dir>` | Re-queues a meeting folder for processing |

A few things to know:

- Recordings shorter than 30 seconds are discarded as accidental hotkey presses.
- Desktop notifications report recording and processing status, plus periodic reminders while recording.
- Each track is uploaded in a single OpenRouter request, which caps meetings at roughly 2 hours 15 minutes.
- If processing fails, the folder keeps its start-time name (like `1430`) and the audio stays intact. The daemon retries unfinished folders on restart, or you can run `fipple process <dir>` right away—completed steps are skipped so you won't pay for the same transcription twice.

## Configuration

The daemon reads `$XDG_CONFIG_HOME/fipple/config.toml` (default `~/.config/fipple/config.toml`) on startup and won't start without it. Restart the daemon (`systemctl --user restart fipple`) after editing it.

```toml
api_key_command = "cat ~/.config/fipple/openrouter-key"
name = "Alice"
echo_cancel = true

[reminders]
delay_minutes = 25
```

Paths can start with `~`.

| Key | Default | Meaning |
| --- | --- | --- |
| `api_key_command` | required | Shell command that prints your OpenRouter API key |
| `dir` | `~/Meetings` | Where meeting folders go |
| `name` | `Me` | Your label in the transcript and summary |
| `transcribe_model` | `microsoft/mai-transcribe-2.5` | Speech-to-text model |
| `transcribe_options` | `{ azure = { diarization = { enabled = true } } }` | Table sent as `provider.options` when transcribing each track |
| `title_model` | `google/gemini-4-hydrogen` | Chat model for the title |
| `summary_model` | `google/gemini-4-neon` | Chat model for the summary |
| `echo_cancel` | `false` | Cancel speaker echo out of your mic track; see [Using Speakers](#using-speakers) |
| `on_finished` | none | Executable to run after each meeting is processed; see [Post-Processing Hook](#post-processing-hook) |
| `summary_instructions` | none | File of extra instructions appended to the summary prompt (e.g. team names, language) |
| `title_instructions` | none | File of extra instructions appended to the title prompt |
| `reminders.enabled` | `true` | `false` to disable recording reminders |
| `reminders.delay_minutes` | `10` | Minutes before the first reminder |
| `reminders.interval_minutes` | `10` | Minutes between subsequent reminders |
| `auto_record.script` | none | Executable polled to start and stop recordings; see [Automatic Recording](#automatic-recording) |
| `auto_record.interval_seconds` | `5` | Seconds between polls |
| `auto_record.stop_delay_seconds` | `15` | Seconds the script must report no meeting before stopping |
| `auto_record.auto_start` | `true` | `false` to only auto-stop recordings you started manually |

`transcribe_options` enables speaker labels, and every provider configures them differently. If you change `transcribe_model`, you MUST set `transcribe_options` to match the new provider, or transcription will fail or lump everyone else together as `Them`.

### Using Speakers

If you use speakers instead of headphones, your microphone picks up everyone else and their words show up twice in the transcript. Set `echo_cancel = true` to strip the desktop track out of your mic track before transcribing. Your call app must play through your default output so fipple captures it.

### Post-Processing Hook

Set `on_finished` to an executable to act on finished meetings (for example, copying `summary.md` into your notes). fipple runs it with the finished meeting folder as both its working directory and `$1`, and waits for it to exit before processing the next meeting.

```sh
#!/bin/sh
cp summary.md ~/Notes/Meetings/"$(basename "$1")".md
```

### Automatic Recording

Set `auto_record.script` to an executable that checks whether you're in a meeting: exit `0` for active, `1` for inactive, anything else is logged and ignored.

```sh
#!/bin/sh
niri msg -j windows | jq -e 'any(.title == "Zoom Meeting")'
```

fipple only acts on state changes:

- Flipping from `1` to `0` starts a recording (unless `auto_record.auto_start = false` or one is already running). Stopping manually won't restart during the same meeting.
- Staying at `1` for `auto_record.stop_delay_seconds` stops the recording. Recordings you started manually without the script ever returning `0` aren't auto-stopped.
