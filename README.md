# Job Scanner

Every morning at 07:00 this reads the careers pages of more than 400 tech companies in Israel, checks each new role against what I'm looking for, and emails me only the ones worth opening. If nothing is, there is no email.

I built it for my own search: GTM engineering, SDR/BDR and sales or marketing operations roles, mostly at cyber and AI companies.

It handles the refreshing. I still have to pass the interview.

<img src="docs/digest.png" alt="Example email with three fictional roles: a GTM Engineer marked Stretch, a Sales Development Representative marked Good fit, and one role that needs a decision" width="560">

*The real email layout, with fictional companies and roles.*

## How it works

1. **Collect.** Read open roles straight from the employers' hiring systems (Greenhouse, Lever, Ashby, Comeet and others), not from job boards.
2. **Rule out.** Plain code drops the obvious misses first: too many years required, wrong function, wrong location. This costs nothing.
3. **Assess.** Claude reads what is left and returns the fit, the gaps and the exact line about experience.
4. **Send.** Roles I already applied to or already saw stay out. The rest arrive as one short email.

Built with n8n, JavaScript, Google Sheets, the Claude API and Gmail.

## Is it any use?

From 2 November to 24 December 2026 it ran on 52 of 53 mornings. It looked closely at about 600 roles, ruled out most of them without using the model, and sent 25 emails with 40 roles between them. The model cost for all of it was $2.50.

## What I learned

**Check what never reaches the inbox.** The emails looked fine for weeks. Then I found a GTM Engineer role on my own, and saw that the scanner had hidden it because it asked for "2+ years". The limit was right and the way it was applied was wrong. Reviewing what gets filtered out taught me more than reviewing what gets sent.

**A job that disappears is not always closed.** Feeds break, move and return half a list. The scanner separates "removed" from "could not read", and tells me only when something new breaks.

## What it doesn't do

It doesn't cover every company, and some careers sites block automated reading, so those are paused rather than worked around. It doesn't apply for me. A fit score is a way to sort the list, not a prediction.

## My part

I decide what it looks for, review what it recommends and what it hides, and decide what changes. Claude writes the code, and Codex reviewed the main releases.

## In this repo

The code here is the first public version, from September 2026. The live one has moved on since, and [current status](docs/current-status.md) lists the differences.

- [Run the reference version](docs/reference-setup.md), with an offline test that needs no accounts.
- [Notes on reading hiring systems](docs/ats-feeds.md), the part most useful to anyone building something similar.
- [Scoring prompt template](scoring_prompt.example.md).

[MIT](LICENSE)
