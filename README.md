# Garmin watch face support

[British Horizons](https://garmin.dex.moe/british-horizon) · [Report a bug](https://garmin.dex.moe/british-horizon#support) · [Privacy](https://garmin.dex.moe/british-horizon#privacy) · [Weather setup](https://garmin.dex.moe/british-horizon#weather)

This repository contains the static support site for Garmin watch faces by Dex Hunter. The report form prepares an email draft in the visitor’s mail app. Visitors review and send it themselves. The site has no database or server-side form processor.

## Edit the site

Edit `public/british-horizon.html`. It contains the page, styles and form script. Cloudflare Pages serves the HTML at the extensionless path. The `public` folder also contains the custom 404 page, redirects and HTTP headers.

For a quick local preview, run `python -m http.server 8000 --directory public` and open [the HTML page](http://localhost:8000/british-horizon.html). This simple preview does not apply Cloudflare redirects or headers.

## Publish

The Cloudflare Pages project is `garmin-dex-moe`. It uses Direct Upload. A GitHub commit alone does not publish changes.

Upload the **contents of public** as a ZIP in the Pages dashboard, or use an authenticated Wrangler installation from the repository root.

```sh
npx wrangler pages deploy public --project-name garmin-dex-moe
```

After deploying, check the live links above. Keep weather keys, credentials and private watch builds out of this public repository.
