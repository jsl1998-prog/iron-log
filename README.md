# Iron Log

> Also in this repo: **[Meal Match](meal-planner/)**, a swipe-together meal planner for couples.

Gym workout tracker that installs to your phone's home screen and works offline.

## Put it online (pick one, all free)

- **GitHub Pages:** create a repository, upload everything in this folder (keep the `icons` folder), then go to
  Settings → Pages → Deploy from branch → `main` / root. Your app is at `https://<username>.github.io/<repo>/`.
- **Netlify Drop:** open app.netlify.com/drop and drag this whole folder onto the page.
- **Cloudflare Pages:** Workers & Pages → Create → Pages → Upload assets → drop this folder.

It must be served over HTTPS (all three do this) for install and offline mode to work.

## Add it to your home screen

- **iPhone (Safari):** open the link → Share button → **Add to Home Screen** → Add.
- **Android (Chrome):** open the link → ⋮ menu → **Install app** (or **Add to Home screen**).

## Moving your data over

Data saved in the claude.ai version stays there. In that version: Settings → Export JSON → Copy.
In the installed app: Settings → paste into the Import box → Import and replace.

## Updating

Edit `index.html`, then change `VERSION` at the top of `sw.js` (for example `iron-log-v3`) and re-upload.
The app picks up the new version the next time it's opened with a connection.
