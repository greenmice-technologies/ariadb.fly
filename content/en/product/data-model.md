---
title: "Data model"
description: "How AriaDB stores AIXM 5.1 features, time slices, geometry, and tenants."
layout: overview
translationKey: data-model
contentStatus: "canonical-en"
---

AriaDB stores aeronautical information as AIXM 5.1. The exchange model is the schema of the database: feature types, properties, and associations are tables and relations, and geometry is a PostGIS column on the feature.

## Features

The catalogue follows AIXM 5.1. It includes the features an AIS publishes for operations and for the AIP: aerodromes and heliports, runways and taxiways, airspace, points and navaids, routes and procedures, and the organisations and services attached to them.

A feature keeps its identifier across updates. Properties that change over time are stored on a time slice of that feature.

## Time

AIXM temporality is built into the schema. Each time slice has an interpretation and a valid interval. Reading the database at an instant returns the slices in force then. An AIRAC amendment is a set of slices that become effective together. History stays in the database, so an earlier effective date can still be queried.

## Geometry

Coordinates live with the feature they describe. When a time slice changes a shape, the geometry that maps and spatial queries use is updated with it. Map layers and the API therefore describe the same outline for the same instant.

## Tenants

One deployment can hold the data of more than one state or region. Each tenant's features stay in their own scope. A worldwide or regional reference set can sit beside a tenant's operational data, and clients read the set they are allowed to see.

[Interfaces that read this model]({{< relref "/product/interfaces" >}}) · [Product overview]({{< relref "/product" >}})
