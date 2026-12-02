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
| `{{EFFECTIVE_DATE}}` | December 1, 2026 |

Replace them all at once from this folder (GNU sed; on macOS use `sed -i ''`):

```sh
sed -i \
  -e 's/admin@fasthold.com/you@example.com/g' \
  -e 's/+18776655408/(888) 555-0123/g' \
  -e 's/{{EFFECTIVE_DATE}}/December 1, 2026/g' \
  *.html
grep -n '{{' *.html   # should print nothing
```

## Deploy

Push to a GitHub repo, then either:

- **GitHub Pages:** Settings → Pages → Deploy from branch → `main` / root.
- **Vercel or Cloudflare Pages:** import the repo; framework "Other", no build command, output directory `.`

## Twilio form tips

- Use the same name and email on the site as in the submission. The email can be a spare address that forwards to your real inbox.
- For the opt-in description, say: the only recipient is the account owner's own mobile number, entered by the owner into the script config; no public sign-up.
- Sample message: `Reminder: Dentist appointment today at 2:30 PM. Reply STOP to opt out, HELP for help.`
- Make sure your script's messages include the "Reply STOP to opt out" text, to match the sample.
