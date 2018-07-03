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

- [1. General Matter: Learning Registry Technical Specification - V GM:0.51.0](General-Matter.md)
  - [1.1. Learning Registry Overview](General-Matter.md#learning-registry-overview)
  - [1.2. Specification License](General-Matter.md#specification-license)
  - [1.3. Notation](General-Matter.md#notation)
  - [1.4. Conformance](General-Matter.md#conformance)
  - [1.5. Specification Versioning](General-Matter.md#specification-versioning)
  - [1.6. Technical Specification Overview](General-Matter.md#technical-specification-overview)
    - [1.6.1. Design Principles](General-Matter.md#design-principles)
  - [1.7. Glossary](General-Matter.md#glossary)
  - [1.8. References](General-Matter.md#references)
  - [1.9. Change Log](General-Matter.md#change-log)
  - [1.10. Working Notes and Placeholder Text](General-Matter.md#working-notes-and-placeholder-text)
- [2. Resource Distribution Network Model: Learning Registry Technical Specification V NM:0.50.1](Resource-Distribution-Network-Model.md)
  - [2.1. Resource Distribution Network Model](Resource-Distribution-Network-Model.md#resource-distribution-network-model)
    - [2.1.1. Network Nodes and Node Services](Resource-Distribution-Network-Model.md#network-nodes-and-node-services)
    - [2.1.2. Network Topology](Resource-Distribution-Network-Model.md#network-topology)
    - [2.1.3. Network Data Models](Resource-Distribution-Network-Model.md#network-data-models)
    - [2.1.4. Network Description](Resource-Distribution-Network-Model.md#network-description)
  - [2.2. Change Log](Resource-Distribution-Network-Model.md#change-log)
  - [2.3. Working Notes and Placeholder Text](Resource-Distribution-Network-Model.md#working-notes-and-placeholder-text)
- [3. Resource Data Data Model: Learning Registry Technical Specification V RM:0.51.0](Resource-Data-Data-Model.md)
  - [3.1. Resource Data Data Models](Resource-Data-Data-Model.md#resource-data-data-models)
    - [3.1.1. Resource Data Description Data Model](Resource-Data-Data-Model.md#resource-data-description-data-model)
    - [3.1.2. Metadata Formats](Resource-Data-Data-Model.md#metadata-formats)
    - [3.1.3. Paradata Formats](Resource-Data-Data-Model.md#paradata-formats)
    - [3.1.4. Resource Data](Resource-Data-Data-Model.md#resource-data)
    - [3.1.5. Tombstones](Resource-Data-Data-Model.md#tombstones)
  - [3.2. Change Log](Resource-Data-Data-Model.md#change-log)
  - [3.3. Working Notes and Placeholder Text](Resource-Data-Data-Model.md#working-notes-and-placeholder-text)
- [4. Identity, Trust, Auth and Security: Learning Registry Technical Specification V IT:0.51.0](Identity-Trust-Auth-and-Security.md)
  - [4.1. Identity and Digital Signatures](Identity-Trust-Auth-and-Security.md#identity-and-digital-signatures)
    - [4.1.1. Signing a Resource Data Description Document](Identity-Trust-Auth-and-Security.md#signing-a-resource-data-description-document)
    - [4.1.2. Validation the Signature of a Resource Data Description Document](Identity-Trust-Auth-and-Security.md#validation-the-signature-of-a-resource-data-description-document)
  - [4.2. Authorization and Authentication](Identity-Trust-Auth-and-Security.md#authorization-and-authentication)
    - [4.2.1. Authentication](Identity-Trust-Auth-and-Security.md#authentication)
    - [4.2.2. Authorization](Identity-Trust-Auth-and-Security.md#authorization)
    - [4.2.3. Network Communications Security](Identity-Trust-Auth-and-Security.md#network-communications-security)
    - [4.2.4. Network Ports](Identity-Trust-Auth-and-Security.md#network-ports)
  - [4.3. Trust](Identity-Trust-Auth-and-Security.md#trust)
  - [4.4. Security and Information Assurance](Identity-Trust-Auth-and-Security.md#security-and-information-assurance)
  - [4.5. Change Log](Identity-Trust-Auth-and-Security.md#change-log)
  - [4.6. Working Notes and Placeholder Text](Identity-Trust-Auth-and-Security.md#working-notes-and-placeholder-text)
- [5. Data Model and API Attributes and Behaviors: Learning Registry Technical Specification V RQ:0.50.1](Data-Model-and-API-Attributes-and-Behaviors.md)
  - [5.1. Common Data Model and API Attributes and Behaviors](Data-Model-and-API-Attributes-and-Behaviors.md#common-data-model-and-api-attributes-and-behaviors)
    - [5.1.1. Data Model Attributes](Data-Model-and-API-Attributes-and-Behaviors.md#data-model-attributes)
    - [5.1.2. API Attributes and Behaviors](Data-Model-and-API-Attributes-and-Behaviors.md#api-attributes-and-behaviors)
- [6. Services and APIs: Learning Registry Technical Specification V SA:0.50.1](Services-and-APIs.md)
  - [6.1. Services and APIs](Services-and-APIs.md#services-and-apis)
  - [6.2. Change Log](Services-and-APIs.md#change-log)
  - [6.3. Working Notes and Placeholder Text](Services-and-APIs.md#working-notes-and-placeholder-text)
- [7. Distribution Services: Learning Registry Technical Specification V DS:0.50.1](Distribution-Services.md)
  - [7.1. Resource Data Distribution Service](Distribution-Services.md#resource-data-distribution-service)
    - [7.1.1. API: Data Distribution](Distribution-Services.md#api-data-distribution)
    - [7.1.2. Resource Distribution: Source Node Process](Distribution-Services.md#resource-distribution-source-node-process)
    - [7.1.3. Resource Distribution: Destination Node Process](Distribution-Services.md#resource-distribution-destination-node-process)
    - [7.1.4. API: Destination Node Information](Distribution-Services.md#api-destination-node-information)
    - [7.1.5. Resource Distribution: Destination Node Information](Distribution-Services.md#resource-distribution-destination-node-information)
    - [7.1.6. Service Description](Distribution-Services.md#service-description)
  - [7.2. Change Log](Distribution-Services.md#change-log)
  - [7.3. Working Notes and Placeholder Text](Distribution-Services.md#working-notes-and-placeholder-text)
- [8. Publish Services: Learning Registry Technical Specification V PS:0.50.1](Publish-Services.md)
  - [8.1. Resource Data Publish Services](Publish-Services.md#resource-data-publish-services)
    - [8.1.1. Basic Publish Service](Publish-Services.md#basic-publish-service)
    - [8.1.2. SWORD Publish Service](Publish-Services.md#sword-publish-service)
    - [8.1.3. Basic Delete Service](Publish-Services.md#basic-delete-service)
    - [8.1.4. Change Log](Publish-Services.md#change-log)
    - [8.1.5. Working Notes and Placeholder Text](Publish-Services.md#working-notes-and-placeholder-text)
- [9. Access Services: Learning Registry Technical Specification V AS:0.50.1](Access-Services.md)
  - [9.1. Resource Data Access Services](Access-Services.md#resource-data-access-services)
    - [9.1.1. Basic Obtain Service](Access-Services.md#basic-obtain-service)
    - [9.1.2. Basic Harvest Service](Access-Services.md#basic-harvest-service)
    - [9.1.3. OAI-PMH Harvest Service](Access-Services.md#oai-pmh-harvest-service)
- [10. Broker Services: Learning Registry Technical Specification V BS:0.50.1](Broker-Services.md)
  - [10.1. Broker Services](Broker-Services.md#broker-services)
  - [10.2. Change Log](Broker-Services.md#change-log)
  - [10.3. Working Notes and Placeholder Text](Broker-Services.md#working-notes-and-placeholder-text)
- [11. Management, Administrative and Discovery Services: Learning Registry Technical Specification V MS:0.50.1](Mgmt-Admin-and-Discovery-Services.md)
  - [11.1. Administrative Services](Mgmt-Admin-and-Discovery-Services.md#administrative-services)
    - [11.1.1. Network Node Status Service](Mgmt-Admin-and-Discovery-Services.md#network-node-status-service)
    - [11.1.2. Network Node Description Service](Mgmt-Admin-and-Discovery-Services.md#network-node-description-service)
    - [11.1.3. Network Node Services Service](Mgmt-Admin-and-Discovery-Services.md#network-node-services-service)
    - [11.1.4. Resource Distribution Network Policy Service](Mgmt-Admin-and-Discovery-Services.md#resource-distribution-network-policy-service)
    - [11.1.5. Change Log](Mgmt-Admin-and-Discovery-Services.md#change-log)
    - [11.1.6. Working Notes and Placeholder Text](Mgmt-Admin-and-Discovery-Services.md#working-notes-and-placeholder-text)
- [12. Learning Registry Operations: Learning Registry Technical Specification V OP:0.50.1](Operations.md)
  - [12.1. Operations](Operations.md#operations)
  - [12.2. Networks and Communities](Operations.md#networks-and-communities)
  - [12.3. Building the Network Description](Operations.md#building-the-network-description)
    - [12.3.1. Establish a Network Node](Operations.md#establish-a-network-node)
    - [12.3.2. Establish a Resource Distribution Network](Operations.md#establish-a-resource-distribution-network)
    - [12.3.3. Establish a Network Community](Operations.md#establish-a-network-community)
    - [12.3.4. Add a Network Node to a Resource Distribution Network](Operations.md#add-a-network-node-to-a-resource-distribution-network)
    - [12.3.5. Adding Connections within a Resource Distribution Network](Operations.md#adding-connections-within-a-resource-distribution-network)
    - [12.3.6. Connect Networks within a Community](Operations.md#connect-networks-within-a-community)
    - [12.3.7. Connect Communities](Operations.md#connect-communities)
  - [12.4. Maintaining Networks and Communities](Operations.md#maintaining-networks-and-communities)
    - [12.4.1. Change Network Node Description](Operations.md#change-network-node-description)
    - [12.4.2. Delete a Network Node](Operations.md#delete-a-network-node)
    - [12.4.3. Change Node Service Description](Operations.md#change-node-service-description)
    - [12.4.4. Add Node Service](Operations.md#add-node-service)
    - [12.4.5. Delete Node Service](Operations.md#delete-node-service)
    - [12.4.6. Change Node Network Connectivity](Operations.md#change-node-network-connectivity)
    - [12.4.7. Delete Node Network Connectivity](Operations.md#delete-node-network-connectivity)
    - [12.4.8. Change Node Filters](Operations.md#change-node-filters)
    - [12.4.9. Delete Node Filters](Operations.md#delete-node-filters)
    - [12.4.10. Change Resource Distribution Network Description](Operations.md#change-resource-distribution-network-description)
    - [12.4.11. Delete Resource Distribution Network Description](Operations.md#delete-resource-distribution-network-description)
    - [12.4.12. Change Resource Distribution Network Policy](Operations.md#change-resource-distribution-network-policy)
    - [12.4.13. Delete Resource Distribution Network Policy](Operations.md#delete-resource-distribution-network-policy)
    - [12.4.14. Change Network Community Description](Operations.md#change-network-community-description)
    - [12.4.15. Delete Network Community Description](Operations.md#delete-network-community-description)
    - [12.4.16. Network Discovery](Operations.md#network-discovery)
  - [12.5. Network Design](Operations.md#network-design)
  - [12.6. Resource Data Publication, Distribution and Access](Operations.md#resource-data-publication-distribution-and-access)
    - [12.6.1. Resource Data Persistence](Operations.md#resource-data-persistence)
  - [12.7. Network Administration](Operations.md#network-administration)
  - [12.8. Change Log](Operations.md#change-log)
  - [12.9. Working Notes and Placeholder Text](Operations.md#working-notes-and-placeholder-text)

#### Change Log

*NB*: The change log only lists major updates to the specification.

*NB*: Updates and edits may not results in a version update.

*NB*: See the individual partsg of the Technical Specification for specific changes to that part.

| **Version** | **Date** | **Author** | **Change** |
|:-----------:|:--------:|:----------:|:----------:|
| 0.10.0 | 20110117 | DR | Initial public release (lacks resource data model). [Archived copy (V 0.10.0)](https://docs.google.com/document/d/1mJhXzZTwF7S8lfuV0j0axJJCahLDtGCZtCaeeB81x7Q/edit?hl=en)
| 0.15.0 | 20110222 | DR | Added filtering. Added basic harvest. Added resource data model. Added basic delete. [Archived copy (V 0.15.0)](https://docs.google.com/document/d/1LGwYxEqSRe4tdV4at6x8WWXI7nfXMGoY4x3kO5UqIgY/edit?hl=en)
| 0.16.0 | 20110310 | DR | Added OAI-PMH harvest. Obtain extended to support by doc\_ID or by resource\_ID/locator access. Documented Obtain. Basic Harvest extended to support doc\_ID or by resource\_ID/locator access for GetRecord. [Archived copy (V 0.16.0)](https://docs.google.com/document/d/1em8LdbX9tkvB66yqoe96MNKdAWTyt_lMSQjyzAREYWg/edit?hl=en)
| 0.17.0 | 20110415 | DR | Clarified that services are optional, described operational requirements to provision services. Revised XSD to support OAI-PMH harvest by resouce\_ID. Clarified times are UTC 0. Clarified distributeAPI to uncouple it from other APIs. Add ToS checks to distribute and publish. Update reource doc to include ToS attribution. Added SWORD API. [Archived copy (V 0.17.0)](https://docs.google.com/document/d/1UyN_cacpCz4Xj8G4XEGcnzAC57hS3UZyng6aJGtvXdM/edit?hl=en)
| 0.20.0 | 20110422 | DR | Added digital signature k-v pairs to resource documents. Added public key k-v pairs to all description documents. Updated network and node policy descripitons. Added signature, trust, \... verification to publish. Added identity section. Defined ALL behavior for obtain for size limited. Defined returning spec JSON vs. stored JSON for obtain and harvest. Authn (none, basic, SSH, Oauth, \...). Authz (access keys). [Archived copy (V 0.20.0)](https://docs.google.com/document/d/1wd_mwuFubtZsUS6p9_nyAgabzldf1bfhITN3sRlw7sc/edit?hl=en)
| 0.21.0 | 20110706 | DR | Updated how to sign documents. Modified resource document description to restructure identity. Added JSONP to APIs. Obtain flow control (to be moved to a common location to add to other APIs). [Archived copy (V 0.21.0)](https://docs.google.com/document/d/1jREjZ9N9Bzifn_kWy2rmGNe6E1nx3B7vmG6k_Cjg6n8/edit?hl=en_US)
| 0.22.0 | 20110708 | DR | Made resource doc type an open vocabulary. Added trust weight. Added requirement that a service document exist for a service. [Archived copy (V 0.22.0)](https://docs.google.com/document/d/1SW3ILArsGOOp1MmMzUnRuHw8R-JZfj7j79-w5sHDzT0/edit?hl=en_US)
| 0.23.0 | 20110921 | DR | Added k-v pair to mark documents as non distributable and process to block publication and distribution (take down process is policy, not part of the specification. Added checks on max doc size. Indicated that node time stamp is to be depricated. Indicated services to be deprecated. Documented obtain get interface. [Archived copy (V 0.23.0)](https://docs.google.com/document/d/1fRbDpM0BKvNc4WzDzX0pNUpfPtFAsKpKGnOyRhRok-8/edit?hl=en_US)
| 0.24.0 | 20110921 | DR | Remove deprecated servcies (query, SRW, Sitemap). [Archived copy (V 0.24.0)](https://docs.google.com/document/d/1Yi9QEBztGRzLrFNmFiphfIa5EF9pbV5B6i9Tk4XQEXs/edit?hl=en_US)
| NA     | 20110921 | DR | This document extracted from the monolithic V 0.24.0 document.Archived copy NA
| 0.49.0 | 20110927 | DR | Changed license from OWA CLA 0.9 to OWA CLA 1.0. Added GM section on versioning.Archived copy location TBD (V 0.49.0)
| Future | TBD      |    | Add service code version to service documents (extracted from code on install). Renumber all documentmodels and service documents. Added node policy to control storage of attachments (default is stored). Add page size as service doc setting with flow control.Archived copy location TBD (V x.xx.x)
| Future | TBD      |    | ToS attribution output to OAI. Harvest flow control. Flow control to OAI. Logging/tracking emit as paradata to services. Assertion (relation/sameas) and trust documents. Deduplication service. RESTful APIs. Details of attachments on publish, obtain, harvest. Depricate node\_timestampArchived copy location TBD (V x.xx.x)
| Future | TBD      |    | XXXArchived copy location TBD (V x.xx.x)
| 0.50.1 | 20130312 | JK | Converted spec source format to RestructuredText. node\_timestamp removed from deprecation. [Archive copy (V 0.5x.x)](https://docs.google.com/document/d/191BTary350To_4JokBUFZLFRMOEfGYrl_EHE6QZxUr8/edit)
| 0.51.0 | 20140219 | jH | Updated version number and shading of changes only. Updates to the spec are in the [Resource Data Data Model](Resource-Data-Data-Model.md)

## Working Notes and Placeholder Text
