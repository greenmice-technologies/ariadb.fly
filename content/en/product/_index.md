---
title: "Product"
description: "AriaDB is the AIXM 5.1 system of record for aeronautical information: features, time slices, and the services that read them."
layout: overview
translationKey: product
contentStatus: "canonical-en"
---

AriaDB holds the aeronautical baseline an ANSP or a national AIS provider works from. The database is built on AIXM 5.1. Each feature has a life in time, geometry is stored with the feature, and the relationships between features are part of the record.

Applications sit on that baseline. Data maintenance writes time slices. Map services publish the features that are valid at a chosen instant. A digital NOTAM refers to the features it changes.

## The data model

The catalogue covers the AIXM 5.1 features used to describe aerodromes, airspace, procedures, navaids, routes, and the organisations that own them. Temporality follows the AIXM time-slice model: a correction or an AIRAC amendment adds a slice, and a query asks for the slice in force at one instant.

[Read the data model]({{< relref "/product/data-model" >}}).

## The interfaces

A REST API, described with OpenAPI, is how applications create and read features. The same features are available as CZML for a three-dimensional view, and as WFS layers for map clients. Filters include the validity time, so a chart and a table can show the same instant.

[See the interfaces]({{< relref "/product/interfaces" >}}).

## The deployment

AriaDB runs on PostgreSQL with PostGIS. A deployment can hold more than one state's data, kept apart by tenant. Access is by account and role. The database is delivered on the customer's infrastructure, or operated for the customer.

[How a deployment works]({{< relref "/product/deployment" >}}) · [Contact us]({{< relref "/contact" >}}).
