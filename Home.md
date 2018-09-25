Welcome to the Learning Registry wiki! Here you can find links to documentation intended to help developers working with the Learning Registry.

## Project Status

The US Department of Education ended support for the Learning Registry project on **September 24, 2018**, and made the project’s code base, documentation and archived metadata available to the public via GitHub and the Internet Archive. All relevant Learning Registry documentation has been consolidated to this GitHub wiki. Before decommissioning the public nodes, the resource metadata from each was published to Archive.org :

 * [LR Node 01](https://archive.org/details/LearningRegistry.Node01)
 * [LR Node 02](https://archive.org/details/LearningRegistry.Node02)
 * [GoOpen Node](https://archive.org/details/LearningRegistry.GoOpenNode)

Developers and interested collaborators can connect on the [LR Google Group](https://groups.google.com/forum/#!forum/learningregistry) and [LR Developers Google Group](https://groups.google.com/forum/#!forum/learningreg-dev).

Read more about this announcement on the [OET blog post](https://medium.com/@OfficeofEdTech/department-makes-learning-registry-code-base-available-and-invites-public-to-innovate-federal-5e3555b2e98f)

## Developer Resources

* [Glossary](Glossary)

* [Common Data Schema Formats in Learning Registry](Common-Data-Schema-Formats-in-Learning-Registry) - Examples of common data schema formats used in Learning Registry. Note: LR is data schema agnostic.

* [Guide for Consuming Learning Registry Records](Consuming-Learning-Registry-Records) - How to harvest and parse Learning Registry records with code examples.

* [Slice API](Slicing#api) - The Slice API enables users to retrieve a subset of records.

* [API Examples](Examples-API) - A page for sharing examples of using the LR APIs.

* [Data Examples](Examples-Data) - A page for sharing examples of various data formats found within the LR

* [Learning Registry in 20 Minutes or Less](20-Minute-Guide) - A full walk through of creating, uploading, downloading, verifying, updating, and replacing envelopes.

* [Known Public Keys](Known-Public-Keys) - A list of known Public Keys of publishers in the LR.

## Publishing Resources

* **Publishing using OAuth and Node Signing** - Code samples showing how to publish to a node with Node Signing capabilities enabled.
  * [in Python](https://gist.github.com/3874176)
  * [in PHP](https://github.com/navnorth/LRphpLib/blob/master/examples/example_publish_basic.php)
  * [in Java](https://github.com/navnorth/LRJavaLib/blob/master/examples/publish.jsp)

* [Publishing guidance using OAI-PMH](http://goo.gl/yOihy) - A short Google Doc with code examples and links to working code projects to pull data from OAI-PMH repositories and push the data into the Learning Registry.

> If you are publishing data, we recommend publishing documents in batches of 100 documents in each publish post.  Each batch of 100 documents should take less than 10 seconds to publish.

## Installing and Setting Up an LR Node

The code hosted here on GitHub is used to run a Learning Registry node implementing the [Learning Registry Technical Specification v0.51.0](Technical-Spec).  Listed below are resources to help install and setup a Learning Registry node on different operating systems.

* [Linux Installation](install/Linux-Installation-Guide) - Instructions for setting up a node on Ubuntu 12.04 LTS.

* [AMI Installation](https://docs.google.com/a/adlnet.gov/document/d/1XxEyv1y6Nv2ELTPAoS7l3UHwjuwg7Q981xGbQ-5v6yQ/edit?hl=en_US) - Instructions for setting up a node using an existing Amazon Machine Instance.

* [Windows Installation](install/Windows-Installation-Guide) - Instructions for setting up a node on a Windows 7 64-bit environment.

* [OS X Installation](install/Proposed-OS-X-Installation-Instructions) - Instructions for setting up a node on Mac OS X.

* [PlugFest2 Virtual Machine](install/PlugFest2-virtual-machine) - Jim distributed LR Virtual Machines at the PlugFest2 event loaded with an LR node instance and various tools.

* [Node Setup FAQ](install/Node-Setup-FAQ) - Frequently Asked Questions when setting up or running a node.

## Node Customization and Maintenance

* [Data Services](http://learningregistry.github.com/LearningRegistry/data-services/) - A design pattern to help you quickly develop a solution to extract relevant data from your Learning Registry Node.

* [Upgrading a Node](install/Upgrading-a-Node) - Instructions for upgrading a node to the latest release.

## Get Involved

Are you interested in making the Learning Registry a faster, better platform?

* [Community Projects](Community-Projects) - Please share here any utilities, demonstrations, or extensions to the core code.

* [Contributing](Contributing-to-the-Learning-Registry) - Information about the easiest way to collaborate with the core development team.

* [Releases](Release-Notes/Releases) - Information on software releases.

* [Release procedure](Release-Notes/Release-procedure) - Describes general procedure for a new release.

## Getting Help

* Report a bug: https://github.com/LearningRegistry/LearningRegistry/issues

* Learning Registry Developers List: http://groups.google.com/group/learningreg-dev

* [Troubleshooting](Troubleshooting) guidance
