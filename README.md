# Twilio toll-free compliance site

Static, three pages, no build step:

- `index.html` – what the service is, who gets messages, how opt-in works (with the opt-in form at `#sms-opt-in`), contact info
- `privacy.html` – Privacy Policy (submit this URL in Twilio's Privacy Policy field)
- `terms.html` – Terms & Conditions (submit this URL in Twilio's Terms field)
- `style.css` – shared styles
- `logo.svg` – Fasthold logo with text converted to outlines (no font dependency)
- `favicon.svg` – icon-only version, used in the header and browser tab

## Deploy

Push to a GitHub repo, then either:

- **GitHub Pages:** Settings → Pages → Deploy from branch → `main` / root.
- **Vercel or Cloudflare Pages:** import the repo; framework "Other", no build command, output directory `.`

## Twilio form tips

- **Business:** Fasthold Inc., Private For-Profit, with the EIN. Use the same name and email on the site as in the submission.
- **Use case:** a calendar and reminder service by text for people without smartphones (mainly a church community). Each subscriber gets up to one daily schedule message plus replies to their own texts. Groups let a leader add shared events to members' daily messages. No marketing, no links.
- **Opt-in description:** people agree to the terms via the opt-in form at `/#sms-opt-in` (unchecked consent box with the full disclosure), or the same disclosure in a printed guide. They then text "subscribe" and their name to the toll-free number. Fasthold Inc. approves every request by hand, and messages start only after approval, beginning with a welcome message that includes the frequency, "Msg&data rates may apply", STOP and HELP. Joining a group is a separate opt-in (`join CODE`), approved by the group's leader.
- **Proof of opt-in URL:** `https://<your-site>/#sms-opt-in`
- **Sample message** (the daily text; each line is a new line in the real text):
  `Thu Dec 10 / 9:30am Church (HIGHLAND 1) / #3 2pm Dentist / TASKS: / #2 Buy thread / d# delete, c# done`
- **Additional context:** a small, private service operated by Fasthold Inc. for members of a church community, many of whom use basic flip phones and don't use the internet. Every subscriber is personally approved before any messages are sent. Messages are only reminders the subscriber asked for, with no marketing and no links. STOP and HELP are handled by Twilio Advanced Opt-Out.
- **HELP reply:** set it in Twilio's Advanced Opt-Out before submitting, because the welcome message promises it.
