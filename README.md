# Twilio toll-free compliance site

Static, three pages, no build step:

- `index.html` – what the service is, who gets messages, how opt-in works, contact info
- `privacy.html` – Privacy Policy (submit this URL in Twilio's Privacy Policy field)
- `terms.html` – Terms & Conditions (submit this URL in Twilio's Terms field)
- `style.css` – shared styles
- `logo.svg` – Fasthold logo with text converted to outlines (no font dependency)
- `favicon.svg` – icon-only version, used in the header and browser tab

## Fill in the placeholders

The business name is already set to **Fasthold Inc.**, matching the IRS record; enter it exactly that way in Twilio, with business type Private For-Profit and the EIN.

| Placeholder | Example |
|---|---|
| `admin@fasthold.com` | The same email you put in the Twilio form |
| `+18776655408` | (888) 555-0123 |
| `12/02/2026` | December 1, 2026 |

Replace them all at once from this folder (GNU sed; on macOS use `sed -i ''`):

```sh
sed -i \
  -e 's/admin@fasthold.com/you@example.com/g' \
  -e 's/+18776655408/(888) 555-0123/g' \
  -e 's/12/02/2026/December 1, 2026/g' \
  *.html
grep -n '{{' *.html   # should print nothing
```

## Deploy

Push to a GitHub repo, then either:

- **GitHub Pages:** Settings → Pages → Deploy from branch → `main` / root.
- **Vercel or Cloudflare Pages:** import the repo; framework "Other", no build command, output directory `.`

## Twilio form tips

- Use the same name and email on the site as in the submission. The email can be a spare address that forwards to your real inbox.
- For the opt-in description, say: the only recipient is the account owner's own mobile number, entered by the owner via the opt-in form at `/#sms-opt-in` (unchecked consent box + disclosure); no public sign-up. Use `https://<your-site>/#sms-opt-in` (or a screenshot of it) as the Proof of Opt-In URL.
- Sample message: `EVENTS: - 9:00am [Work]: Team call - 10:30am [Medical]: Dental cleaning - 6:00pm [Personal]: Dinner with family TASKS: - Renew car registration. Reply STOP to opt out, HELP for help.` (in the real text each event is on its own line)
- Make sure your script's messages include the "Reply STOP to opt out" text, to match the sample.
