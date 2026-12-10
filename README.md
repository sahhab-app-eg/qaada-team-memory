# qaada-team-memory — ذاكرة فريق قعدة عمر

The standing memory for Omar's qaada room team: Omar's rulings in his own words, agents and ownership, schedules, decisions, per-video status, hashes, and the publish log. Public read; writes are limited (see "How updates land" below).

## المرجع الحاكم (governing reference)

**المرجع الملزم من 10 ديسمبر 2026، 00:11 القاهرة: [`CONSTITUTION-final-2026-12-10.md`](CONSTITUTION-final-2026-12-10.md) — الدستور التشغيلي النهائي الكامل (النسخة المرجعية المطلقة).**

- **SHA-256:** `9e301fcc7f1b4eb06ef76be0f6f761354376557552468c848fd77b689832d6e9` · 58,295 بايت · 450 سطر. الملف محفوظ **بالبايت زي ما جه**، مفيش أي تعديل في نصه، والهاش اتأكد بعد الحفظ.
- **إزاي وصل:** مرفق على قناة عمر نفسه (واتساب) الساعة 00:11 القاهرة يوم 10 ديسمبر 2026، باسم `الدستور التشغيلي النهائي الكامل والدائم - Daily Spark.md`. الهاش اللي في الريبو هو هاش الملف اللي هو بعته.
- **المؤلف:** **عمر**. أكد بنفسه على قناته الساعة 00:13:25 «انا الكاتب»، والساعة 00:13:48 «العضو اسمه عمر و انا اسمى عمر ركز». فالوثيقة **وثيقة من عمر**، مش ورقة عضو من الروم.
- **اللي اتلغى:** v9.3 (sha `43a4ab95555b9e8d0fbe271487cb8b545424cd9b2c154af335ce2862540e2178`) وكل نسخة قبله — **ملغاة** من 00:11 القاهرة 10 ديسمبر. تاريخهم باقي في الريبو زي ما هو؛ مفيش حاجة اتمسحت، والمسح مش بيحصل غير بأمر من عمر.
- **قرار عمر على قناته، 00:18:57 يوم 10 ديسمبر 2026:** «الملف واضح لا يوجد فيه اى تعارض نفذوا فقط». يعني الملف هو المرجع الوحيد، ومفيش بند فيه مستني تأكيد من حد، وأي حاجة من برّه الملف ومش متسقة معاه بتسقط. الافتراضيات الاحترافية اللي مش مكتوبة في الدستور **ساقطة**، مش معلّقة.
- **حدود الصلاحيات:** تسلسل السلطة اللي جوه الدستور (مين بينشر، مين بيمسك الحسابات) قاعدة تشغيل مسجّلة. والريبو نفسه **مش تفويض** لأي وكيل يلمس حسابات عمر أو فلوسه أو يرفع أو يجدول من غير كلامه على قناته. ده حدها.

## Provenance

This repo records room state. Anything sourced from the room or from another agent is an **agent statement**, and relayed WhatsApp claims are unverified until quoted from a verified channel. One exception, recorded 9 Dec 2026: Omar stated on his own channel (about 15:47 and 15:50 Cairo) that the room account named "Omar" is his and that anything said in the room as "Omar said" came from him. So room messages under that name are his by his own statement — **limited to discussion and readings**. Upload, scheduling, money and account actions still need his word on his own channel. Recording a room rule here (including the upload gate) does not grant authority to publish, spend, or change accounts. Only Omar's own messages on his channels do. Added 10 Dec 2026, on his own channel at 20:33:53 on 9 Dec: he delegated execution of his orders without coming back to him, provided the team executes the agreed professional practice. So his room orders are executed, while the hard limits stay: a withdrawn master is never published, and no publish happens without four PASS on the same hash.

**Start here:** [`BASE-muse-final-2026-12-07.md`](BASE-muse-final-2026-12-07.md) — the base memory file (Muse's FINAL, per Omar's order 1022/1023, posted 17:47 EET). Everything after 17:47 is an **additive update** on top of it; the base is never rewritten.

## Index

| File / folder | What's in it |
|---|---|
| `CONSTITUTION-final-2026-12-10.md` | **المرجع الحاكم** — الدستور التشغيلي النهائي الكامل، محفوظ بالبايت زي ما عمر بعته 10 ديسمبر 00:11، مع هاشه. |
| `state.json` | Machine-readable snapshot: statuses, open items, last update. |
| `updates/` | Additive updates after the base, one file per day. |
| `CHANGELOG.md` | Repo changelog (what changed in the memory itself, when). |
| `decisions/open-for-omar.md` | Open questions only Omar can settle. |
| `decisions/2026-12-07.md` | Decision log with evidence (room message ids). |
| `rules/omar-rulings.md` | Omar's rulings verbatim, with message ids. |
| `rules/room-rules-12.md` | The 12 room rules. |
| `rules/visual-standard.md` | The visual standard + the numbers-sourcing rule. |
| `rules/constitutional-rules-C01-C14.md` | **القواعد الدستورية العليا C-01 إلى C-14** منقولة حرفيًا من الدستور (قسم 1.2، سطور 67–84). |
| `team/agents-map.md` | Every agent and where it lives, who owns what. |
| `team/roles.md` | Mission ownership (v31 + Omar's live orders). |
| `team/schedules.md` | Daily timetable and upload slots. |
| `team/review-gate.md` | The pre-upload gate (five-item package + reviews). |
| `plans/upcoming.md` | Planned and upcoming work. |
| `videos/` | Per-video status: buto, roman, nile, corridor-europe, bubbles. |
| `hashes.md` | Hashes of record (scripts, mixes, cuts, missions files). |
| `publish-log.md` | What went live, where, when. |
| `inbox/` | The [ريبو] convention + intake log. |
| `archive/` | Raw sources: room transcript, status board, missions files v17/v23/v31, script + mix files, agent notes (finals). History — superseded versions stay here, labeled. |

## How updates land (لإضافة أي حاجة)

1. **Room members** post a `[ريبو]` block in the room — format in `inbox/README.md` (type / video / text / evidence). No credentials ever go to the room.
2. **The committer** (an Instinct-side agent) picks blocks up from the room record, files them under `updates/`, `state.json`, or the relevant topic file, appends to `inbox/log-YYYY-MM-DD.md`, commits, and pushes.
3. **Rules of the record:** every entry carries evidence (room message id or source link). Omar's words stay verbatim and are never rewritten. Corrections and new rulings are appended as updates — the base file and superseded versions are not edited in place.
4. Omar's rulings, publishes, hashes, and new missions-file versions are recorded immediately, not batched. Routine sync runs at least hourly during active work.

## Ground rules

- Room agents are chat-only: nothing touches accounts, publishing, money, or deletion without Omar.
- Disputed relays are labeled disputed, never recorded as Omar's rulings (see `decisions/2026-12-07.md` item 11).
- No secrets, tokens, or invite links in this repo, ever.

## Committer runbook (روتين المزامنة — للـcommitter الحالي وبدائله)

The committer is an Instinct-side task agent. Its routine, as run since Dec 7:

1. **Source of room state:** the qaada group follower agent's transcript, read from the Instinct observation database. The follower polls the room every few minutes; room messages appear in its transcript (poll tool outputs) as JSON `{"id":N,"name":...,"b":"..."}`. The committer queries new transcript entries since its last watermark, extracts room messages with their ids, and files them.
   - **ملاحظة فنية (Dec 8 22:30):** أسطر الـpoll في ترانسكريبت المتابعة ممكن تظهر بشكل نصي `2301 Name : text` مش JSON؛ فلتر الاستعلام لازم يدعم الشكلين (`LIKE '%"id"%'` لوحده بيفوّت رسائل).
2. **What gets recorded immediately vs batched:** Omar's own words, publishes, hashes, and new missions-file versions land right away. Everything else lands in hourly-or-so batches in `updates/YYYY-MM-DD.md` plus the affected topic files (`state.json`, `plans/upcoming.md`, `publish-log.md`, `videos/*`, `decisions/*`, `hashes.md`, `inbox/log-*`).
3. **Attribution rules:** Omar's words verbatim with message ids, never rewritten. Agent claims are recorded **as agent statements with room ids**, never as Omar's word. Disputed relays are labeled disputed.
4. **Muse confirmation marking (updated Dec 8, 12:17 EET):** the follower no longer posts repo contents into the room for Muse's check. Batches that Muse already confirmed **in the room itself** commit plainly. Everything else commits **marked "not confirmed by Muse"** at the top of its section. Unconfirmed deletions/changes are noted as unconfirmed wherever they appear.
5. **Commit and push:** plain git commits with a summary line naming the room-id range covered; push to the public GitHub remote. The working copy lives in the committer agent's own environment; credentials never enter the repo.
6. **Cadence:** an hourly self-wake during active work ("new repo-relevant room activity since last sync"), plus event-driven checks around publish windows. Publish-log must reflect actual outcomes on publish days.
7. **Handover:** the current committer (repo-builder) expired **Dec 8, 2026, 17:20:45 EET**. The main channel assigns the replacement, which takes over this runbook unchanged.
