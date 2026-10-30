# Donations and integrations

Everything here is under **Apps** in the left rail. Keys and tokens you enter are stored encrypted, masked on screen and
never written to the log.

## Donations

**Apps > Donations** connects tip and donation services. Tips become triggers, activity feed items, credits and spoken
events.

| Service | How to connect |
| --- | --- |
| Streamlabs | Paste your Streamlabs socket API token. |
| StreamElements | Paste your StreamElements JWT token. |
| TipeeeStream | Paste the API key from your TipeeeStream account's API page. |
| Pally.gg | Paste your Pally.gg API key. |
| DonorDrive (Extra Life and other charities) | Enter your participant or team. |
| TreatStream | Click **Sign in with TreatStream** and approve Cuebot in your browser. |

## Webhooks

**Apps > Webhooks** receives webhooks from **Ko-fi**, **Patreon**, **Throne**, **Fourthwall** and **Shopify**, and
**custom webhooks** from anything else that can send one. Each turns into triggers.

Services on the internet cannot reach your computer directly. The optional **webhook relay** is a small Cloudflare
Worker that you deploy to your own free Cloudflare account; it receives the webhooks and passes them to Cuebot, holding
them while Cuebot is offline. Deploy it with `relay/setup.ps1` (Windows) or `relay/setup.sh` (Linux) from the Cuebot
source; see [relay/README.md](https://github.com/TechDaddyKB/cuebot/blob/main/relay/README.md).

## Apps and services

**Apps > Apps & devices** connects other apps on your computer and online services:

| Integration | What it does |
| --- | --- |
| VTube Studio | Trigger hotkeys and expressions, move the model; model and hotkey events as triggers. |
| Voicemod | Switch voices and play sounds. |
| Crowd Control | Viewer effects as triggers. |
| StreamLoots | Card redemptions and chests as triggers. |
| Pulsoid, HypeRate | Your heart rate as a value and a trigger. |

Elgato lights, GoXLR and Wave Link are covered in [[Stream Apps and Devices]].

## Cuebot's own servers

**Apps > Servers** runs local servers other tools can use: a WebSocket server (compatible with Streamer.bot's
WebSocket API, so existing overlays and tools keep working), an HTTP server and a UDP server. They listen only on this
computer unless you allow your network.
