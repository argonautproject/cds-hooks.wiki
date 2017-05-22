# Overview

The objective of phase 1 is to solicit implementer feedback around the use case of a clinician receiving clinical decision support through the `patient-view` hook and launching a SMART app link from the CDS card.

This phase builds upon past Argonaut work and introduces participants to CDS Hooks through an initial, narrowly defined use case.

# Schedule

Phase 1 kicks off in late April and runs through June.

Meetings (all times America/Chicago):
* 4/26: 2-3 PM - Kick off
* 5/18: 2-3 PM CDT 
  * Madrid Connectathon recap, 
  * Discuss implementation guide and Security and Authorization
* 6/1: 3 - 4 PM CDT
* 6/15: 3 - 4 PM CDT
* 6/29: 3 - 4 PM CDT

# Acceptance Criteria

## CDS Hooks API & Documentation 
<!-- [CDS Hooks API & Documentation](https://github.com/argonautproject/cds-hooks/wiki/Introduction-to-CDS-Hooks-and-the-patient-view-hook) -->
* `patient-view` hook is fully documented
* SMART app links in a CDS card are fully documented
* All other supporting documentation around this use case

## CDS Hooks Tooling
* Testing harness to verify CDS Service adheres to API & phase 1 acceptance criteria
* TODO: Ideas on how we can do this for EHRs?
* Documentation showing progress for all participants

## EHRs
* Capable of integrating a CDS service via its base URL
* Capable of invoking all CDS services with the `patient-view` hook when the patient's chart is opened
* Capable of rendering the CDS cards
  * summary and description
  * source
  * links
* Capable of allowing a user to launch a SMART app from a CDS card link using the complete SMART app authorization workflow

## CDS Services
* Exposes a discovery endpoint
* Exposes at least one `patient-view` CDS service
* CDS service returns a card with:
  * summary and description
  * source
  * at least one SMART app link
