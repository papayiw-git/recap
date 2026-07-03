# Recap: Stand-up Notes

[English](README.md) | [ภาษาไทย](README.th.md)

Recap is a working stand-up notes prototype. You jot short work notes during the day, then Recap turns them into a ready-to-report stand-up summary with Yesterday, Today, and Blockers sections.

Repository: https://github.com/papayiw-git/recap  
Release: https://github.com/papayiw-git/recap/releases/tag/v0.1.0

> Status: functional prototype. Both `Recap.dc.html` and `Recap Direction B.dc.html` are working single-flow apps. `Recap Frames.dc.html` is a presentation overview that imports the main component states.

## Screenshots

![Recap design overview](screenshots/recap-design-overview.png)

| Direction A | Direction B |
| --- | --- |
| ![Recap Direction A](screenshots/recap-direction-a.png) | ![Recap Direction B](screenshots/recap-direction-b.png) |

## Deliverables

| File | Purpose | Required to run |
| --- | --- | --- |
| `Recap.dc.html` | Direction A, a working app with sidebar navigation, quick capture, summary, history, empty, and error states. | Yes |
| `Recap Direction B.dc.html` | Direction B, a working app with top-tab navigation, report-first layout, LINE-style summary preview, and the same core logic. | Optional |
| `Recap Frames.dc.html` | Presentation overview of major states for design review and handoff. | Optional |
| `support.js` | Runtime required by the `.dc.html` files. Keep it in the same folder. | Yes |
| `README.md` / `README.th.md` | English and Thai documentation. | No |

## Core Features

- Capture quick notes with text, status, and optional project.
- Use status chips: Done, In progress, Blocked, and Up next.
- Build the stand-up summary automatically from notes.
- Copy the summary, download it as `.txt`, or use a mocked LINE send flow.
- Search and review note history grouped by day.
- Switch between English and Thai, with the choice saved in `localStorage`.

## How To Run

1. Keep the `.dc.html` files and `support.js` in the same folder.
2. Open `Recap.dc.html` or `Recap Direction B.dc.html` in a modern browser.
3. For reliable font/runtime loading, serve the folder with a static server.

## Data And Mock Contract

Notes are the source of truth. A note has this shape:

```json
{ "id": "...", "ts": "ISO date", "tag": "done|doing|blocked|next", "project": "...", "text": "..." }
```

The stand-up summary is derived from notes with simple date and status rules. Data is stored in localStorage under `recap.notes.v3` and `recap.lang.v1`.

The following parts are simulated:

- LINE send is a mock state and toast, not a live Messaging API or LIFF integration.
- There is no auth, account, team sync, or backend.
- Data lives only in the current browser.

## License

MIT License. See [LICENSE](LICENSE).
