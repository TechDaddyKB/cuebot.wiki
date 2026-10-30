# Command line options

| Option | What it does |
| --- | --- |
| `--minimized` | Start hidden in the tray (minimized when there is no tray). Same as Settings > General > Start minimized. |
| `--headless` | No window at all: everything else runs and the log goes to the console and the log file. Ctrl+C, SIGTERM or SIGHUP shuts down cleanly. No display is needed, so Cuebot can run on a server. |
| `--data <folder>` | Use this data folder instead of the default (see [[Backups and Your Data]]). Overrides `CUEBOT_DATA`. |
| `--reset-window` | Forget the saved window size and position. |
| `--backend=wayland` / `--backend=x11` | Linux only: choose the display system (see [[Linux]]). |
| `--help` | List the options. |

Streamer.bot-style `/headless` and `/resetwindow` work too.

## Environment variables

| Variable | What it does |
| --- | --- |
| `CUEBOT_DATA` | Data folder (same as `--data`). |
| `CUEBOT_BACKEND` | Linux display system, `wayland` or `x11`. |
| `CUEBOT_WAYLAND_TIMEOUT` | Seconds to wait for a Wayland window before falling back to X11 (default 20). |

## One Cuebot per data folder

Starting Cuebot again while it runs brings the running window to the front and exits (a headless instance ignores it),
so two copies can never write the same files. Copies with different data folders can run side by side.
