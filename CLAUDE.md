# arslanaziz.com

Personal portfolio of Arslan Aziz. Live at https://arslanaziz.com.

## Hosting

- GitHub repo `tidoo/arslanaziz.com`, GitHub Pages, branch `main`, path `/`.
- Custom domain set in `CNAME`. Pages build type: legacy (Jekyll).
- A push to `main` deploys. It is live in about a minute.
- `_config.yml` keeps the docs (`CLAUDE.md`, `PROGRESS.md`, `README.md`) out of the published site.

## Email

- Custom email on `@arslanaziz.com`.
- Incoming: Cloudflare Email Routing forwards mail to `mohammad.arslan.aziz@gmail.com`.
- Outgoing: Gmail "Send mail as" through Gmail SMTP, so replies go out from the custom address.
- Setup guide followed: https://buildwithmudasir.com/blog/free-custom-business-email-gmail-cloudflare/
- DNS for the domain is on Cloudflare. Keep the email DNS records (MX, SPF TXT) when changing DNS for the site.

## Files

| File | Purpose |
|------|---------|
| `index.html` | The whole site: HTML, inline CSS, inline JS. No build step. |
| `Arslan_Aziz_Resume.pdf` | Resume. Linked from nav, about section and footer. |
| `CNAME` | Custom domain. Do not delete. |
| `PROGRESS.md` | Log of changes and open to-dos. Update it with every change. |

## Page structure (`index.html`)

1. Hero: WebGL feedback visualiser (`#gl`), animated name, buttons for sound, visual mode, motion.
2. Tech bands: two scrolling marquees.
3. Apps (`#apps`): one `.panel` per Play Store app. On wide screens the panels scroll sideways while pinned.
4. Work (`#work`): job timeline.
5. About: portrait, short bio, resume buttons.
6. Footer (`#contact`): LinkedIn button, links.

## Rules

- Keep it a single static `index.html`. No frameworks, no build tools.
- Respect `prefers-reduced-motion` and the "Pause motion" button for any new animation.
- Check layout at phone width (360px) and desktop. No horizontal scroll.
- To update the resume, replace `Arslan_Aziz_Resume.pdf` with a file of the same name.
- App screenshots and icons are hotlinked from Google Play (`play-lh.googleusercontent.com`).
- Add an entry to `PROGRESS.md` for every change.

## Local copy

`D:\Projects\DoProjects\Projects\tidoo\arslanaziz` holds early design prototypes (`prototypes/`). It is not a git repo and is not the live site. Do not delete it.
