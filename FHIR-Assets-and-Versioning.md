* FHIR profiles and value sets are stored in src/assets/<VERSION>
* Handling multiple FHIR versions is required in both the server and client
    * *src/app/services/fhir.service.ts*: The client creates a Fhir class (from FHIR.js) and loads it with the appropriate resources for the selected FHIR version
    * *fhirHelper.js*: The server also creates a Fhir class in the same way, depending on which server is specified in the headers of each request. **Improvements are needed here for caching instances of Fhir so that it does not need to be re-created for each request**
* A different screen may be loaded depending on the FHIR server by creating a wrapper component. Example of this is in src/app/capability-statement-wrapper
    * The capability-statement-wrapper contains two sub-components (one for DSTU3 and one for R4)

## Updating models for FHIR

* Update .json models in /src/assets/<VERSION>
  * Run tools/removeResourceExtras.js on the updated assets to reduce their size