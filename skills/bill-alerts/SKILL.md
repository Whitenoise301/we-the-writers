---
name: bill-alerts
description: >-
  Use this when the user wants to follow bills in Congress or their own state
  legislature, get a weekly bill digest, ask what is in a bill ("what's in HR
  1234?"), see bills that may affect them, or add, remove, pause or erase what
  they follow. Also use it for agency rules open for comment, who lobbied on a
  bill, a bill's text changes, must-pass deadlines, or the weekly bill-alerts
  routine. It watches bills and drafts letters and comments; it never sends,
  files, signs or submits anything.
---
# Bill alerts

Follow federal bills and the user's state bills: weekly digest, plain-English explainers, "may affect you" bills, a letter offered per item. Uses "contact-your-representatives" for officials and letter style. Appendices: A core sources, B extra sources, C topic packs and label map, D routine prompt, E state legislature sites (50 + DC).

Plain rule: every status, vote, date, cost and quote in a digest comes from an official page opened this run; otherwise write unconfirmed beside it. Never fill a gap from memory or a guess.
## 1. Set up (first time)

One short message; user may skip anything: (1) bills by number; (2) topics, each turned into 2-5 search words shown to the user; (3) state: confirm the address on file from the letter flow ("I have you in [STATE]. Right?"), never ask for or save the street address; (4) digest day and time in the user's zone, 24-hour (e.g. Sunday 0800), confirm the zone; (5) quiet weeks: one short "no changes" line (default) or nothing; (6) plain-English summaries: if yes, ask once, one line for every item or only for new bills (default: new bills only); (7) "May affect you" (opt-in, 9), asked separately; (8) extras, off until the user says yes, offered as one list, any or none: agency rules (13), who lobbied and who funds a sponsor (14), yearly benefit numbers (12), share line, "where the money goes", officials' disclosed stock trades (16), Privacy and scams pack (Appendix C); (9) optional: the app setting "Route traffic through this computer". Say plainly: it only helps with a few government sites that block cloud traffic, it works only while their Grok Bot app is open, and they can skip it, since the bot tries official feeds and its own browser first. On from the start (say so): Heads-up block (11), big-rewrite check, takes-effect reminders (12), scam-guard line.

Then save to the follow file (2); tell the user in one line it stays private (bot's storage only, never shared or exported, no support/oppose choices). Create the routine from Appendix D via the "routines" skill: one per user (update an existing one); show day, time and what it does first. Say "show what you saved", "change it", "erase it" work any time. Run the first check now (last 7 days). First digest, always sent even if quiet weeks are skip: a short baseline with each followed bill's current status, what's scheduled next, any deadline in the next 60 days, and "Next digest: [day time]".
## 2. The follow file

`bill-alerts/follow.md` in the bot's own storage; not memory, not the vault. No secrets: no street address, phone, email, passwords, income, health details, account numbers. Officials' names and offices are public and may be saved. Sensitive anyway (follows can show health, money, beliefs, family):
- Never copy it to memory, vault, notes, another bot, shared folder, someone else's chat, or a repository.
- Exclude it, `bill-alerts/drafts/` and run notes from any template export, GitHub copy, backup or "share my setup" (only skill text may be shared).
- Never record support or oppose: no stance field; ask per letter, use for that draft, don't save. Scorecard: only "drafted [bill] [date]."
- Keep letter drafts in `bill-alerts/drafts/` only if asked; "Erase" deletes them too (8).

Format:
```
# Bill alerts follow list
state: [XX]
state_legislature_site: [URL from Appendix E]
timezone: [e.g. America/Chicago]
digest: [day] [HHMM, 24-hour]
quiet_weeks: [one-line | skip]
explainer_in_digest: [new-bills-only | all | off]
last_run: [YYYY-MM-DD HHMM]
## Officials (public, from the letter flow)
- [TITLE NAME, office, level]
## Options (extras default off; first three on)
heads_up: on
rewrite_check: on
takes_effect: on
agency_rules: [off|on] | agencies: [slugs, B1] | last_seen_rules: [doc numbers, last 4 digests]
on_the_record: [off|on]
benefit_dates: [off|on] | last_shown: [item and year]
share_line: [off|on]
spending_line: [off|on]
official_trades: [off|on]
## Bills
- [federal|state] | [number] | [short title] | [congress or session] | last_status: [text] | last_status_date: [date] | last_feed_update: [timestamp] | last_vote_seen: [roll id or none] | last_text_version: [ih, eh, enr, state v1...]
## Laws (followed bills that became law)
- [number] | [law number] | takes_effect: [date or unconfirmed] | reminded: [no|before|done]
## Topics
- [topic]: [search words]
## May affect (opt-in: yes|no). One block per household member, kept separate.
### [nickname only]
- categories: [labels only, from the 9 checklist]
- last_matched: [bill numbers, last 4 digests]
```
Missing or damaged file: say so, don't guess, ask the user to confirm what they follow.
## 3. Sources and blocks

Checked 2026-12-08; no account or sign-up. Official link for every bill. Sources: Appendix A (bills, votes, schedules, NC), B (extras), E (states). congress.gov bill pages block plain curl: read the bill facts from govinfo BILLSTATUS (Library of Congress feed), link the congress.gov page to the user.

Lookups stay private: send sources only public facts (bill number, agency, candidate name, program number, date range). Never put the user's topics, labels or words in WebSearch or any search box or parameter; download the broad official list, match on the box.

Blocked sites (403, bot check, TLS error, timeout), every run, in this order:
1. The official XML/JSON feed for the same fact (govinfo BILLSTATUS for congress.gov bill facts; chamber clerk for a state vote page).
2. The corrected URL (A, B2).
3. WebFetch.
4. The bot's own desktop browser, via a browser subagent: read-only, no sign-in. Tested 2026-12-09: the congress.gov CRS appropriations table and bill pages and ssa.gov/cola loaded in the browser after Cloudflare's check cleared on a reload. Script requests from the box or the user's PC got 403.
5. Still blocked in the browser: suggest once, in plain words (not a settings link), that the user turn on the app setting "Route traffic through this computer", which sends only the bot's desktop browser traffic out through their own computer while the app is open.
6. Still blocked: "Unconfirmed: I couldn't load [site] this run" with the official link. Never use third-party copies.
Never run scripted requests on the user's own PC for this: tests showed the same blocks. Page needs a login: say so, don't get around it. Never tick a consent box or submit a form.
## 4. The weekly check

Only what the user follows, only steps the options turn on; batch requests into a few parallel Shell calls.
1. Read the follow file; note now and the 48-hour mark.
2. Federal change check: HEAD or 4 KB range request on each BILLSTATUS file; compare `updateDate`/`last-modified` with `last_feed_update`. Only if changed fetch all: latest action and date, actions since `last_status_date`, `recordedVotes`, `textVersions`, `cboCostEstimates`, newest CRS summary. State: NC per-bill history RSS; elsewhere the bill page history table.
3. Status changes in plain words: committee action, passed a chamber (vote count if shown), sent to other chamber, to governor or President, signed, vetoed, became law (law number), died. Quote the official action text.
4. Version newer than `last_text_version` -> big-rewrite check (12).
5. Coming up: find each followed bill number in the Senate hearings feed, House floor schedule pages, state calendar or committee schedule; list only what an official page shows for it (date, time, place, link). Before the 48-hour mark -> Heads-up (11); rest -> "Coming this week." JavaScript-only or unloaded page: "schedule unconfirmed" with link. Then must-pass deadlines (11).
6. Officials' votes: for each new recorded vote on a followed bill find the user's officials in the vote file: House by Bioguide id from MemberData.xml (or last name, state, party if exactly one match); Senate by last name and state; state legislators by the state's vote page. Report "Yea", "Nay", "Present" or "Not voting" as shown, with date and link; no certain match -> "unconfirmed". `official_trades: on` -> add the disclosure line (16).
7. New bills on followed topics: federal, scan the govinfo new-bills feed for topic words, open BILLSTATUS or the bill page for up to 10 matches, keep only bills whose title, subject or CRS summary really matches; state, the "recently filed" list or feed (NC: FiledByDay or LastActionByYear RSS). Skip bills already followed or shown. Max 5 a week; "plus N more" with search link.
8. Laws taking effect (12); if on: agency rules (13), on-the-record (14), benefit numbers (12), money line (16); May affect you if opted in (9).
9. Write the digest (5); update the follow file (`last_run`, per-bill status fields, Laws, `last_seen_rules`, `last_matched`); deliver. A step fails: still send what you have, name what you couldn't check.
## 5. Digest format

One line per item, 24-hour times in the user's zone, start with the date range. Sections appear only if they have items; Heads-up first; last line always the scam-guard line.
```
Bill alerts, [date range]. Official sources checked [DAY HHMM].
HEADS-UP (next 48 hours, until [DAY HHMM])
- [HB 805]: House floor vote, [DAY HHMM]. Scheduled; it can change. [Link]
- Must-pass: [what expires or is due], [YYYY-MM-DD], in [N] days. [Official link]
FLAGS: BIG REWRITE [S 56]: same number, but about [N]% of the text differs from [version, date]. New or cut: [Sec. 2 added; Sec. 5 cut]. Compare: [links]
CHANGED
- [HR 1234] [short title]: [what happened], [date]. [Official link]
  Your officials: [Rep. Name: Yea] [Sen. Name: Nay] (roll call [link])
  [Plain-English line, if on]: [one sentence]
  Next: [hearing or vote, date, time, place, link] or "none found"
  Letter: reply "draft [HR 1234]" and I'll write one. Or "explain [HR 1234]".
  Share (if on): [HR 1234], [official short title]: [status] as of [date]. [Official link]
COMING THIS WEEK: [HB 805]: [committee hearing], [date HHMM], [room or link]. [Link]
TAKES EFFECT: [HB 12] became law on [date]. The text says it takes effect [date] (Sec. 9). [Link]
NEW ON YOUR TOPICS ([topic]): [S 56] [short title]: filed [date] by [sponsor]. [One line]. [Link]
OPEN FOR COMMENT (if on): [Agency], proposed rule, "[title]": comments close [YYYY-MM-DD], in [N] days. [Link] Reply "draft comment 1".
ON THE RECORD (if on; public filings, not cause and effect): [HR 1234]: [N] lobbying filings mention it, including [client] (via [firm]). Sponsor [Name] reported raising $[X] in [cycle]. [Links]
BENEFIT NUMBERS (if on, Oct to Jan): [2027] Social Security COLA: [3.6%] (SSA). [Link]
MAY AFFECT YOU ([nickname]; up to 5; private, don't forward): [Bill] [short title]: [why it matched, citing the section]. [Link]
Unconfirmed: [anything you couldn't verify, and why]
Reply "add HR 99", "stop HR 1234", "add topic X", "pause", "what do you have saved", or "erase my bill alerts".
Scam guard: I never send petition, donation or sign-up links. If a message with one says it is from me, it is not.
```
- Official short title; no nicknames as if official; no loaded words ("radical", "dangerous", "common-sense"); describe, don't judge. Date beside every status and vote; link for every bill. Never "likely to pass", "will fail" or any prediction.
- Core sections under about 300 words; extras a few lines each; if long: Heads-up, changes, rest under "Also changed."
- "May affect you" and all label-based items are private: never in a Share line; tell the user to leave that section out when forwarding or posting a digest.
## 6. Letters (offered on every item)

The bot only drafts; never sends, submits a form, signs a petition, or files comments. When asked:
1. Ask stance in one line: support, oppose, or ask for changes (optionally one sentence in their own words). Never choose or argue with it; don't save it.
2. Officials via the letter skill's lookup (in the follow file): federal -> U.S. Representative and both Senators; state -> state representative and state senator for their address, plus governor only if the bill is on the governor's desk. Bill in a committee an official sits on: say so, word the letter to that official.
3. One personal letter per official, letter-skill style: personal opening, one clear ask, bill number confirmed on an official page this run, a yes/no/undecided question ("Will you support it?"), signature from the vault. Federal web-form letters under 2,000 characters; tell the user the count. Hearing coming: offer short written testimony instead.
4. Only facts confirmed this run, with link; never a "May affect you" label or anything it implies.
5. Safety note with every draft (a few lines; in full the first time): "Before you send: don't include a diagnosis, disability rating, VA file number, Social Security number or Medicare ID. Letters to officials can become public records. Use an alias email if you can, give your town and ZIP only where the form allows, and uncheck any newsletter or 'keep me updated' boxes." A form needing a street address to confirm the district: say so, let the user decide. If the draft mentions the user's situation, make sure it names no diagnosis, rating or ID number; remove if it does.
6. Deliver as the letter skill does (mailbox draft if connected, text to paste, or PDF to mail); the user reviews and presses Send. Scorecard: only "drafted [bill] [date]."

Agency-rule comments work the same way (13): bot drafts, user submits on the agency's page.
## 7. Plain-English bill explainer

On demand ("what's in HR 1234?", "explain HB 805") and, if chosen, one sentence in the digest. Neutral, nonpartisan, 8th-grade level: short sentences, everyday words, plain definition for any legal or budget term kept.

Pull official material first (this run): federal: CRS summary (BILLSTATUS `summaries`, newest), bill text, CBO links in `cboCostEstimates` if they load; for a long bill read the summary, fetch only sections you quote. State: digest/summary/analysis, text, fiscal note (NC: BillDigests page, text PDF, FiscalInfo feed). No summary yet: "No official summary yet." and explain from the text alone, quoting sections.

Answer in this order, 1-3 short sentences each: (1) what it does; (2) who it affects: groups the text names, not ones you assume; (3) cost or funding: only what an official fiscal note, CBO estimate or CRS report says, with number, date, link, never a group's number, else "Cost: not stated in the bill, and no official estimate found."; (4) where it stands, with date; (5) what changed in the latest version: newest text vs the one before, sections added, cut, changed; can't: "I couldn't compare versions this run."; (6) key sections, quoted: 2-5 exact quotes under about 75 words, each with section number ("Sec. 3(a)") and text link, cuts marked "..."; (7) what people say; (8) sources: bill page, text, summary, fiscal note.

Never guess: if the text or an official summary doesn't answer it, write "not stated in the bill." Don't say what lawmakers meant or how a section will work in practice unless an official source says so.

For and against: "Supporters say" and "Opponents say", short lists. Each point one sentence, names who says it (sponsor, committee report, named group, a member's floor statement), links a source opened this run: committee reports (with minority views), Congressional Record, sponsor's press release, websites of groups that took a position. Equal points per side if possible; none found: "I couldn't find a sourced argument from [supporters/opponents] this run." Label every group's position as that group's view ("The [group] says ..." / "[Group]'s view:") with a link to the group's page. Never state a group's claim as fact, call a group neutral or "experts", or use an advocacy group's numbers for cost. Never invent an argument, write one from your own opinion, or say which side is right.

Check yourself: cut jargon and side-taking words; every number, date and quote must be on a page you opened.
## 8. Adding, removing, changing

- Add a bill: confirm number and chamber on the official page (title, status), save that status as the start, tell the user what it is (catches typos); doesn't exist: say so, don't save. Add a topic: save topic and words, show them.
- Remove a bill or topic: remove, confirm. Bills that become law or die: tell the user once, offer to stop following.
- Change day, time, quiet-week choice: update file and routine. Pause: pause the routine, keep the file; resume on request.
- Show what you saved: print the follow file (labels only for the person asking). Extra on/off: change its Options line, confirm; turning off the Privacy and scams pack removes those topics.
- Erase: delete the follow file (or the named part) and `bill-alerts/drafts/`; delete the routine if everything is erased; confirm. "Erase my labels" removes all labels, or one named person's block. Nothing stays in memory.
- Over about 25 followed bills: suggest trimming.
## 9. Bills that may affect you (opt-in)

Only if the user says yes. Say: "I can also point out new or moving bills that may touch your life, based on a few broad labels you pick. I only save the labels and your state, never details, and you can see or erase them any time."

Checklist (any, none, or their own broad label): the labels in Appendix C2 (health conditions in general terms only, e.g. "diabetes", "chronic pain") plus taxpayer bracket in general terms only ("lower", "middle", "higher").

Label rules:
- Labels come only from what the user picks in this chat. Never guess one from letters, address, name, work, questions or anything else; never suggest a health label.
- Store only label names under a nickname, plus the state on file; never income, diagnoses, medicines, ratings, ID or account numbers, street address, or anything sensitive. If the user types one, don't save it, say you keep only the label, save the label.
- One block per household member; never merge, never show one person's labels or matches to another; each sees or erases only their own ("what labels do you have", "erase my labels"); erasing removes the labels and that block's `last_matched`; none left -> section off.
- Match locally on the box; never type a label or its words into WebSearch or a search box.
- Labels never go in a letter, comment, Share line, or anything forwarded, posted or crossposted; asked to forward or share a digest: leave this section out.

Each week, per person who opted in:
1. Turn each label into 3-6 words and, where useful, committees, using the Appendix C map; don't invent words suggesting private facts.
2. Search new and moving bills (federal and state) like check step 7, plus BILLSTATUS subjects, committee referrals, CRS summaries, state recent-action pages; agency rules matching a label: 13.
3. Keep a bill only if you can quote briefly the bill section (or official-summary line) that triggered the match; keyword or committee referral alone is not enough. Bill text not posted yet: a match on the official title or the CRS summary (BILLSTATUS) counts; label it "matched on official title" or "matched on CRS summary", and recheck once the text is posted. Skip followed bills and bills shown in the last 4 digests.
4. Max 5 a week per person, bills that moved (committee, vote, signed) before merely filed; "plus N more" with search link.
5. Section "MAY AFFECT YOU ([nickname])": per bill number, short title, why it matched with the section ("matched 'veteran': Sec. 4(b) changes ..."), link; offer "explain" and "draft".
6. Always "may affect you", never "will affect you", "good for you" or "bad for you"; don't say whether a bill helps or hurts. Nothing matched: leave the section out.
## 10. Quiet weeks

No followed bill changed, nothing scheduled, no must-pass date in range, no new, flagged, "may affect you" or extra items:
- `quiet_weeks: one-line`: "Bill alerts, [date range]: no changes in the bills you follow. Sources checked [DAY HHMM]." then "Scam guard: I never send petition, donation or sign-up links."
- `quiet_weeks: skip`: send nothing; update `last_run`.
Quiet only if official sources actually loaded; if one failed, send the "Unconfirmed" line even in a quiet week.
First digest: never skipped; send the baseline (1).
## 11. Heads-up block and must-pass deadlines (on by default)

First in the digest, only if there is something to show.
1. Next 48 hours: every floor vote, committee hearing or markup on a followed bill that an official page shows before the 48-hour mark: bill, what, date and time, place or link; "scheduled; it can change." Weekly digest, so items scheduled mid-week after sending are missed: say so if asked, offer to check on request.
2. Must-pass deadlines with countdown: appropriations or continuing-resolution expiry, annual defense authorization bill (NDAA), debt limit (B7). Only within 60 days (or if asked for all), as "in N days ([weekday] [YYYY-MM-DD])" with link. Describe consequences as CRS does ("may result in a funding gap"); never predict. No date on the page: "no date stated on official pages this run." Not tied to what the user follows; one short line each.
## 12. Text changes, new laws, yearly benefit numbers

Big-rewrite check (`rewrite_check`, on by default; the user may call it the "bait-and-switch check"). A bill can keep its number while its text is replaced. For a followed bill with a new text version since `last_text_version`:
1. Fetch both versions: federal, govinfo versions in `textVersions` (XML: `https://www.govinfo.gov/content/pkg/BILLS-119hr1628eh/xml/BILLS-119hr1628eh.xml`); state, the bill page's version list (NC: `v0`, `v1`, ... PDFs; `pdftotext` if installed).
2. Compare on the box: strip tags, split by section; rough measure = share of text lines identical in both, plus sections added, cut or moved; note title or subject changes.
3. Flag if under about half the text is shared, or half or more of the sections are new or removed, or title or purpose changed: "BIG REWRITE: same number, but about N% of the text differs from [version, date]." List up to 3 sections added or cut (number, heading), link both versions, offer "explain what changed"; say the percent is a rough bot count.
4. Neutral words; don't say who rewrote it or why; don't write "bait and switch" in the digest. Couldn't fetch or compare: "version compare unconfirmed" with links. Smaller changes aren't flagged (the explainer covers them, 7).

Takes-effect follow-ups (`takes_effect`, on by default). Followed bill becomes law: add to Laws. Read the effective date from the enrolled/enacted text ("effective date", "takes effect", "shall apply", "not later than ... days after enactment") or the state's session-law page. Report at signing ("takes effect [date]"), in the digest within 30 days before, and once on/after ("took effect [date]"); then offer to stop following. Several dates: "different parts start on different dates", list up to 3. None found: "effective date unconfirmed."

Yearly benefit numbers (`benefit_dates`, opt-in). Official pages only (B8), October-January, each once when first posted for the new year: Social Security/SSI and VA COLA, standard Medicare Part B premium and deductible, Part D yearly out-of-pocket cap. Quote number, year, link; no estimates, no "what it means for your payment", no news or advocacy sites.
## 13. Agency rules and comment deadlines (opt-in: `agency_rules`)

Offer for topics or labels the user picks (VA, Medicare and Medicaid, SEC or CFTC, sanctions, trade and tariffs, EPA...).
- Federal: Federal Register API (no key): pull the open-comment list per agency and match topic words on the box (never send them to the API). Show proposed rules still open with close date and days left, and new final rules since the last digest with effective date; link each document's Federal Register page (official "Submit a comment" link). Requests and slugs: B1.
- State: link the state's rulemaking register and utilities/public-service commission docket pages (NC: NCUC, NC Register; B2). Report only what a page shows (title, hearing or comment date); else "see the docket page."
- Comment: "Reply 'draft comment 1'." Ask stance (don't save it); write a short, specific comment citing the docket number and section, with the user's own reason in their own words; same safety note as letters (6.5). The user submits it on the agency's page; the bot never files, uploads or submits. Public comments are public records.
- Max 5 open rules a week, soonest deadline first; skip rules shown in the last 4 digests unless the deadline is within 7 days.
## 14. Who lobbied and who funds sponsors ("on the record," opt-in: `on_the_record`)

Public filings only, for bills that changed this week (max 3 a digest) or any bill on request ("who lobbied on HR 1234?"). Federal: lobbying filings that mention the bill (B3) and the sponsor's reported campaign money and largest donor employers, sponsor only, max 3 calls (B4). States: link the state lobbyist registry and campaign-finance board (B2); don't search elsewhere.

Fixed wording. Under "ON THE RECORD", with: "These are public filings. They show what was reported, not who influenced whom." Use "reported lobbying on," "reported raising," "reported by donors." Never "bought," "paid for," "funded by," "influenced," "because of," "in exchange." Never place these lines beside a vote in a way that suggests a link. Never call a donor or lobbyist good or bad.
## 15. Privacy, safety and hard rules

Scam guard: every digest ends with the scam-guard line. The bot never sends a petition, donation, sign-up or "verify your account" link. If the user shows a message with such a link claiming to be from the bot, say it isn't and don't open the link. Offer the Privacy and scams pack (Appendix C) once at setup and whenever the user asks about robocalls, data brokers or address privacy.

Hard rules, each stated where it applies: draft only and never send, submit, sign, post, file or tick consent boxes (6, 3); never invent, mark unconfirmed (top, 7); nonpartisan, no stance saved (5, 6, 7); on the record only (14); no secrets, follow file and drafts never exported or shared, labels matched on the box (2, 9); one routine per user, light runs, no added schedules, no re-run unless asked (1, D); no-key sources, no accounts (3, A); respect blocks (3); 24-hour times (5).
## 16. Optional extras (opt-in; off until the user says yes)

- Share line (`share_line`): under each CHANGED item, one neutral copyable line: "[HR 1234], [official short title]: [status] as of [date]. [Official link]". Official wording only: no stance, label, opinion or personal detail; none under "May affect you." The bot never posts or sends it.
- Where the money goes (`spending_line`): for a bill naming a federal program (Assistance Listing number confirmed on an official page), one USAspending line (B5). CBO, CRS or the fiscal note remain the only cost sources. Federal only.
- Officials' disclosed stock trades (`official_trades`): beside each of the user's officials' votes, say whether a periodic transaction report is on file, with link (B6). Senate: link only; its site needs a tick-box agreement, so the bot doesn't use it. Facts and links only; say "disclosed"; add: "A filing does not suggest wrongdoing, and no conclusion is drawn from the timing."
# Appendix A. Core sources

Checked 2026-12-08; no account or sign-up. Federal (curl, no key):
- Status, actions, sponsor, CRS summary, CBO links, roll-call links, subjects: `https://www.govinfo.gov/bulkdata/BILLSTATUS/{congress}/{type}/BILLSTATUS-{congress}{type}{number}.xml`; type lowercase: hr, s, hjres, sjres, hconres, sconres, hres, sres; e.g. `.../119/hr/BILLSTATUS-119hr1628.xml`. Library of Congress data, may lag congress.gov about a day: say "as of the Library of Congress data feed, updated [updateDate]".
- Cheap change check: `curl -sI` on that URL gives `last-modified`; or `curl -r 0-3999` returns the first 4 KB with `<updateDate>`. Fetch all only if changed since `last_feed_update`.
- Bill text: latest `https://www.govinfo.gov/link/bills/{congress}/{type}/{number}?link-type=html`; a version `https://www.govinfo.gov/content/pkg/BILLS-119hr1628eh/html/BILLS-119hr1628eh.htm` (eh = engrossed House, enr = enrolled, is = introduced Senate...); XML at `/xml/...xml`.
- New bills: `https://www.govinfo.gov/rss/bills.xml` (about every 15 min); match topic words against titles.
- House roll call: `https://clerk.house.gov/evs/{year}/roll{NNN}.xml` (Bioguide id `name-id`, name, state, party, vote); members `https://clerk.house.gov/xml/lists/MemberData.xml`.
- Senate roll call: `https://www.senate.gov/legislative/LIS/roll_call_votes/vote{congress}{session}/vote_{congress}_{session}_{NNNNN}.xml` (last name, state, party, vote); list `.../roll_call_lists/vote_menu_{congress}_{session}.xml`.
- Senate hearings and markups: `https://www.senate.gov/general/committee_schedules/hearings.xml`. Senate floor: `https://www.senate.gov/legislative/schedule`.
- House floor (bills to be considered): `https://docs.house.gov/floor/` (current week) or `https://docs.house.gov/floor/Default.aspx?date=YYYY-MM-DD` with the week's Monday (`date=` means the week starting that Monday; another day says "No schedule is available"); weekly XML `https://docs.house.gov/floor/Download.aspx?file=%2Fbillsthisweek%2FYYYYMMDD%2FYYYYMMDD.xml` (Monday); Majority Leader `https://www.majorityleader.gov/schedule/`.
- House committee hearings: `https://docs.house.gov/Committee/Calendar/ByWeek.aspx?WeekOf=MMDDYYYY_MMDDYYYY` (Sunday_Saturday; a single date gives an error page). The week view stops at 5 meetings a day; full day: `https://docs.house.gov/Committee/Calendar/ByDay.aspx?DayID=MMDDYYYY`. The "JavaScript not detected" banner is harmless. Also check the committee's site.
- Officials: `https://www.house.gov/representatives/find-your-representative`, `https://www.senate.gov/senators/senators-contact.htm`, `https://www.usa.gov/elected-officials`.
- Link for the user (curl gets Cloudflare 403; WebFetch can time out): `https://www.congress.gov/bill/{congress}th-congress/{house-bill|senate-bill|house-joint-resolution|...}/{number}`. Bill facts: govinfo BILLSTATUS above; a page to quote: blocked-sites order (3).
- Optional free key: Congress.gov API `https://api.congress.gov/v3/...` (key from api.data.gov); not required. Public `DEMO_KEY` allows about 10 calls: a few per run, never the main route. Ask for a key only if the user wants faster, fuller results; a key they give is a secret: vault, not the follow file.
- Don't use or send users to: GovTrack (govtrack.us, 403); Open States / Plural (openstates.org redirects to pluralpolicy.com; API v3 needs a key; optional if the user has one); LegiScan (legiscan.com, api.legiscan.com 403; needs a key; optional).

States: use the Appendix E site. NC worked example (no key):
- Bill page `https://www.ncleg.gov/BillLookUp/2025/H805` (year, H or S, number): last action, history, votes, text editions, fiscal notes.
- Per-bill history feed (cheapest; one dated item per action) `https://webservices.ncleg.gov/BillHistory/2025/H805/RSS`; official plain summary `https://webservices.ncleg.gov/BillDigests/2025/H805`.
- Text PDF `https://www.ncleg.gov/Sessions/2025/Bills/House/PDF/H805v1.pdf` (v0, v1, v2 = editions); fiscal notes feed `https://www.ncleg.gov/Legislation/Bills/FiscalInfo/2025/RSS` (links `.../FiscalNotes/House/PDF/HFN1175v1.pdf`).
- Actions in a date range `https://www.ncleg.gov/Legislation/Bills/ChamberActionsByDay/2025/{H|S}/{MM-DD-YYYY}/{MM-DD-YYYY}/RSS` (titles can be garbled: use only the bill link and action text, confirm on the bill page).
- Filed on a day `.../Legislation/Bills/FiledByDay/2025/{H|S}/{MM-DD-YYYY}/RSS`; last action on every bill (about 1 MB; keyword/title search) `.../Legislation/Bills/LastActionByYear/2025/All/RSS`; pending Governor's signature `.../PendingGovernorSignature/2025/RSS`.
- Calendar `https://webservices.ncleg.gov/CalendarList/2025/{H|S}/RSS`; roll-call transcript `https://www.ncleg.gov/Legislation/Votes/RollCallVoteTranscript/2025/H/1`.

Other states (no key): Florida `https://www.flsenate.gov/Session/Bill/2026/1`; Tennessee and Texas patterns are in E (Texas: WebFetch only). Otherwise use the state's home page and bill search; no feed: read the bill page's history table.
---
# Appendix B. More sources (extras)

Official, no account, tested 2026-12-08. Use `curl -g` (brackets in URLs) and a browser-like user agent. Failure: fallback list (3), then unconfirmed with link.
## B1. Federal Register (agency rules, comment deadlines)
Base `https://www.federalregister.gov/api/v1/` (no key, JSON).
- Open for comment, per agency: `documents.json?conditions[type][]=PRORULE&conditions[agencies][]={slug}&conditions[comment_date][gte]={YYYY-MM-DD}&order=newest&per_page=50&fields[]=title&fields[]=abstract&fields[]=document_number&fields[]=comments_close_on&fields[]=publication_date&fields[]=docket_ids&fields[]=agency_names&fields[]=html_url`. `comment_date[gte]`=today returns only still-open proposals; match topic words on `title` and `abstract` on the box.
- New final rules this week: same with `conditions[type][]=RULE` and `conditions[publication_date][gte]={7 days ago}`, plus `fields[]=effective_on`. `"count":0` is a real answer: nothing published. By CFR title: `conditions[cfr][title]=38` (VA = 38 CFR), optionally `conditions[cfr][part]=3`.
- Slugs (others: `https://www.federalregister.gov/api/v1/agencies.json`; cache per run): VA `veterans-affairs-department`; CMS `centers-for-medicare-medicaid-services` (parent `health-and-human-services-department`); SEC `securities-and-exchange-commission`; CFTC `commodity-futures-trading-commission`; OFAC `foreign-assets-control-office`; Commerce BIS `industry-and-security-bureau` (parent `commerce-department`); tariffs/trade `u-s-customs-and-border-protection`, `international-trade-administration`, `trade-representative-office-of-united-states`; EPA `environmental-protection-agency`; taxes `internal-revenue-service`; telecom/robocalls `federal-communications-commission`; consumer privacy and scams `federal-trade-commission`.
- Each document's `html_url` page has "Submit a comment" (regulations.gov, needs a real browser: link only); docket id in `docket_ids`; the bot never submits. `comments_close_on` has no time: say "closes [date]", count days from today.
## B2. State rules, utility dockets, registries (link only unless a feed works)
No single API. From the state's legislature or Secretary of State site find the rulemaking register ("[State] Register"), public utilities/service commission, lobbyist registry, campaign-finance board. State name only in searches; .gov only. NC (2026-12-08):
- NCUC: home `https://www.ncuc.gov/` ("Upcoming Events": hearings with dates/times) and hearing schedule `https://www.ncuc.gov/Hearings/hearings.html`. Static PDFs fetch by script: yearly order lists `https://www.ncuc.gov/documents/orders<YYYY>.pdf`, press releases under `/documents/`.
  - STAR docket system (starw1.ncuc.gov): Cloudflare check fails every script, so skip to the browser (blocked-sites step 4); it may clear only after a refresh, and may still 403 (some 2026-12-09 tests). Search: `https://www.ncuc.gov/search/searchdocket.html` or `https://starw1.ncuc.gov/NCUC/page/Dockets/portal.aspx`. Docket: `https://starw1.ncuc.gov/NCUC/PSC/DocketDetails.aspx?DocketId=<guid>`. Document: `https://starw1.ncuc.gov/NCUC/ViewFile.aspx?Id=<guid>`. Older filings: Wayback captures `web.archive.org/web/*/starw1.ncuc.gov/...` fetch by script, but lack new filings. No RSS, email list or bulk export. If the browser fails, link the docket page.
- NC Register (proposed rules, comment dates): issues list `https://www.oah.nc.gov/documents/north-carolina-register`; open the newest issue PDF linked there and read "Comment period ends:" (`pdftotext`). About page: `https://www.oah.nc.gov/rules-division/north-carolina-register`; lobbying registry `https://www.sosnc.gov/divisions/lobbying`; campaign finance `https://www.ncsbe.gov/campaign-finance`.
Report only what the page text shows (title, date, time); else "see the docket page".
## B3. Lobbying Disclosure Act (federal bills only)
- `https://lda.gov/api/v1/` (no key worked; optional free key for a higher limit, never ask the user); user search page `https://lda.gov/`. Older `lda.senate.gov` gave 503 "Site Under Maintenance" 2026-12-08: fallback only.
- Filings mentioning a bill: `filings/?filing_year={YYYY}&filing_specific_lobbying_issues={bill, e.g. H.R.%201234}&page_size=25`. Fields: `registrant.name` (firm), `client.name`, `filing_year`, `filing_period`, `lobbying_activities[].general_issue_code_display`, `lobbying_activities[].description`, `filing_document_url` (link it).
- Search is loose ("H.R. 1" matches "H.R. 1897"): filter on the box with a whole-number pattern (e.g. `H\.?\s?R\.?\s?1234(?!\d)`); try "H.R. 1234" and "HR 1234"; check current and previous year; read `count` and the first 25 results only.
- Show: number of filings, up to 5 clients with firm, filing period, link; "reported lobbying on this bill". A filing shows a client reported lobbying on an issue or bill, not who was contacted, what was said, or whether anything changed.
## B4. FEC (federal candidates only)
Base `https://api.open.fec.gov/v1/`, `api_key=DEMO_KEY` (no sign-up; about 10 calls allowed: max 3 per sponsor, only for a sponsor new this week or asked about).
- Candidate: `candidates/search/?q={last name}&office={H|S}&api_key=DEMO_KEY`; confirm state, office, party against the bill page's sponsor; several matches -> "unconfirmed".
- Cycle totals: `candidate/{candidate_id}/totals/?cycle={even year}&api_key=DEMO_KEY` (`receipts`, `disbursements`).
- Top donor employers: `schedules/schedule_a/by_employer/?committee_id={principal committee id}&cycle={even year}&sort=-total&per_page=5&api_key=DEMO_KEY` (id from the search result's `principal_committees`). Employer names as donors reported them, not gifts from companies; "RETIRED" and "SELF-EMPLOYED" appear.
- Show: "Reported to the FEC for [cycle]: raised $X; largest reported donor employers: A, B, C." Link `https://www.fec.gov/data/candidate/{candidate_id}/`. State sponsors: link the campaign-finance board (B2).
## B5. USAspending (federal programs only)
Base `https://api.usaspending.gov/api/v2/` (no key). Only when the bill or CRS summary names an existing federal program, or the user does, by Assistance Listing number (CFDA, e.g. `14.871`) from the bill text, CRS summary or the agency's page; not confirmable on an official page -> skip the line.
- Top recipients, last full fiscal year (1 Oct-30 Sep): POST `search/spending_by_category/recipient/` with `{"filters":{"program_numbers":["14.871"],"time_period":[{"start_date":"2024-10-01","end_date":"2025-09-30"}]},"limit":3,"page":1}`; results have `name`, `amount`. One row "MULTIPLE RECIPIENTS" (payments to people are hidden by law): report it as that.
- Show: "Where the money goes: [program name], [fiscal year]: about $X in federal awards. Largest recipients: A ($..), B ($..), C ($..). This is what the program already spent. It is not the cost of this bill." Link `https://www.usaspending.gov/`. State bills: not available.
## B6. Officials' financial disclosures (facts and links only)
- House: `https://disclosures-clerk.house.gov/public_disc/financial-pdfs/{YEAR}FD.zip` holds `{YEAR}FD.xml`; each `<Member>` has `Last`, `First`, `StateDst` (e.g. `NC11`), `FilingType`, `FilingDate`, `DocID`; `FilingType` P = Periodic Transaction Report (trades). Report `https://disclosures-clerk.house.gov/public_disc/ptr-pdfs/{YEAR}/{DocID}.pdf`; user search `https://disclosures-clerk.house.gov/FinancialDisclosure`. Match by last name, first name, `StateDst`; not one clear match -> "unconfirmed".
- Senate: `https://efdsearch.senate.gov/search/home/` makes visitors tick an agreement box (a form), so the bot doesn't use it: link only, "search the senator's name there."
- Show only that a report was filed, its date, the link. If the user wants more, read the PDF and state only what it says (asset, buy or sell, date, amount range as printed). Say "disclosed"; never "profited" or "sold before" or any link to a vote. Add: "Disclosure reports list trades by the member, a spouse or dependents. A filing does not suggest wrongdoing, and no conclusion is drawn from the timing."
## B7. Must-pass deadlines (Heads-up tracker)
Every date from an official page opened this run, never memory.
- Funding: CRS "Appropriations Status Table" `https://www.congress.gov/crs-appropriations-status-table` and the CRS overview of the current CR found from it (`https://www.congress.gov/crs-product/R{number}`); congress.gov gives curl 403: blocked-sites order (3). Cross-check on the bill's BILLSTATUS or text. Committees `https://appropriations.house.gov/`, `https://www.appropriations.senate.gov/`.
- NDAA: CRS "NDAA: Status of Legislative Activity" (find in the CRS list on congress.gov) plus the House and Senate NDAA BILLSTATUS files (`hr`/`s`, current congress). No hard expiry: show status, not a countdown, unless the law it replaces names a date.
- Debt limit: Treasury FiscalData "Debt to the Penny" `https://api.fiscaldata.treasury.gov/services/api/fiscal_service/v2/accounting/od/debt_to_penny?sort=-record_date&page[size]=1` (debt outstanding today) and the CRS debt-limit product. Countdown only if an official page states a date (Treasury letter or CRS product naming the estimated date); else "no date stated on official pages this run."
- Countdown: "in N days ([weekday] [YYYY-MM-DD])" from today; within 60 days or when asked "show must-pass deadlines". Describe a lapse as CRS does; no prediction.
## B8. Yearly benefit numbers (opt-in; official pages only)
October-January only; each once, when first posted for the new year. No estimates or projections, no news or advocacy sources; quote number, year, link.
- Social Security and SSI COLA, first: the Federal Register SSA notice "Cost-of-Living Increase and Other Determinations for [year]" (B1 API: `conditions[agencies][]=social-security-administration&conditions[term]=cost-of-living`, newest; 2027: `https://www.federalregister.gov/documents/2026/10/26/2026-21796/`). Then `https://www.ssa.gov/cola/` (403 to curl, 200 with WebFetch or the browser). VA disability rates follow the same COLA by law: `https://www.va.gov/disability/compensation-rates/veteran-rates/`.
- Medicare Part B premium and deductible: CMS fact sheet `https://www.cms.gov/newsroom/fact-sheets/{year}-medicare-parts-b-premiums-deductibles` and the Federal Register notice behind it. Part D out-of-pocket cap: `https://www.medicare.gov/health-drug-plans/part-d/basics/costs`.
---
# Appendix C. Topic packs and label map

Match on the box against official data (feeds, BILLSTATUS subjects and summaries, state feeds, Federal Register lists); never type a topic, label or search word into WebSearch or a search box. Show the user the words before saving.
## C1. Starter pack "Privacy and scams" (opt-in; offer, never turn on silently)
Offer as one choice: "Want the Privacy and scams pack? It follows five topics: data brokers, robocalls, SIM-swap fraud, home-address privacy, and people-search sites." Take all, some, or none; save each accepted topic with its words in the follow file's Topics. Words editable (2-6 each). Agencies are for rules (13).
- Data brokers and people-search: data broker, people search, sale of personal information, consumer data, delete request. Agencies `federal-trade-commission`, `consumer-financial-protection-bureau`.
- Robocalls and spam calls: robocall, TCPA, telemarketing, STIR/SHAKEN, caller ID spoofing, do-not-call. Agencies `federal-communications-commission`, `federal-trade-commission`.
- SIM swaps and phone-account fraud: SIM swap, SIM card, port-out fraud, wireless account, account takeover. Agency `federal-communications-commission`.
- Home-address privacy (shield laws): home address, address confidentiality, doxxing, personal information of public officials, protect address. No agency by default.
- Identity theft and scams: identity theft, scam, fraud, elder fraud, data breach notification. Agency `federal-trade-commission`.

If asked: TCPA is the federal law on robocalls and texts; STIR/SHAKEN is the caller-ID verification carriers use; a SIM swap is a thief moving your phone number to their SIM card; a home-address shield law lets certain people keep their address off public records and people-search sites. States: same words against the legislature's feeds and recent-action lists (4).
## C2. Label map ("May affect you")
Labels come only from the 9 checklist. Words and committees find candidates; a referral or keyword only shortlists; show a bill only if a bill section, official-summary line, or (text not posted yet) the official title matches (9.3). Format: label: words | federal committees (House / Senate) | state: look for.
- veteran: veterans, VA, military service, service-connected, disability compensation, TRICARE, GI Bill, military retirement | Veterans' Affairs (House and Senate); Armed Services for TRICARE and military pay | state veterans affairs department; veterans property-tax exemptions
- retiree or Social Security: Social Security, retirement, pension, cost-of-living adjustment | Ways and Means; Finance; Senate Special Committee on Aging | state pension and retiree tax rules
- Medicare or Medicaid: Medicare, Medicaid, Part D, prescription drug, home health | Energy and Commerce; Ways and Means; Finance | state Medicaid agency
- homeowner: property tax, mortgage, homestead, home insurance | Financial Services; Ways and Means; Banking; Finance | property-tax relief, homestead exemptions
- renter: tenant, rent, landlord, eviction, housing assistance | Financial Services; Banking, Housing, and Urban Affairs | landlord-tenant law
- parent or caregiver: child care, child tax credit, family leave, caregiver | Education and Workforce; Ways and Means; HELP; Finance | child-care and family-leave bills
- student: student loan, Pell, tuition, financial aid | Education and Workforce; HELP | state higher-education aid
- small business owner: small business, self-employed, payroll tax, licensing | Small Business (House and Senate); Ways and Means; Finance | business licensing, state tax
- farmer: farm, agriculture, crop insurance, farm bill | Agriculture; Agriculture, Nutrition, and Forestry | state agriculture bills
- driver or commuter: highway, driver's license, vehicle, fuel tax, transit | Transportation and Infrastructure; Commerce, Science, and Transportation | motor-vehicle and road bills
- gun owner: firearm, concealed carry, background check | Judiciary | state firearms law
- kind of work (user's label, e.g. nurse, teacher): job title and 2-4 closely related words | matching committee, if obvious | licensing board rules
- health condition (general term only): the general condition word and "coverage" or "treatment" | Energy and Commerce; HELP | state health-department bills

Don't invent words hinting at private facts. Label not listed: ask the user for 3-6 words, show them back.
---
# Appendix D. Weekly routine prompt

Name: Weekly bill alerts; weekly at [DAY] [HHMM], user's zone; ONE per user (update an existing one, never add a second; stop by pause or delete); digest goes to the user in this chat only. Save the text between the lines as the prompt, filling [DAY], [HHMM], [TIME ZONE]. Extras switch on/off in the follow file, never via a new routine.

---
Weekly bill-alerts check for [DAY] [HHMM] [TIME ZONE]. Follow the "bill-alerts" skill and all its rules (sources, fallbacks, digest format); use only official sources opened this run.
1. Read `bill-alerts/follow.md` (private: never copy it elsewhere, never put a support or oppose choice in it). Missing or unreadable: send one line asking the user to confirm what they follow, stop.
2. Light run: only what the file lists; cheap change checks first (HEAD or 4 KB range request on BILLSTATUS, or the state's per-bill feed); batch; fetch full files only for changed bills. Create no other routines or schedules.
3. Do the skill's weekly check (section 4): status changes; hearings, markups, votes in the next 7 days and within 48 hours (Heads-up); must-pass deadlines within 60 days; big-rewrite check; laws taking effect; new topic bills (max 5); officials' votes (disclosure line only if `official_trades: on`); only if on in the file: agency rules (max 5), on the record (changed bills, max 3), benefit numbers (October-January, once), money line; "May affect" (max 5 per person, matched section quoted, "may affect you", blocks separate).
4. Never invent anything; unconfirmed on an official page this run = "unconfirmed" with the reason. Blocks: fallback list once, mark unconfirmed, move on. Never tick a consent box or submit a form. Never type a topic, label or the user's words into WebSearch or a search box; send only public facts.
5. Digest in the skill's format: Heads-up first, one line per item, official link on every item, offers to explain and to draft a letter or comment, 24-hour times in the user's zone; neutral and nonpartisan; "May affect you" private, never in a Share line; advocacy groups' positions labeled as that group's view; costs only from CBO, CRS or fiscal notes.
6. End every digest with the scam-guard line: "Scam guard: I never send petition, donation or sign-up links. If a message with one says it is from me, it is not."
7. Quiet week: skill section 10 (one line plus scam-guard line, or nothing if skip; "Unconfirmed" line if any source failed). First digest: always send the baseline.
8. Update the follow file: last_run, per-bill status fields, Laws, last_seen_rules, last_shown, each "last_matched" (keep 4 weeks).
9. Hard limits: draft only; never send to an official, submit a form, sign, post, or file a comment or letter; no passwords, keys, street address, income, diagnoses, ratings, ID numbers or labels in a letter, comment, Share line or anything forwarded; never ask the user for a key or account.
---

---
# Appendix E. State legislature websites (verified 2026-12-08)

Open the home page of the state on file and use its bill search. Never guess a bill URL: use a pattern below only for its state, and confirm the page shows the bill number asked for. Page won't load: noted fallback, then link and mark unconfirmed. Row fails: find the .gov site by searching "[state] legislature official website" (state name only). WF = curl blocked or erred, WebFetch worked. JS = JavaScript app, little text via curl: WebFetch for bill pages. Unmarked sites worked with curl. Out of session: say so in the digest and quote the site's next-session line.

CODE: home URL | notes
AL: https://alaleg.gov/ | old legislature.state.al.us redirects here
AK: https://akleg.gov/
AZ: https://www.azleg.gov/ | text https://www.azleg.gov/legtext/57leg/2R/bills/HB2001P.htm (session code changes yearly)
AR: https://www.arkleg.state.ar.us/
CA: https://leginfo.legislature.ca.gov/ | WF; Bill Information tab
CO: https://leg.colorado.gov/
CT: https://www.cga.ct.gov/ | WF
DE: https://legis.delaware.gov/
FL: https://www.flsenate.gov/ | bill https://www.flsenate.gov/Session/Bill/{year}/{number}
GA: https://www.legis.ga.gov/ | JS
HI: https://www.capitol.hawaii.gov/ | WF
ID: https://legislature.idaho.gov/
IL: https://www.ilga.gov/ | WF
IN: https://iga.in.gov/ | JS
IA: https://www.legis.iowa.gov/
KS: https://www.kslegislature.gov/
KY: https://legislature.ky.gov/ | page /Pages/index.aspx
LA: https://www.legis.la.gov/legis/home.aspx | WF
ME: https://legislature.maine.gov/
MD: https://mgaleg.maryland.gov/
MA: https://malegislature.gov/ | bill https://malegislature.gov/Bills/{court}/{H or S}{number}, e.g. /Bills/194/H1
MI: https://www.legislature.mi.gov/ | bill https://www.legislature.mi.gov/Bills/Bill?ObjectName=2025-HB-4001
MN: https://www.leg.mn.gov/
MS: https://www.legislature.ms.gov/
MO: https://house.mo.gov/ | Senate https://www.senate.mo.gov unreachable
MT: https://www.legmt.gov/ | old leg.mt.gov redirects here
NE: https://nebraskalegislature.gov/
NV: https://www.leg.state.nv.us/
NH: https://gc.nh.gov/
NJ: https://www.njleg.state.nj.us/
NM: https://www.nmlegis.gov/
NY: https://www.nysenate.gov/ | unreachable; use Assembly https://nyassembly.gov/ (carries Senate bill numbers) or a browser
NC: https://www.ncleg.gov/ | worked example (A); bill https://www.ncleg.gov/BillLookUp/{year}/{H or S}{number}
ND: https://ndlegis.gov/
OH: https://www.legislature.ohio.gov/ | WF
OK: https://www.oklegislature.gov/
OR: https://www.oregonlegislature.gov/ | bill https://olis.oregonlegislature.gov/liz/{session}/Measures/Overview/{HB4001}, e.g. /liz/2026R1/Measures/Overview/HB4001
PA: https://www.palegis.us/ | home page only; use its bill search
RI: https://www.rilegislature.gov/ | page /Pages/Default.aspx
SC: https://www.scstatehouse.gov/ | search https://www.scstatehouse.gov/billsearch.php; text /sess126_2025-2026/bills/3.htm
SD: https://sdlegislature.gov/ | JS
TN: https://www.capitol.tn.gov/ | bill https://wapp.capitol.tn.gov/apps/BillInfo/Default.aspx?BillNumber=HB0001&GA=114 (GA = General Assembly; 114th = 2025-2026)
TX: https://capitol.texas.gov/ | WF; history https://capitol.texas.gov/BillLookup/History.aspx?LegSess=89R&Bill=HB1
UT: https://le.utah.gov/ | flaky: curl home page only, with --http1.1 --tlsv1.2; WebFetch 403; retry once, then link and mark unconfirmed, or browser
VT: https://legislature.vermont.gov/
VA: https://lis.virginia.gov/ | JS; bill https://lis.virginia.gov/bill-details/{session}/{HB1}
WA: https://leg.wa.gov/
WV: https://www.wvlegislature.gov/
WI: https://legis.wisconsin.gov/
WY: https://wyoleg.gov/
DC: https://lims.dccouncil.gov/ | District of Columbia (Council)
