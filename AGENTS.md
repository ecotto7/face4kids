# FACE4Kids static site

This repository is the static FACE4Kids site. Files are served from the repository root. There is no build step.

## Hosting

- GitHub repository: `ecotto7/face4kids`, public, branch `main`. Do not create this under BIG-IC.
- Netlify team: Gonzo Systems. The team slug is `ecotto7`. Do not create the site on any other Netlify account.
- Import `ecotto7/face4kids` with an empty build command and publish directory `.`.
- `netlify.toml` stays at the repository root with `publish = "."`.
- Deploys happen only by pushing to `main`. Do not run `netlify deploy`, `netlify deploy --prod`, or a deploy through the Netlify tools unless the site owner explicitly asks. Each production deploy spends credits from a shared monthly pool.
- The Netlify project is `face4kids` at `https://face4kids.netlify.app`. Do not attach `face4kids.org` until the site owner asks.
- A GitHub webhook on `ecotto7/face4kids` listens for `push` and calls the Netlify build hook named `GitHub main`, which publishes `main`.
- `netlify.toml` sets `ignore = "exit 0"` so the linked GitHub app does not publish a second copy of the same push. Netlify does not cancel a build started by that build hook.
- Do not turn on Netlify DNS, change nameservers, or attach `face4kids.org` unless the site owner asks. When they do, add the domain in Netlify first, keep DNS at the current provider, and leave email records alone. The primary domain is the apex `https://face4kids.org/` because the live site canonicalizes to the apex.

## Pages

- Public pages use folder URLs: `/about/` is `about/index.html`.
- Do not rename or move a page without a 301 in `netlify.toml`.
- Do not redirect a query string that already lands on the same path. Query strings are forwarded on 301s, and a homepage rule that keeps the query will loop.
- The twelve newsletters older than March 2026 were left out on purpose. Add them only if the site owner asks.
- `/test/` is a published WordPress working copy and is not part of this site.

## Forms and third-party services

- Do not use Netlify Forms. Do not add `data-netlify`, a `form-name` field, or a honeypot.
- Contact stays on the existing JotForm embed (`253634468016459`) and the existing Zeffy newsletter embed. Copy the embed, form id, and script if you change the page.
- Donate stays on the existing PayPal hosted button. Do not rebuild it as a Netlify Form.
- The intro video stays on YouTube. Do not download or rehost it.
- Keep the Facebook and Instagram links.

## Content

- Keep the FACE4Kids® mark, including the registered trademark symbol, everywhere the live site uses it.
- The copyright line is `©Copyright 2010 - YEAR© by Fitness And Character Education, Inc.` The start year stays 2010. The end year is set with JavaScript and the HTML includes the current year as the starting value.
