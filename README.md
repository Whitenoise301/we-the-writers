# We The Writers: letters to your elected officials (template)

Finds your federal, state, county and city officials from your address and drafts a personal letter to each one, plus an optional suggested model bill. Topics: a 14-point election-integrity agenda, a data-broker privacy law, or an issue of your own. You review and send everything yourself.

## What it does

- Collects your street address and signature details (kept in the password manager, not in memory).
- Looks up officials only on official or nonpartisan sites; never invents an official, email or link.
- Checks current law before asking for a change, and drafts each letter in your voice.
- Optional bill alerts: follow federal and state bills and topics, get one short weekly digest (votes and deadlines up top), plain-English bill explainers, agency rules open for comment, and an offer to draft a letter or comment for each item. Watches and drafts only.

## Safety rules (summary)

- Reminds you once that letters to public officials can become public records.
- Never sends anything for you; every letter is a draft you send.
- Only includes points you agree with.
- Never guesses an address.

Files: `skills/contact-your-representatives/SKILL.md` (the full procedure), `skills/bill-alerts/SKILL.md` (bill alerts), and `skills/getting-started-14-point/SKILL.md` (first conversation).

## How to set it up in Grok Bot

1. In the Grok Bot app, create a new bot and give it the name you want.
2. Open the three skill files in this repo and fill in every `{{PLACEHOLDER}}` with your own value. A placeholder list is at the bottom of this README.
3. Save the filled-in file to the bot's own folder on its computer, or paste it into the bot's instructions.
4. Set the bot's short description to a one-paragraph persona that tells it to read the instructions file at the start of every session.
5. Start with every routine and schedule turned off. Bill alerts use one weekly routine, created only when you set them up. Turn each one on yourself, one at a time, once you trust the bot.
6. Test with a small, low-risk task first, and read what the bot did before you give it more.

## Placeholders to fill in

- `{{OWNER_NAME}}`: your name (or the name you want the bot to use for you)
- `{{X_HANDLE}}`, `{{TRUTH_HANDLE}}`, `{{FACEBOOK_PAGE_NAME}}`, `{{NEWSLETTER_URL}}`: your public accounts
- `{{SHARED_FOLDER}}`, `{{SHARED_NOTES}}`, `{{WORKSPACE}}`, `{{BOX_HOME}}`: folders on the bot's computer
- `{{YOUR_STATE}}`, `{{YOUR_CITY}}`: only where a rule needs a place; never publish your real location
- `{{BOT_ID}}`: left blank on purpose; your bot gets its own id when you create it

If a placeholder is not listed here, search the instructions file for `{{` to find it.
