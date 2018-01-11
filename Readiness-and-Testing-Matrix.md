This wiki page tracks the status of the Argonaut CDS hooks participants. Steps are listed for both [CDS service](https://github.com/argonautproject/cds-hooks/wiki/Readiness-and-Testing-Matrix#cds-service-readiness) providers and [EHR platforms](https://github.com/argonautproject/cds-hooks/wiki/Readiness-and-Testing-Matrix#ehr-service-readiness) to prepare their systems. Once a system is ready, they may test with a partner and update the [texting matrix](https://github.com/argonautproject/cds-hooks/wiki/Readiness-and-Testing-Matrix#testing-matrix). 

## CDS Service Readiness
This matrix tracks the steps a CDS Service must complete prior to testing with an EHR service provider:

| Steps/<br>CDS Service | Discovery created | Discovery published in wiki | Service created | Service tested with [sandbox](https://demo.cds-hooks.org/) | SMART app created <br> (or [borrowed](https://apps.smarthealthit.org/apps/pricing/open-source)) | Service + SMART app tested with an EHR | Can use access_token | Accepts JWT authentication |
| --- | ---- |  ---- |  ---- | ---- | ---- | ---- | ---- | ---- |
| Evinance | X | | | | | | |
| Lush Group  | X  | X  | X | X | X | X | X | X |
| Premier Inc | X | X | X | X | Created| X |X | X|
| HSPC | X | X | | | | | |
| Surescripts |X |X |X |X |X |X |X |
| Stanson Health |X |X |X |X |X | X | X | X |
| UpToDate WK | X | | X | X | X | X | X | X |

## EHR Service Readiness
This matrix tracks the steps an EHR platform must complete prior to testing with a CDS service provider:

| Steps/<br>EHR platform | Calls discovery endpoint | Invoke service on patient-view  | Support for FHIR resources on request | Exposed non-secured FHIR server | Render card | Launch SMART app | Tested with external CDS service | Sends access_token | Authenticates to CDS Service |
| --- | ---- |  ---- |  ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| Allscripts | X | | X | | X | X | | | |
| Athenahealth | X | X | X | X | | | | | |
| Cerner | X | X | X | X | X | X | X | X | X |
| Epic prototype | | X | X | X | X | X | X | X | |
| T-System Inc. | X | X | X | X | X | X | X | X | X [Public Key](https://gist.github.com/cfeltner/57bf55461ca1ab503e65ae8baf76da20)|
<!-- | Sequoia | | | | | | | | | -->

## Testing Matrix
This matrix tracks which systems have tested the `patient-view` hook together (Displays in EHR/SMART App Launch Success/Comments):

| CDS Service/<br>EHR | Evinance | Lush Group | Premier Inc | HSPC | Surescripts | Stanson Health | MedAppTech |UpToDate WK
| --- | ---- | ----- | ------ | ---- | ----- | ------ | ---- | ---- |
| [CDS Hooks sandbox](http://demo.cds-hooks.org/) | Y/N/Launch not working | Y/Y/ | Y/Y | X | | Y/Y | | Y/N |
| Allscripts | | | | | | | | |
| Athenahealth | | | | | | | | |
| Cerner | N/N | Y/N | Y/Y | Y/Y | Y/Y | Y/Y | Y/Y | Y/Y |
| Epic | N/N/No endpoint. | Y/N | Y/Y |Y/N | Y/Y | N/N/No endpoint. | Y/Y | Y/N/SMART app launch in progress, needs client id |
| T-System Inc. | | Y/N/Absolute link app launch | Y/Y | Y/Y | Y/N/App requires DSTU2 so it doesn't launch with our STU3 server. | | Y/N/SMART authorization issue | Y/N/For SMART app launch, auth server requires clientId. EHR Trust JWT validated. |
<!--| Sequoia | | | | | | | | |-->
