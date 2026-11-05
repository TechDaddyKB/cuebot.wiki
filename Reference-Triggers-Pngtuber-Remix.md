# PNGTuber Remix triggers

*Also on the [Cuebot Docs site](https://techdaddykb.github.io/cuebot/reference/triggers/pngtuber-remix/).*

![Adding a trigger: on the Actions page, click + Trigger and search for it](https://techdaddykb.github.io/cuebot/assets/screens/actions-trigger-picker.png)

## Connected

Runs when Cuebot connects to PNGTuber Remix.

**Variables you get**

| Variable | What it holds |
| --- | --- |
| `%pngtuberRemix.host%` | The computer PNGTuber Remix runs on |
| `%pngtuberRemix.port%` | The port number it uses |

<small>Type id: `pngtuberRemix.connected`</small>

## Disconnected

Runs when the connection to PNGTuber Remix drops, for example because you closed it or pressed Stop in its WebSocket tab.

**Variables you get**

| Variable | What it holds |
| --- | --- |
| `%pngtuberRemix.host%` | The computer PNGTuber Remix runs on |
| `%pngtuberRemix.port%` | The port number it uses |
| `%reason%` | Why it dropped |

<small>Type id: `pngtuberRemix.disconnected`</small>
