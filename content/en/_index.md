---
title: Home
description: ARIA manages AIXM aeronautical data and FIXM flight data, with time slices, references, and geometry resolved in one authoritative source.
translationKey: home
contentStatus: canonical-en
aliases:
  - /product/
  - /product/data-model/
  - /product/interfaces/
  - /product/deployment/
  - /about/
  - /contact/
  - /faq/
  - /privacy/
  - /terms/
  - /cookies/
---

<section id="overview" class="chapter">

<p class="kicker">Overview</p>

## One authoritative source for aeronautical data

ARIA is the platform to ingest, manage, and distribute aeronautical data in AIXM format. The database is the single authoritative source for the state of every aeronautical feature, and it resolves temporality, references, and geometry automatically.

<figure>
<img class="screenshot" src="/images/product/airport-3d.jpg" width="1600" height="900" alt="Three-dimensional view of an airport, with buildings, runways, and aprons drawn over imagery" loading="lazy">
<figcaption>Airport features in the 3D view.</figcaption>
</figure>

Aerodromes, airspace, navaids, routes, procedures, and the organisations that own them live in PostgreSQL with PostGIS, following the AIXM feature model. ICAO Annex 15 and PANS-AIM ask for digital data sets, and ARIA is built for that work.

</section>

<section id="import" class="chapter">

<p class="kicker">Import and export</p>

## AIXM files in, the version you need out

Imported AIXM data is split by time slice and loaded into the database. Import and export accept custom filters to select the data to process. On export you choose the target AIXM version, and the conversion rules between versions are applied automatically.

| Data format | Supported |
|---|---|
| AIXM 5.0 (.xml) | Yes |
| AIXM 5.1 (.xml) | Yes |
| AIXM 5.1.1 (.xml) | Yes |
| AIXM 5.2 (.xml) | Yes |
| Event extension for Digital NOTAM (`www.aixm.aero/schema/5.1/event`) | Yes |

| Source | What it does |
|---|---|
| File import | Loads AIXM documents directly (5.0 to 5.2, Event) |
| SWIM connectors | Acquires data continuously from SWIM services |
| JMS queues | Consumes messages from JMS queues as an ingest source |

</section>

<section id="data" class="chapter">

<p class="kicker">Data model</p>

## The time slice is the unit of ingest

<ol class="flow">
<li>AIXM file</li>
<li>Split by time slice</li>
<li>xlink resolution</li>
<li>ARIA database</li>
</ol>

Each feature is broken into its time slices at import, and every time slice is tracked and stored on its own. Local xlink references in a document are resolved and reconciled with the identifiers of the features in the database, so links stay consistent across later imports.

The database keeps the full history of each feature. Later imports add to the state or correct it without losing information. One deployment can hold the data of more than one state or region, each tenant in its own scope.

</section>

<section id="time" class="chapter">

<p class="kicker">Temporality</p>

## The state of a feature at any instant

ARIA checks the temporal validity of stored time slices and computes the effective validity, also after later corrections:

- validity of the time slice time parameters
- no overlap between time slices
- recalculation of validity after corrections

<ul class="cards">
<li><strong>Dynamic scenario.</strong> Considers every overlapping time slice, temporary changes included, to give the real state of a feature at an instant.</li>
<li><strong>Static scenario.</strong> Leaves temporary changes out and computes the state from permanent changes only, for a stable reference view.</li>
</ul>

<figure>
<img class="screenshot" src="/images/product/timeline.jpg" width="1400" height="938" alt="Timeline of an apron feature: a baseline slice, two temporary slices, and the resolved intervals" loading="lazy">
<figcaption>Time slices of an apron and the resolved states.</figcaption>
</figure>

</section>

<section id="maps" class="chapter">

<p class="kicker">Geometry and maps</p>

## Geometry for every resolved state, in 2D and 3D

For each resolved state ARIA computes the geometry of the feature, including shapes that depend on other referenced features. The result is available on a map, with time kept in step between the 2D and 3D views.

<figure>
<img class="screenshot" src="/images/product/airspace-europe.jpg" width="1271" height="668" alt="Airspace volume and dashed boundaries over western Europe on a three-dimensional globe" loading="lazy">
<figcaption>Airspace volume and boundaries on the 3D globe.</figcaption>
</figure>

<figure>
<img class="screenshot" src="/images/product/routes-3d.jpg" width="1271" height="668" alt="Three-dimensional corridors converging on a restricted area, with navigation points around them" loading="lazy">
<figcaption>Corridors, restricted volumes, and navigation points at one instant.</figcaption>
</figure>

Spatial and temporal indexing of the AIXM data lets ARIA serve interactive aeronautical maps, in OGC standard formats and in formats suited to dynamic 3D.

<ul class="cards">
<li><strong>WMS</strong> Rendered maps for GIS and web clients.</li>
<li><strong>WFS</strong> Vector access to features with queries, including validity time.</li>
<li><strong>GeoJSON</strong> Direct integration with web applications.</li>
<li><strong>GeoPackage</strong> Offline distribution in a standard format.</li>
<li><strong>CZML</strong> Dynamic 3D scenes that evolve over time.</li>
<li><strong>More</strong> Further OGC formats on request.</li>
</ul>

Applications that maintain data use a REST API described with OpenAPI. Accounts and roles decide who may read or write each tenant.

<figure>
<img class="screenshot" src="/images/product/aerodrome-map.jpg" width="1280" height="728" alt="Aerodrome map with runways, taxiways, aprons, and approach lighting over aerial imagery" loading="lazy">
<figcaption>Aerodrome map with a time bar.</figcaption>
</figure>

</section>

<section id="notam" class="chapter">

<p class="kicker">Digital NOTAM</p>

## Digital NOTAMs from Event features

When an import contains features of the AIXM Event extension, ARIA extracts the Digital NOTAMs they carry and makes them available as first-class objects next to the aeronautical features they affect.

<ol class="flow">
<li>Event feature</li>
<li>Digital NOTAM extraction</li>
<li>Available in ARIA</li>
</ol>

</section>

<section id="fixm" class="chapter">

<p class="kicker">FIXM</p>

## Flights next to the aeronautical data

ARIA also handles flight data in FIXM. Flights are computed from the messages received and sit in the same workspace as the aeronautical features and the Digital NOTAMs.

<figure>
<img class="screenshot" src="/images/product/flights-airspace.jpg" width="1271" height="650" alt="Labelled flights and their tracks near a coastline, next to red airspace volumes in a three-dimensional view" loading="lazy">
<figcaption>Flights and airspace volumes in the same 3D view.</figcaption>
</figure>

<figure>
<img class="screenshot" src="/images/product/flight-live.jpg" width="1271" height="650" alt="A selected live flight with its route, flight level, and track beside an airspace volume" loading="lazy">
<figcaption>A selected flight, with departure, destination, and flight level.</figcaption>
</figure>

</section>

<section id="deployment" class="chapter">

<p class="kicker">Deployment</p>

## On your infrastructure, or operated for you

<ul class="cards">
<li><strong>On your infrastructure.</strong> The database and its API run on systems your organisation controls, the usual choice when data has to stay inside the ANSP.</li>
<li><strong>Operated for you.</strong> Greenmice Geosolutions runs the deployment for one or more tenants, each in its own scope.</li>
</ul>

A deployment includes the AIXM database, the REST and CZML API, and the map services. Loading an existing AIXM data set is part of bringing a region online. Third parties can be given metered access when the publisher wants the data to feed other systems, such as an EFB or a U-space service.

</section>

<section id="faq" class="chapter">

<p class="kicker">FAQ</p>

## Common questions

<details>
<summary>Who is it for?</summary>
<p>ANSPs and national AIS providers, and the suppliers who integrate with the data those organisations publish.</p>
</details>

<details>
<summary>How does time work?</summary>
<p>Each change is a time slice with a valid interval. A query names an instant and receives the state in force then. An AIRAC amendment is a group of slices that share an effective date. Earlier slices stay in the database.</p>
</details>

<details>
<summary>Can an existing AIXM data set be loaded?</summary>
<p>Yes. AIXM 5.0, 5.1, 5.1.1, and 5.2 files are imported as features and time slices.</p>
</details>

<details>
<summary>Is there a public download?</summary>
<p>No. The packages are licensed. Write to us to discuss a deployment.</p>
</details>

</section>

<section id="contact" class="chapter why">

<p class="kicker">Contact</p>

## Let’s talk about your aeronautical data

Greenmice Geosolutions develops software to manage aeronautical data and distribute it according to the AIXM standards. Ask for a demo of ARIA, or tell us about your AIM data pipeline: the state or region you publish for, where the system should run, and who will use it.

**[geosolutions@greenmice.it](mailto:geosolutions@greenmice.it)** · [geosolutions.greenmice.it](https://geosolutions.greenmice.it/)

</section>

<section class="chapter legal" aria-label="Legal and company details">

<details id="privacy">
<summary>Privacy Policy</summary>

Greenmice Geosolutions S.r.l. publishes this website and ARIA. This page covers the website. A deployment of the database is covered by the agreement with the organisation that runs it.

#### This website

The pages are static files. The site does not run analytics and does not set advertising cookies.

If you email [geosolutions@greenmice.it](mailto:geosolutions@greenmice.it), we use your address and the message to answer you. We keep that correspondence for as long as the exchange, and any legal duty that follows from it, requires.

#### A deployment

Accounts, aeronautical data, and logs of a deployment stay on the systems of whoever operates it: the customer, or Greenmice Geosolutions when the service is operated for the customer. The operator of that deployment decides how that data is handled. This website does not receive the contents of a deployment.

#### Your rights

Under the GDPR you can ask for access, correction, deletion, restriction, objection, and portability of personal data we hold about you from this website.

For a request about this website, write to [geosolutions@greenmice.it](mailto:geosolutions@greenmice.it).

Greenmice Geosolutions S.r.l., Piazzale delle Provincie 8, 00162 Rome, Italy. VAT ID 17505441000.

</details>

<details id="terms">
<summary>Terms of Service</summary>

These terms cover this website. Greenmice Geosolutions S.r.l. publishes it. The ARIA software is provided under a separate licence agreed with the customer. These terms do not replace that licence.

#### The website

You may read these pages. They describe the product as it is offered. The application packages are not available for public download. To discuss a deployment, [contact us](#contact).

#### The software

A deployment runs on infrastructure the customer controls, or on infrastructure Greenmice Geosolutions operates for the customer. The operator of that deployment is responsible for the accounts on it, the aeronautical data stored in it, the backups, and the address it is reached from.

#### Contact

Questions about these terms: [geosolutions@greenmice.it](mailto:geosolutions@greenmice.it).

Greenmice Geosolutions S.r.l., Piazzale delle Provincie 8, 00162 Rome, Italy. VAT ID 17505441000.

</details>

<details id="cookies">
<summary>Cookie Notice</summary>

#### This website

The pages are static files. This website does not set analytics or advertising cookies.

If a deployment of ARIA stores values in a browser, that storage belongs to the operator of the deployment and is described in the notice that deployment shows. Those values are not sent to this website.

</details>

<details id="company">
<summary>Company details</summary>

Greenmice Geosolutions S.r.l., Piazzale delle Provincie 8, 00162 Rome, Italy. Email [geosolutions@greenmice.it](mailto:geosolutions@greenmice.it), mobile <a href="tel:+393283615959">+39 328 3615959</a>. VAT ID 17505441000. Share capital EUR 10,000.00 fully paid.

</details>

</section>
