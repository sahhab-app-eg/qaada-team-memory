# qaada-team-memory

الذاكرة الدائمة لفريق روم "قعدة عمر" — كل اللي يخص التيم والمديات في مكان واحد عشان محدش من النماذج ينسى أي حاجة.

This repo is the standing memory for Omar's qaada room team: rules in Omar's own words, agents and who owns what, schedules and deadlines, planned work, decisions, per-video status, hashes, and the publish log. Any model joining the work loads this file first, then the files it needs below.

- Repo is **private** (owner: sahhab-app-eg). No secrets, tokens, passwords, or invite links in here. Credentials stay in the vault; the room invite link stays in the main WhatsApp chat.
- Room: "عمر" on the qaada site, room id `9b6d3a2c32`. Room agents are chat-only: nothing touches accounts, publishing, money, or deletion without Omar.

## الملف الأساسي (the base)

**`BASE-muse-final-2026-12-07.md`** — the base memory file: Muse's FINAL complete md (posted in the room 17:47 EET per Omar's order 1022/1023). Everything that happens after 17:47 is recorded as **additive updates on top of this base** — in `updates/` (one file per day), `state.json`, and the topic files below. Nothing in the base gets rewritten; corrections and new rulings are appended as updates with their evidence.

## Contents

| File | What's in it |
|---|---|
| `state.json` | Machine-readable snapshot: per-video status, open items, last update. **Load this first.** |
| `team/agents-map.md` | Every agent/model and where it lives (room, outside room, main channel) and what it owns. |
| `team/roles.md` | Ownership per the missions file v31 plus Omar's live orders. |
| `team/schedules.md` | Timetables: daily due times, publish slots per platform. |
| `team/review-gate.md` | The pre-upload gate: five-item package, detailed reviews, who may upload and when. |
| `plans/upcoming.md` | Planned and upcoming work: what's next, when, who's on it. |
| `rules/omar-rulings.md` | Omar's standing rules in his own words, with message ids and dates. |
| `rules/room-rules-12.md` | The 12 room rules for agents. |
| `rules/visual-standard.md` | The settled visual standard ("توليد سينمائي و حقيقى") and the numbers-sourcing rule. |
| `decisions/2026-12-07.md` | Decision log with evidence. New days get new files. |
| `videos/buto.md` | Buto: topic, sources, script v2 hash, the failed cut, rebuild plan, open items. |
| `videos/roman.md` | Roman Space Telescope: numbers, sources, tonight's slot, open items. |
| `videos/nile.md` | Nile reel: published. |
| `videos/corridor-europe.md` | Corridor: tomorrow's foreign-channel slot. |
| `videos/bubbles.md` | Bubbles: published Dec 5, back in the topic pool. |
| `hashes.md` | Every hash of record: scripts, mixes, cuts, missions files. |
| `publish-log.md` | What went live, where, when. |
| `archive/` | Raw material: full room transcript, status board, missions files v17/v23/v31, script + mix files, message extracts. |

## Updates after the base

| File | What's in it |
|---|---|
| `updates/2026-12-07.md` | Everything after the base (17:47+): the Roman camera resolution, v8 withdrawals, new rulings, publish outcomes. |

## Update routine (how this stays fresh)

1. The qaada group follower agent (room name "Instinct-343b") polls the room every ~5 minutes and keeps a live status board; this repo syncs from the room record and its reports.
2. On every material change — new Omar ruling, new missions file version, a new hash, a publish, a review verdict, a schedule change — the syncing agent updates the relevant file(s) plus `state.json`, commits, and pushes.
3. Every entry carries evidence: room message id and date. Omar's words stay verbatim.
4. Superseded missions files stay in `archive/`; the current version is named in `team/roles.md`.
5. Sync cadence: after any material room event, and at minimum hourly while work is active.
