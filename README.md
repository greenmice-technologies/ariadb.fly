# ARIA

Public website for ARIA, the AIXM 5.1 aeronautical information database from Greenmice Technologies.

English is the maintained language. The site is a Hugo project on the `hugo-agency-web` theme.

## What this site says

The site is a single page.

- `content/en/_index.md` — every section below the hero, including FAQ, contact, and legal text
- `data/en/home/hero.yaml` — hero
- `config/_default/menus.en.yaml` — menu anchors
- `static/images/product/` — screenshots

The former page URLs redirect to the home page through `aliases`. The earlier pages are kept in `archive/`, which Hugo does not build.

## Domain

The public site is [https://ariadb.fly/](https://ariadb.fly/). `static/CNAME` is `ariadb.fly`. DNS for the apex is the four GitHub Pages A records, and `www` is a CNAME to `greenmice-technologies.github.io`. GitHub Pages issues the certificate after a deploy that publishes this CNAME.

Product contact on the site is [geosolutions@greenmice.it](mailto:geosolutions@greenmice.it). Company and legal contact is [info@greenmice.it](mailto:info@greenmice.it).

## Local commands

```bash
npm install
hugo server
npm run build
```

`npm run build` runs `hugo --cleanDestinationDir`. Treat `public/` as build output.
