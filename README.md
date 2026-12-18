# Garmin watch face support

[British Horizons](https://garmin.dex.moe/british-horizon) · [Report a bug](https://garmin.dex.moe/british-horizon#support) · [Privacy](https://garmin.dex.moe/british-horizon#privacy) · [Weather setup](https://garmin.dex.moe/british-horizon#weather)

This repository contains the static support site for Garmin watch faces by Dex Hunter. The report form prepares an email draft in the visitor’s mail app. Visitors review and send it themselves. The site has no database or server-side form processor.

## Edit the site

Edit `public/british-horizon.html`. It contains the page, styles and form script. Cloudflare Pages serves the HTML at the extensionless path. The `public` folder also contains the custom 404 page, redirects and HTTP headers.

For a quick local preview, run `python -m http.server 8000 --directory public` and open [the HTML page](http://localhost:8000/british-horizon.html). This simple preview does not apply Cloudflare redirects or headers.

## Publish

Push or merge your changes into `main`. Cloudflare Pages automatically deploys the `public` directory from [this repository](https://github.com/dexhunter/garmin.dex.moe) to [garmin-dex-moe-git.pages.dev](https://garmin-dex-moe-git.pages.dev/british-horizon). The project is named `garmin-dex-moe-git` and uses no build command or framework.

Check the commit status on GitHub or open **Workers & Pages → garmin-dex-moe-git → Deployments** in Cloudflare. Confirm the production commit matches your change, then check the links above. To undo a change, revert its commit on `main`.

Keep weather keys, credentials, reports and private watch builds out of this public repository.
