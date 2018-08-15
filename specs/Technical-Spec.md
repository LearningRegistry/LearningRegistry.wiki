# Learning Registry Technical Specification V 0.51.0

See the [Change Log](#change-log) for links to prior stable versions.

<span style="background-color:#d9ead3">Major changes and additions from the prior version (0.50.1) are marked with ▲.</span>

Significant deletions use <span style="color:#cc0000">~~strikethrough text~~</span>.

<span style="background-color:#ffe599">Features to be deprecated in a future version are indicated with ▼.</span>

**This document is the whole of the Learning Registry Technical Specification.**

## Technical Specification Introduction

This document provides the technical specification for the Learning
Registry. It specifies the network model, data models and APIs. It does
not specify policy-based operational procedures or the instantiation or
deployment of the Learning Registry. It does not specify internal data
models or internal APIs. The specification focuses on the APIs used by
external agents and the data models and APIs required for overall
operations of a network and general interoperability of external agents.
While targeted at a document-oriented infrastructure, the specification
itself is independent of any particular toolset. The document is
currently a work in progress; its structure, organization and content
are subject to change.

## Technical Specification Contents

- [1. General Matter: Learning Registry Technical Specification - V GM:0.51.0](General-Matter)
  - [1.1. Learning Registry Overview](General-Matter#11-learning-registry-overview)
  - [1.2. Specification License](General-Matter#12-specification-license)
  - [1.3. Notation](General-Matter#13-notation)
  - [1.4. Conformance](General-Matter#14-conformance)
  - [1.5. Specification Versioning](General-Matter#15-specification-versioning)
  - [1.6. Technical Specification Overview](General-Matter#16-technical-specification-overview)
    - [1.6.1. Design Principles](General-Matter#161-design-principles)
  - [1.7. Glossary](General-Matter#17-glossary)
  - [1.8. References](General-Matter#18-references)
  - [1.9. Change Log](General-Matter#19-change-log)
  - [1.10. Working Notes and Placeholder Text](General-Matter#110-working-notes-and-placeholder-text)
- [2. Resource Distribution Network Model: Learning Registry Technical Specification V NM:0.50.1](Resource-Distribution-Network-Model)
  - [2.1. Resource Distribution Network Model](Resource-Distribution-Network-Model#21-resource-distribution-network-model)
    - [2.1.1. Network Nodes and Node Services](Resource-Distribution-Network-Model#211-network-nodes-and-node-services)
    - [2.1.2. Network Topology](Resource-Distribution-Network-Model#212-network-topology)
    - [2.1.3. Network Data Models](Resource-Distribution-Network-Model#213-network-data-models)
    - [2.1.4. Network Description](Resource-Distribution-Network-Model#214-network-description)
  - [2.2. Change Log](Resource-Distribution-Network-Model#22-change-log)
  - [2.3. Working Notes and Placeholder Text](Resource-Distribution-Network-Model#23-working-notes-and-placeholder-text)
- [3. Resource Data Data Model: Learning Registry Technical Specification V RM:0.51.0](Resource-Data-Data-Model)
  - [3.1. Resource Data Data Models](Resource-Data-Data-Model#31-resource-data-data-models)
    - [3.1.1. Resource Data Description Data Model](Resource-Data-Data-Model#311-resource-data-description-data-model)
    - [3.1.2. Metadata Formats](Resource-Data-Data-Model#312-metadata-formats)
    - [3.1.3. Paradata Formats](Resource-Data-Data-Model#313-paradata-formats)
    - [3.1.4. Resource Data](Resource-Data-Data-Model#314-resource-data)
    - [3.1.5. Tombstones](Resource-Data-Data-Model#315-tombstones)
  - [3.2. Change Log](Resource-Data-Data-Model#32-change-log)
  - [3.3. Working Notes and Placeholder Text](Resource-Data-Data-Model#33-working-notes-and-placeholder-text)
- [4. Identity, Trust, Auth and Security: Learning Registry Technical Specification V IT:0.51.0](Identity-Trust-Auth-and-Security)
  - [4.1. Identity and Digital Signatures](Identity-Trust-Auth-and-Security#41-identity-and-digital-signatures)
    - [4.1.1. Signing a Resource Data Description Document](Identity-Trust-Auth-and-Security#411-signing-a-resource-data-description-document)
    - [4.1.2. Validation the Signature of a Resource Data Description Document](Identity-Trust-Auth-and-Security#412-validation-the-signature-of-a-resource-data-description-document)
  - [4.2. Authorization and Authentication](Identity-Trust-Auth-and-Security#42-authorization-and-authentication)
    - [4.2.1. Authentication](Identity-Trust-Auth-and-Security#421-authentication)
    - [4.2.2. Authorization](Identity-Trust-Auth-and-Security#422-authorization)
    - [4.2.3. Network Communications Security](Identity-Trust-Auth-and-Security#423-network-communications-security)
    - [4.2.4. Network Ports](Identity-Trust-Auth-and-Security#424-network-ports)
  - [4.3. Trust](Identity-Trust-Auth-and-Security#43-trust)
  - [4.4. Security and Information Assurance](Identity-Trust-Auth-and-Security#44-security-and-information-assurance)
  - [4.5. Change Log](Identity-Trust-Auth-and-Security#45-change-log)
  - [4.6. Working Notes and Placeholder Text](Identity-Trust-Auth-and-Security#46-working-notes-and-placeholder-text)
- [5. Data Model and API Attributes and Behaviors: Learning Registry Technical Specification V RQ:0.50.1](Data-Model-and-API-Attributes-and-Behaviors)
  - [5.1. Common Data Model and API Attributes and Behaviors](Data-Model-and-API-Attributes-and-Behaviors#51-common-data-model-and-api-attributes-and-behaviors)
    - [5.1.1. Data Model Attributes](Data-Model-and-API-Attributes-and-Behaviors#511-data-model-attributes)
    - [5.1.2. API Attributes and Behaviors](Data-Model-and-API-Attributes-and-Behaviors#512-api-attributes-and-behaviors)
- [6. Services and APIs: Learning Registry Technical Specification V SA:0.50.1](Services-and-APIs)
  - [6.1. Services and APIs](Services-and-APIs#61-services-and-apis)
  - [6.2. Change Log](Services-and-APIs#62-change-log)
  - [6.3. Working Notes and Placeholder Text](Services-and-APIs#63-working-notes-and-placeholder-text)
- [7. Distribution Services: Learning Registry Technical Specification V DS:0.50.1](Distribution-Services)
  - [7.1. Resource Data Distribution Service](Distribution-Services#71-resource-data-distribution-service)
    - [7.1.1. API: Data Distribution](Distribution-Services#711-api-data-distribution)
    - [7.1.2. Resource Distribution: Source Node Process](Distribution-Services#712-resource-distribution-source-node-process)
    - [7.1.3. Resource Distribution: Destination Node Process](Distribution-Services#713-resource-distribution-destination-node-process)
    - [7.1.4. API: Destination Node Information](Distribution-Services#714-api-destination-node-information)
    - [7.1.5. Resource Distribution: Destination Node Information](Distribution-Services#715-resource-distribution-destination-node-information)
    - [7.1.6. Service Description](Distribution-Services#716-service-description)
  - [7.2. Change Log](Distribution-Services#72-change-log)
  - [7.3. Working Notes and Placeholder Text](Distribution-Services#73-working-notes-and-placeholder-text)
- [8. Publish Services: Learning Registry Technical Specification V PS:0.50.1](Publish-Services)
  - [8.1. Resource Data Publish Services](Publish-Services#81-resource-data-publish-services)
    - [8.1.1. Basic Publish Service](Publish-Services#811-basic-publish-service)
    - [8.1.2. SWORD Publish Service](Publish-Services#812-sword-publish-service)
    - [8.1.3. Basic Delete Service](Publish-Services#813-basic-delete-service)
    - [8.1.4. Change Log](Publish-Services#814-change-log)
    - [8.1.5. Working Notes and Placeholder Text](Publish-Services#815-working-notes-and-placeholder-text)
- [9. Access Services: Learning Registry Technical Specification V AS:0.50.1](Access-Services)
  - [9.1. Resource Data Access Services](Access-Services#91-resource-data-access-services)
    - [9.1.1. Basic Obtain Service](Access-Services#911-basic-obtain-service)
    - [9.1.2. Basic Harvest Service](Access-Services#912-basic-harvest-service)
    - [9.1.3. OAI-PMH Harvest Service](Access-Services#913-oai-pmh-harvest-service)
- [10. Broker Services: Learning Registry Technical Specification V BS:0.50.1](Broker-Services)
  - [10.1. Broker Services](Broker-Services#101-broker-services)
  - [10.2. Change Log](Broker-Services#102-change-log)
  - [10.3. Working Notes and Placeholder Text](Broker-Services#103-working-notes-and-placeholder-text)
- [11. Management, Administrative and Discovery Services: Learning Registry Technical Specification V MS:0.50.1](Mgmt-Admin-and-Discovery-Services)
  - [11.1. Administrative Services](Mgmt-Admin-and-Discovery-Services#111-administrative-services)
    - [11.1.1. Network Node Status Service](Mgmt-Admin-and-Discovery-Services#1111-network-node-status-service)
    - [11.1.2. Network Node Description Service](Mgmt-Admin-and-Discovery-Services#1112-network-node-description-service)
    - [11.1.3. Network Node Services Service](Mgmt-Admin-and-Discovery-Services#1113-network-node-services-service)
    - [11.1.4. Resource Distribution Network Policy Service](Mgmt-Admin-and-Discovery-Services#1114-resource-distribution-network-policy-service)
    - [11.1.5. Change Log](Mgmt-Admin-and-Discovery-Services#1115-change-log)
    - [11.1.6. Working Notes and Placeholder Text](Mgmt-Admin-and-Discovery-Services#1116-working-notes-and-placeholder-text)
- [12. Learning Registry Operations: Learning Registry Technical Specification V OP:0.50.1](Operations)
  - [12.1. Operations](Operations#121-operations)
  - [12.2. Networks and Communities](Operations#122-networks-and-communities)
  - [12.3. Building the Network Description](Operations#123-building-the-network-description)
    - [12.3.1. Establish a Network Node](Operations#1231-establish-a-network-node)
    - [12.3.2. Establish a Resource Distribution Network](Operations#1232-establish-a-resource-distribution-network)
    - [12.3.3. Establish a Network Community](Operations#1233-establish-a-network-community)
    - [12.3.4. Add a Network Node to a Resource Distribution Network](Operations#1234-add-a-network-node-to-a-resource-distribution-network)
    - [12.3.5. Adding Connections within a Resource Distribution Network](Operations#1235-adding-connections-within-a-resource-distribution-network)
    - [12.3.6. Connect Networks within a Community](Operations#1236-connect-networks-within-a-community)
    - [12.3.7. Connect Communities](Operations#1237-connect-communities)
  - [12.4. Maintaining Networks and Communities](Operations#124-maintaining-networks-and-communities)
    - [12.4.1. Change Network Node Description](Operations#1241-change-network-node-description)
    - [12.4.2. Delete a Network Node](Operations#1242-delete-a-network-node)
    - [12.4.3. Change Node Service Description](Operations#1243-change-node-service-description)
    - [12.4.4. Add Node Service](Operations#1244-add-node-service)
    - [12.4.5. Delete Node Service](Operations#1245-delete-node-service)
    - [12.4.6. Change Node Network Connectivity](Operations#1246-change-node-network-connectivity)
    - [12.4.7. Delete Node Network Connectivity](Operations#1247-delete-node-network-connectivity)
    - [12.4.8. Change Node Filters](Operations#1248-change-node-filters)
    - [12.4.9. Delete Node Filters](Operations#1249-delete-node-filters)
    - [12.4.10. Change Resource Distribution Network Description](Operations#12410-change-resource-distribution-network-description)
    - [12.4.11. Delete Resource Distribution Network Description](Operations#12411-delete-resource-distribution-network-description)
    - [12.4.12. Change Resource Distribution Network Policy](Operations#12412-change-resource-distribution-network-policy)
    - [12.4.13. Delete Resource Distribution Network Policy](Operations#12413-delete-resource-distribution-network-policy)
    - [12.4.14. Change Network Community Description](Operations#12414-change-network-community-description)
    - [12.4.15. Delete Network Community Description](Operations#12415-delete-network-community-description)
    - [12.4.16. Network Discovery](Operations#12416-network-discovery)
  - [12.5. Network Design](Operations#125-network-design)
  - [12.6. Resource Data Publication, Distribution and Access](Operations#126-resource-data-publication-distribution-and-access)
    - [12.6.1. Resource Data Persistence](Operations#1261-resource-data-persistence)
  - [12.7. Network Administration](Operations#127-network-administration)
  - [12.8. Change Log](Operations#128-change-log)
  - [12.9. Working Notes and Placeholder Text](Operations#129-working-notes-and-placeholder-text)

#### Change Log

*NB*: The change log only lists major updates to the specification.

*NB*: Updates and edits may not results in a version update.

*NB*: See the individual partsg of the Technical Specification for specific changes to that part.

| **Version** | **Date** | **Author** | **Change** |
|:-----------:|:--------:|:----------:|:----------:|
| 0.10.0 | 20110117 | DR | Initial public release (lacks resource data model). [Archived copy (V 0.10.0)](https://github.com/LearningRegistry/LearningRegistry/blob/master/docs/spec/Learning%20Registry%20Technical%20Specification%200.10.0.pdf)
| 0.15.0 | 20110222 | DR | Added filtering. Added basic harvest. Added resource data model. Added basic delete. [Archived copy (V 0.15.0)](https://github.com/LearningRegistry/LearningRegistry/blob/master/docs/spec/Learning%20Registry%20Technical%20Specification%200.15.0.pdf)
| 0.16.0 | 20110310 | DR | Added OAI-PMH harvest. Obtain extended to support by doc\_ID or by resource\_ID/locator access. Documented Obtain. Basic Harvest extended to support doc\_ID or by resource\_ID/locator access for GetRecord. [Archived copy (V 0.16.0)](https://github.com/LearningRegistry/LearningRegistry/blob/master/docs/spec/Learning%20Registry%20Technical%20Specification%200.16.0.pdf)
| 0.17.0 | 20110415 | DR | Clarified that services are optional, described operational requirements to provision services. Revised XSD to support OAI-PMH harvest by resouce\_ID. Clarified times are UTC 0. Clarified distributeAPI to uncouple it from other APIs. Add ToS checks to distribute and publish. Update reource doc to include ToS attribution. Added SWORD API. [Archived copy (V 0.17.0)](https://github.com/LearningRegistry/LearningRegistry/blob/master/docs/spec/Learning%20Registry%20Technical%20Specification%200.17.0.pdf)
| 0.20.0 | 20110422 | DR | Added digital signature k-v pairs to resource documents. Added public key k-v pairs to all description documents. Updated network and node policy descripitons. Added signature, trust, \... verification to publish. Added identity section. Defined ALL behavior for obtain for size limited. Defined returning spec JSON vs. stored JSON for obtain and harvest. Authn (none, basic, SSH, Oauth, \...). Authz (access keys). [Archived copy (V 0.20.0)](https://github.com/LearningRegistry/LearningRegistry/blob/master/docs/spec/Learning%20Registry%20Technical%20Specification%200.20.0.pdf)
| 0.21.0 | 20110706 | DR | Updated how to sign documents. Modified resource document description to restructure identity. Added JSONP to APIs. Obtain flow control (to be moved to a common location to add to other APIs). [Archived copy (V 0.21.0)](https://github.com/LearningRegistry/LearningRegistry/blob/master/docs/spec/Learning%20Registry%20Technical%20Specification%200.21.0.pdf)
| 0.22.0 | 20110708 | DR | Made resource doc type an open vocabulary. Added trust weight. Added requirement that a service document exist for a service. [Archived copy (V 0.22.0)](https://github.com/LearningRegistry/LearningRegistry/blob/master/docs/spec/Learning%20Registry%20Technical%20Specification%200.22.0.pdf)
| 0.23.0 | 20110921 | DR | Added k-v pair to mark documents as non distributable and process to block publication and distribution (take down process is policy, not part of the specification. Added checks on max doc size. Indicated that node time stamp is to be depricated. Indicated services to be deprecated. Documented obtain get interface. [Archived copy (V 0.23.0)](https://github.com/LearningRegistry/LearningRegistry/blob/master/docs/spec/Learning%20Registry%20Technical%20Specification%200.23.0.pdf)
| 0.24.0 | 20110921 | DR | Remove deprecated servcies (query, SRW, Sitemap). [Archived copy (V 0.24.0)](https://github.com/LearningRegistry/LearningRegistry/blob/master/docs/spec/Learning%20Registry%20Technical%20Specification%200.24.0.pdf)
| NA     | 20110921 | DR | This document extracted from the monolithic V 0.24.0 document.Archived copy NA
| 0.49.0 | 20110927 | DR | Changed license from OWA CLA 0.9 to OWA CLA 1.0. Added GM section on versioning.Archived copy location TBD (V 0.49.0)
| Future | TBD      |    | Add service code version to service documents (extracted from code on install). Renumber all documentmodels and service documents. Added node policy to control storage of attachments (default is stored). Add page size as service doc setting with flow control.Archived copy location TBD (V x.xx.x)
| Future | TBD      |    | ToS attribution output to OAI. Harvest flow control. Flow control to OAI. Logging/tracking emit as paradata to services. Assertion (relation/sameas) and trust documents. Deduplication service. RESTful APIs. Details of attachments on publish, obtain, harvest. Depricate node\_timestampArchived copy location TBD (V x.xx.x)
| Future | TBD      |    | XXXArchived copy location TBD (V x.xx.x)
| 0.50.1 | 20130312 | JK | Converted spec source format to RestructuredText. node\_timestamp removed from deprecation. [Archive copy (V 0.5x.x)](https://github.com/LearningRegistry/LearningRegistry/blob/master/docs/spec/Learning%20Registry%20Technical%20Specification%200.5x.x.pdf)
| 0.51.0 | 20140219 | jH | Updated version number and shading of changes only. Updates to the spec are in the [Resource Data Data Model](Resource-Data-Data-Model)

## Working Notes and Placeholder Text
