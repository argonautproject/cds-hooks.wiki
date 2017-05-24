# Overview 

[CDS hooks](http://cds-hooks.org/#overview) is a vendor agnostic remote decision support specification. The specification defines a series of 'hooks' which provide information, or access to a SMART application, within a user's standard workflow.

A CDS hooks scenario typically includes two main actors: EHR FHIR Server, and a CDS Service.

![patient-view hook launch sequence](https://github.com/argonautproject/cds-hooks/blob/master/meeting-notes/patient-view-hook-launch.png)

From the returned **CDS card** the EHR may launch the SMART app following the guidance (**What is best link?**) ([1](http://docs.smarthealthit.org/tutorials/)), ([2](http://docs.smarthealthit.org/))

This tutorial will define each of the actors and provide details for implementing the `patient-view` hook.


<!-- CDS hooks is an open source (Apache) initiative launched by the [SMART](https://smarthealthit.org/) team.

The [Argonaut Project](http://argonautwiki.hl7.org/index.php?title=Main_Page) is accelerating the adoption of open interoperability standards and selected CDS Hooks. The Argonauts will develop a detailed -->

## Building a CDS Service

 endpoint for discovery
 supports service response
 provides cards

## Building an EHR Service

## patient-view hook
