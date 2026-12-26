# Project notes

**This site is an archive.** It was the sign-up page for the BMS-02 Freshers (Sun 20
September 2026) at IIM Kozhikode, Kochi campus. BMS-02 were the audience; the senior
batch, BMS-01, hosted and used the page to sign up to perform or volunteer.

It now only shows what the page was. Nothing on it collects, sends or stores anything:
no form, no backend calls, no contact link, no admin page.

## Files

| File | What it is |
|---|---|
| `index.html` | The entire site: static HTML and CSS, plus a small scroll-in animation. |
| `fonts/`, `images/` | Self-hosted, used by the page. `cover.jpg` is the link preview. |
| `apps-script.gs`, `SETUP.md` | The retired backend and its setup guide, kept for reference. The page does not use them. |

The last working version (form, admin page, pause switch) is commit `14f33db`.

## Rules

- Do not add a form, sign-up, payment or tracking back to this page.
- Keep everything in `index.html`. No build step, external scripts or analytics.
- Use **relative** paths for fonts and images (the site is served from
  `/bms02-freshers/`). The `og:` tags are the exception and need full URLs.
- The plaintext admin password must **never** be committed anywhere in this repo.
- Test at 390px wide before shipping.
