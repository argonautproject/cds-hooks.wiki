# Overview 

[CDS hooks](http://cds-hooks.org/#overview) is a vendor agnostic remote decision support specification. The specification defines a series of 'hooks' which provide information, or access to a SMART application, within a user's standard workflow.

A CDS hooks scenario typically includes two main actors: EHR FHIR Server, and a CDS Service. Below is an example interaction for the `patient-view` hook.

![patient-view hook launch sequence](https://github.com/argonautproject/cds-hooks/blob/master/meeting-notes/patient-view-hook-launch.png)

From the returned **CDS card** the EHR may launch the SMART app following the guidance (**What is best link?**) ([1](http://docs.smarthealthit.org/tutorials/)), ([2](http://docs.smarthealthit.org/))

This tutorial will define each of the actors and provide details for implementing the `patient-view` hook.


<!-- CDS hooks is an open source (Apache) initiative launched by the [SMART](https://smarthealthit.org/) team.

The [Argonaut Project](http://argonautwiki.hl7.org/index.php?title=Main_Page) is accelerating the adoption of open interoperability standards and selected CDS Hooks. The Argonauts will develop a detailed -->

## Building a CDS Service
 A CDS service is an external service that responds to EHR requests through cards. There are several steps to setting of A CDS service including: Endpoint for discovery, Acquiring additional data, CDS Service Response,...detail list of CDS Service functions

 ### Endpoint for discovery
   The CDS service must provide stable endpoint for the EHR to discover the available services. A service endoint that supports the `patient-view` hook may return:

    {
      "services": [
        {
          "hook": "patient-view",
          "name": "Static CDS Service Example",
          "description": "An example of a CDS service that returns a card with SMART app recommendations.",
          "id": "static-patient-view",
          "prefetch": {
            "patientToGreet": "Patient/{{Patient.id}}"
          }
        }
      ]
    }
 
 
 ### Returns Cards
 * supports service response
 * provides cards
 * Examples
 * 

## Building an EHR Service

Calling discovery endpoint - call infrequently and cache results.

...will be a lot more work here on security. 


[review cds-hooks](http://cds-hooks.org/#calling-a-cds-service)

## patient-view hook
