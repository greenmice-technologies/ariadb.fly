---
title: "FAQ"
description: "What AriaDB stores, who it is for, and how a deployment is delivered."
translationKey: faq
contentStatus: "canonical-en"
---

### What is AriaDB?

AriaDB is a database for aeronautical information. It stores an AIXM 5.1 baseline: features, time slices, geometry, and the relationships between features. Applications for data maintenance, maps, and digital NOTAM use that baseline. [Product overview]({{< relref "/product" >}}).

### Who is it for?

ANSPs and national AIS providers, and the suppliers who integrate with the data those organisations publish.

### How does time work?

Each change is a time slice with a valid interval. A query names an instant and receives the slices in force then. An AIRAC amendment is a group of slices that share an effective date. Earlier slices stay in the database. [Data model]({{< relref "/product/data-model" >}}).

### Can an existing AIXM 5.1 dataset be loaded?

Yes. An import writes the file into the same schema the API uses, as features and time slices.

### How do maps stay aligned with the database?

Map layers are published from the same PostGIS database. A WFS query can filter on validity time, so the map shows the slices the API would return for that instant. [Interfaces]({{< relref "/product/interfaces" >}}).

### Where does a deployment run?

On infrastructure the customer controls, or as a service operated by Greenmice Technologies. Accounts and stored data belong to that deployment. [Deployment]({{< relref "/product/deployment" >}}).

### Is there a public download?

No. The packages are licensed. Write to [info@greenmice.it](mailto:info@greenmice.it) to discuss a deployment.

### Where is the documentation for operators?

Operator guides will be published as the maintenance and NOTAM applications settle. This site describes the database and the way it is delivered. Questions about a specific deployment go to [info@greenmice.it](mailto:info@greenmice.it).
