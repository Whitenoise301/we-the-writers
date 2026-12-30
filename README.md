# We The Writers (v12)

Find your elected officials and write to them. We The Writers looks up your federal, state, county, and city officials on official sites, checks what is already law, and drafts a personal letter, comment, or suggested law on the issue you care about. It can also follow bills with a short weekly digest. It only drafts; you always review and press Send or Submit yourself.

**One-click import in Grok Bot:** [Add We The Writers](https://x.ai/bot/GsEmTZEzme-DjqI07bsQ0)

Maintained by `@whitenoise301` under the MIT License.

## What it does

- Starts by asking what issue you care about and your ZIP code, then previews your officials before any letter is drafted.
- Looks up officials only on official or nonpartisan sites, and never invents an official, email, or link.
- Checks current law before asking for a change, and drafts each letter in your voice.
- Can suggest topics such as election integrity, utility rates and monopolies, or data-broker privacy, or write on any issue you pick.
- Keeps a scorecard of who answered and where they stand.
- Optional bill alerts: follow federal and state bills and topics, get one short weekly digest with votes and deadlines up top, plain-English bill explainers, agency rules open for comment, and an offer to draft a letter or comment for each item.

## What is included

This repository holds the clean, zero-personal-data v12 public edition: 3 skills. No personal memories, addresses, or accounts are bundled.

| Skill | File | What it handles |
|---|---|---|
| Guided setup | `skills/getting-started/SKILL.md` | First conversation: asks your issue and ZIP code, previews your officials, and offers bill alerts. |
| Contact your representatives | `skills/contact-your-representatives/SKILL.md` | Finding officials, checking current law, drafting letters and comments, suggested laws, and the response scorecard. |
| Bill alerts | `skills/bill-alerts/SKILL.md` | Following bills and topics, the weekly digest, bill explainers, and open comment periods. |

## Safety rules (summary)

- Only drafts. Every letter, comment, or email is something you review and send yourself.
- Reminds you that letters to public officials can become public records.
- Only includes points you agree with.
- Never guesses an official, address, or link.

## Quick start

1. **In Grok Bot:** Open the [We The Writers template](https://x.ai/bot/GsEmTZEzme-DjqI07bsQ0) and import it. The `getting-started` skill walks you through your first letter.
2. **Manual setup:** Copy the skill folders under `skills/` into your assistant, starting with `skills/getting-started/SKILL.md`.

## License

MIT License. See [LICENSE](LICENSE). Maintained by `whitenoise301`.
