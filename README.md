# AriaDB

Public website for AriaDB, the AIXM 5.1 aeronautical information database from Greenmice Technologies.

English is the maintained language. The site is a Hugo project on the `hugo-agency-web` theme.

## What this site says

- `content/en/_index.md` and `data/en/home/hero.yaml` — home page
- `content/en/product/` — product overview, data model, interfaces, deployment
- `content/en/about.md`, `contact.md`, `faq.md`, `privacy.md`, `terms.md`, `cookies.md`

The pages describe the database and how it is delivered. Operator manuals for the maintenance and NOTAM applications are not part of this first cut.

## Domain

The public site is [https://ariadb.fly/](https://ariadb.fly/). `static/CNAME` is `ariadb.fly`. DNS for the apex is the four GitHub Pages A records, and `www` is a CNAME to `greenmice-technologies.github.io`. GitHub Pages issues the certificate after a deploy that publishes this CNAME.

Contact on the site is [info@greenmice.it](mailto:info@greenmice.it).

## Local commands

```bash
npm install
hugo server
npm run build
```

`npm run build` runs `hugo --cleanDestinationDir`. Treat `public/` as build output.
