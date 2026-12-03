# Your sounds, within reach

Klicky’s desktop controls let you change the sound without leaving what you are doing.

| Desktop | Where to look | What you can do |
| --- | --- | --- |
| Windows | System tray | Pause/resume, volume, sound packs, engine/login startup, remembered audio output and retry. |
| macOS | Menu bar | Pause/resume, volume, sound packs, engine/login startup, audio-output selection, refresh and retry. |
| Omarchy 4.5+ | Klicky Bar | Pause/resume, volume, sound packs, engine/login startup, audio-output selection/retry and remembered bar placement. |
| Other Linux desktops | Optional tray, Waybar/i3blocks or terminal | Use the source-built tray on a compatible StatusNotifier host, text bar adapters, or the shared CLI. [Linux tray guide](https://github.com/Muneer320/klicky/blob/master/docs/LINUX_TRAY.md). |

## Pause, mute or stop?

**Pause** silences playback while keeping the engine available. **Mute** sets volume to zero. **Stop** shuts down the engine. Choosing login startup controls the next login, rather than your current pause state.

Quitting a desktop helper and stopping the engine are separate actions where the menu offers them.

## Find your platform’s details

- [Windows tray and installation](https://github.com/Muneer320/klicky/blob/master/docs/WINDOWS.md)
- [macOS menu bar](https://github.com/Muneer320/klicky/blob/master/docs/INSTALLATION.md#macos)
- [Klicky Bar setup, placement and removal](https://github.com/Muneer320/klicky/blob/master/docs/OMARCHY.md)
- [CLI commands and status](https://github.com/Muneer320/klicky/blob/master/docs/CLI.md)

On Omarchy, use one bar integration at a time. The older toggle offers start/stop only; Klicky Bar provides the fuller popup. Its [official marketplace listing](https://plugins.omarchy.org/plugin.html?id=io.github.muneer320.klicky-bar) requires the Klicky engine installed separately.

## Where does the audio go?

From v0.8.0, Klicky can follow the system default or remember a separate WASAPI, Core Audio or PulseAudio/PipeWire-Pulse output. Choosing a route affects Klicky alone. A disconnected remembered device stays selected and silent; reconnect it, choose another output or use Retry. Recovery preserves manual Pause. ALSA-only fallback supports the system default, without enumeration or selection. See the [audio CLI](https://github.com/Muneer320/klicky/blob/master/docs/CLI.md#audio-output-controls). If sounds feel delayed, compare laptop speakers or a wired output with Bluetooth.

Want different sounds? Read the [custom sound-pack guide](https://github.com/Muneer320/klicky/blob/master/docs/SOUND_PACKS.md). For a problem, start with [Troubleshooting](https://github.com/Muneer320/klicky/blob/master/docs/TROUBLESHOOTING.md) or [Q&A](https://github.com/Muneer320/klicky/discussions/categories/q-a).

[Back to the wiki home](https://github.com/Muneer320/klicky/wiki)
