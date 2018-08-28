* Allow the user to specify the templates to use for their FHIR IG Publisher build package, instead of what is provided by default.
* Implementation Guide (edit)
    * When creating a page, a Binary resource is created to represent the page. Delete the Binary resource if the ImplementationGuide is not saved when the user leaves the screen.
    * Consider, instead, creating a contained resource for the Binary page.
* tools/publish.ps1 and tools/installPackages.ps1
    * The script should copy the client.zip file to the root directory of the server, so that we don't assume the wwwroot folder already exists
* Capability Statements (search)
    * Searching
    * Paging
    * Deleting
* Value Sets (search)
    * Searching
    * Paging
    * Deleting
* Code Systems (search)
    * Searching
    * Paging
    * Deleting
* Operation Definitions (search)
    * Searching
    * Paging
    * Deleting