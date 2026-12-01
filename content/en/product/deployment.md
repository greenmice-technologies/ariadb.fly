---
title: "Deployment"
description: "How AriaDB is delivered: on the customer's infrastructure or operated for them, on PostgreSQL and PostGIS."
layout: overview
translationKey: deployment
contentStatus: "canonical-en"
---

Each AriaDB deployment belongs to the organisation that publishes the aeronautical information. That organisation decides where the database runs and who may use it.

## Where it runs

Two delivery models are offered:

- **On the customer's infrastructure.** The database and its API run on systems the organisation controls. That is the usual arrangement when the data has to stay inside the ANSP.
- **Operated for the customer.** Greenmice Technologies runs the deployment for one or more tenants. Each tenant's data stays in its own scope.

In both cases the engine is PostgreSQL with PostGIS. Accounts, roles, and the stored features belong to that deployment. A third party can be given metered access to the API or to the map services when the publisher wants the baseline to feed other systems, such as an EFB or a U-space service.

## What you receive

A deployment includes the AIXM 5.1 database, the REST and CZML API, and the map services that publish the baseline. Loading an existing AIXM 5.1 dataset is part of bringing a region online.

The packages are licensed. They are not published for public download. Write to us with the state or region you publish for, whether you want the system on your infrastructure or operated for you, and who will use it.

**[Contact us]({{< relref "/contact" >}})** · [Product overview]({{< relref "/product" >}})
