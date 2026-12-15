# Cerulean Observatory — homepage

Live at **https://ceruleanobservatory.com** (GitHub Pages).

- `site/index.html` — the whole page: wordmark, "Clear Your Orbit", links to Cerulean tools, Carl Sagan quote.
- `site/img/` — background: JWST NIRCam "Cosmic Cliffs" in the Carina Nebula (weic2205a), credit NASA, ESA, CSA, STScI; downscaled to 2560 and 1280 px from the ESA/Webb release.
- Tools: **Dashboard** → https://dashboard.ceruleanobservatory.com (repo `jdjacob/cerulean-dashboard`); **Risk Assessment** and **Orbit Fusion** are placeholders marked "Restricted Access". To switch one on, change its `<span class="btn off" …>` to `<a class="btn live" href="…">`.
- `.github/workflows/deploy.yml` publishes `site/` on every push to `main`.

DNS (GoDaddy): apex `A` records → 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153; `www` CNAME → jdjacob.github.io; `dashboard` CNAME → jdjacob.github.io.
