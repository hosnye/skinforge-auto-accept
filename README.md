# SKINFORGE Auto Accept

A [Pengu Loader](https://github.com/PenguLoader/PenguLoader) plugin that auto-accepts League of Legends ready-checks. Inspired by [Bocchi](https://github.com/hoangvu12/bocchi) and built to behave the same way: poll the LCU gameflow phase, wait 2 seconds, re-verify the phase, then accept.

## Features

- **Auto-accept any ready-check** — works for all matchmade queues (Normal, Ranked, ARAM, TFT, Arena, etc.)
- **In-lobby toggle button** — a small pill-styled toggle in the lobby header, next to the open-party toggle
- **Persistent setting** — uses Pengu's `DataStore` with `localStorage` fallback; remembers state across restarts
- **2-second delay + phase re-verification** — avoids accidental accepts if the phase changes mid-delay (matches Bocchi's behavior exactly)
- **Self-contained** — no external dependencies, no settings file, no configuration

## How it works

| Step | What happens |
|---|---|
| 1 | Plugin polls `GET /lol-gameflow/v1/gameflow-phase` every 1 second |
| 2 | When phase becomes `"ReadyCheck"` and the toggle is ON, start a 2-second timer |
| 3 | After 2 seconds, re-fetch the phase. If it's still `"ReadyCheck"`, call `POST /lol-matchmaking/v1/ready-check/accept` |
| 4 | If the phase changed (e.g., someone else declined), skip the accept |

A `MutationObserver` waits for the lobby DOM to render (`data-screen-name="rcp-fe-lol-parties"`) and inserts the toggle into `.lobby-header-buttons-container`.

## Install

1. Install [Pengu Loader](https://pengu.lol/) for League of Legends.
2. Copy this plugin into your Pengu plugins directory:

```
<League folder>/Pengu Loader/plugins/SKINFORGE-AutoAccept/index.js
```

3. Restart your League client. The **AUTO ACCEPT** toggle appears in the lobby header (top-right of the lobby area, next to the open-party toggle).

## UI

- **Dark pill** with a small status dot and the label `AUTO ACCEPT`
- **Gray dot** = off
- **Glowing green dot + brighter border** = on
- Click anywhere on the pill to toggle

## Notes

- The toggle currently only renders in the standard SR/Normal lobby (`rcp-fe-lol-parties`). The accept logic still works globally regardless of which lobby you queue from — once enabled, it auto-accepts in TFT, ARAM, Arena, and any other matchmade mode.
- If you want the toggle in additional lobby screens (TFT, ARAM), open an issue with the `data-screen-name` and class names from that lobby.

## License

MIT — see [LICENSE](LICENSE).
