---
title: Home
description: AriaDB stores AIXM 5.1 aeronautical data as a system of record, with each feature valid at a known instant.
translationKey: home
contentStatus: canonical-en
build:
  list: never
---

<section class="chapter">

<p class="kicker">Baseline</p>

## The features that are in force, in one place

Aerodromes, airspace, navaids, routes, and the rest of the AIXM 5.1 catalogue live in one PostgreSQL database, with PostGIS geometry and the relationships the model defines. A change is recorded as a new time slice, so the baseline can be read at the instant that matters.

[Read the data model]({{< relref "/product/data-model" >}})

</section>

<section class="chapter">

<p class="kicker">Interfaces</p>

## The same baseline, for every client

Maintenance applications use the REST API. A three-dimensional view reads CZML. Map clients query the features through WFS, filtered by validity time. Each of these is a view of the same records.

[See the interfaces]({{< relref "/product/interfaces" >}})

</section>

<section class="chapter">

<p class="kicker">Deployment</p>

## On your infrastructure, or operated for you

AriaDB runs where the aeronautical data has to stay: on systems the organisation controls, or as a service operated for that organisation. Accounts, roles, and stored features belong to that deployment.

[How a deployment works]({{< relref "/product/deployment" >}})

</section>

<section class="why">

## Why AriaDB

<ul>
<li><strong>AIXM 5.1 is the schema.</strong> Import, storage, and the API use the same feature model.</li>
<li><strong>Time is part of the data.</strong> Each feature carries the interval in which its properties are valid.</li>
<li><strong>One baseline for the operation.</strong> Data maintenance, maps, and digital NOTAM refer to the same features.</li>
</ul>

</section>

## Talk to us {#contact}

AriaDB is licensed to ANSPs and national AIS providers. Tell us the region you publish for and how you want to run the database.

**[Contact us]({{< relref "/contact" >}})** · [Product overview]({{< relref "/product" >}})
