# Current status

**Last checked: 24 December 2026.** Numbers come from the run log of the live system on that day.

## Where it stands

| | |
|---|---|
| Schedule | Every day at 07:00 Israel time |
| Companies tracked | 425 active sources |
| Read in full on the last check | 423 of 425 |
| Open roles stored | about 4,500 in Israel or remote |
| Model cost | capped at $2 a run; most days are a few cents |
| Email | only when a role is worth opening |

## What changed in December 2026

- **Two years is no longer a hard no** for GTM, SDR/BDR and sales, revenue or marketing operations roles. They arrive marked "Stretch", with the exact line from the posting.
- **A shorter, focused email.** GTM engineering first, then SDR/BDR at cyber, AI and growth companies, then operations, then marketing. Roles outside that list never trigger an email.
- **Closed roles leave the list.** A role that its employer has not listed for a week is closed, even when many disappear together.
- **Quiet failures are reported.** A board that suddenly answers "no jobs" usually means the company moved. It is now flagged once instead of passing as a normal day.
- **Wider coverage.** Eleven companies added and three moved to their current boards.

## Known gaps

- 28 sources are paused. Most are Workday sites that started asking automated visitors to pass a security check in December; the scanner respects that and does not try to get around it.
- Some companies publish jobs only on LinkedIn or on pages the scanner cannot read.
- A few dozen companies have no category yet. Their SDR/BDR roles arrive as "needs your call".

## Live system and public code

The code in this repo is the first public version from September 2026. It covers five hiring systems and a simpler scoring step. The live system also handles five more hiring systems and plain careers pages, keeps a history of applications, runs the eligibility rules before the model, and limits spending per run. It has not been published as a clean export yet.
