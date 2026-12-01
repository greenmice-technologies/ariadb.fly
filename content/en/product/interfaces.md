---
title: "Interfaces"
description: "REST, CZML, and WFS access to the AriaDB baseline, all filtered by the same validity time."
layout: overview
translationKey: interfaces
contentStatus: "canonical-en"
---

Every client of AriaDB reads the same features. The interface changes the shape of the answer. The validity time is the same question on each of them: which slices are in force at this instant.

## REST API

Applications that maintain aeronautical data use a REST API. The API is described with OpenAPI. A client lists features, reads one feature with its time slices, and writes a new slice when the data changes. Authentication and roles decide who may read or write each tenant.

An AIXM 5.1 dataset can be imported through the same service. The import creates features and time slices in the schema, so the file and the database stay in one model.

## CZML

A three-dimensional globe can request the same features as CZML. The document carries the geometry and the properties needed to draw the baseline, at the validity time of the request.

## Map services

The baseline is published as map layers over the same PostGIS database. Clients query those layers with WFS and narrow them with CQL, including a filter on validity time. Styles used for aeronautical features follow ICAO Annex 4 practice, so a consultation map and a data table can present one instant with a shared symbology.

WMS publication of those layers is part of the same map service and is still being completed. WFS is the query interface available today.

[Data model]({{< relref "/product/data-model" >}}) · [Deployment]({{< relref "/product/deployment" >}})
