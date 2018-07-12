# 10. Broker Services: Learning Registry Technical Specification V BS:0.50.1

See the [Change Log](#change-log) for links to prior stable versions.

Major changes and additions from the prior version (0.24.0) are marked with ▲.

Significant deletions use ~~strikethrough text~~.

Features to be deprecated in a future version are indicated with ▼.

This document is part of one or more versions of the [Learning](Technical-Spec.md) [Registry](Technical-Spec.md) [Technical](Technical-Spec.md) [Specification](Technical-Spec.md). It may contain links to other parts of the Specification. These links may link to the most recent version of a part, not to the version of the part that corresponds to this version of this part. Go to the appropriate version of the Specification that links to this version of this part, and follow the links there to the referenced part to find the version of the part that corresponds to this version of this part.

This document is part of the [Learning](Technical-Spec.md) [Registry](Technical-Spec.md) [Technical](Technical-Spec.md) [Specification](Technical-Spec.md). It describes one type of services and APIs deployable at nodes in a Learning Registry Distribution Network.

This document is not standalone. The reader should be familiar with other parts of the specification, including, but not limited to:

-   [General](General-Matter.md) [Matter](General-Matter.md), including Licenses, Notation, Versioning, Glossary, References
-   [Resource](Resource-Distribution-Network-Model.md) [Distribution](Resource-Distribution-Network-Model.md) [Network](Resource-Distribution-Network-Model.md) [Model](Resource-Distribution-Network-Model.md)
-   [Resource](Resource-Data-Data-Model.md) [Data](Resource-Data-Data-Model.md) [Data](Resource-Data-Data-Model.md) [Models](Resource-Data-Data-Model.md)
-   [Identity](Identity-Trust-Auth-and-Security.md), [Trust](Identity-Trust-Auth-and-Security.md), [Authentication](Identity-Trust-Auth-and-Security.md), [Security](Identity-Trust-Auth-and-Security.md)
-   [Data](Data-Model-and-API-Attributes-and-Behaviors.md) [Model](Data-Model-and-API-Attributes-and-Behaviors.md) [and](Data-Model-and-API-Attributes-and-Behaviors.md) [API](Data-Model-and-API-Attributes-and-Behaviors.md) [Attributes](Data-Model-and-API-Attributes-and-Behaviors.md) [and](Data-Model-and-API-Attributes-and-Behaviors.md) [Behaviors](Data-Model-and-API-Attributes-and-Behaviors.md)
-   [Other](Services-and-APIs.md) [Services](Services-and-APIs.md) including [Distribution](Distribution-Services.md), [Publish](Publish-Services.md), [Access](Access-Services.md), [Management](Mgmt-Admin-and-Discovery-Services.md)/[Administration](Mgmt-Admin-and-Discovery-Services.md)/[Discovery](Mgmt-Admin-and-Discovery-Services.md)
-   [Learning](Operations.md) [Registry](Operations.md) [Operations](Operations.md)

In particular, the reader needs to be aware that specific criteria for the services and APIs are presented in the [Data](Data-Model-and-API-Attributes-and-Behaviors.md) [Model](Data-Model-and-API-Attributes-and-Behaviors.md) [and](Data-Model-and-API-Attributes-and-Behaviors.md) [API](Data-Model-and-API-Attributes-and-Behaviors.md) [Attributes](Data-Model-and-API-Attributes-and-Behaviors.md) [and](Data-Model-and-API-Attributes-and-Behaviors.md) [Behaviors](Data-Model-and-API-Attributes-and-Behaviors.md) part, the [Resource](Resource-Data-Data-Model.md) [Data](Resource-Data-Data-Model.md) [Data](Resource-Data-Data-Model.md) [Models](Resource-Data-Data-Model.md) part describes the data that broker services process, and the [Identity](Identity-Trust-Auth-and-Security.md), [Trust](Identity-Trust-Auth-and-Security.md), [Authentication](Identity-Trust-Auth-and-Security.md), [Security](Identity-Trust-Auth-and-Security.md) part describes security requirements.

## 10.1. [Broker Services](#broker-services)

Broker services operate at a network node to process, transform, augment, amplify or otherwise manipulate the resource data held at a node. No broker services are currently defined. Broker services may be defined in future drafts or versions of the specification.

## 10.2. [Change Log](#change-log)

*NB*: The change log only lists major updates to the specification.

*NB*: Updates and edits may not results in a version update.

*NB*: See the [Learning](Technical-Spec.md) [Registry](Technical-Spec.md) [Technical](Technical-Spec.md) [Specification](Technical-Spec.md) for prior change history not listed below.

| **Version** | **Date** | **Author** | **Change** |
|:-----------:|:--------:|:----------:|:----------:|
|             | 20110921 | DR         | This document extracted from the monolithic V 0.24.0 document. [Archived copy (V 0.24.0)](https://docs.google.com/document/d/1Yi9QEBztGRzLrFNmFiphfIa5EF9pbV5B6i9Tk4XQEXs/edit?hl=en_US) |
| 0.50.0      | 20110926 | DR         | Editorial updates to create stand alone version.Archived copy location TBD. (V BS:0.50.0) |
| Future      | TBD      |            | Archived copy location TBD. (V BS:x.xx.x) |
| 0.50.1      | 20130312 | JK         | This document extracted from the Google Doc and converted to RestructuredText. [Archive Copy (V BS:0.50.0)](https://docs.google.com/document/d/1-dasdKJ_gDW-YEi4S7-g8ODGOp5To9xfXR-qbZVwt-Q/edit) |

## 10.3. Working Notes and Placeholder Text
