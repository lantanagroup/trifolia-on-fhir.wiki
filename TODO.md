* Allow the user to specify the templates to use for their FHIR IG Publisher build package, instead of what is provided by default.
* Recent Items
    * When loading a screen that uses recent items, if the resource no longer exists, the recent item should be removed from the list so that it doesn't show up in the menu in the future
* Implementation Guide (edit)
    * When creating a page, a Binary resource is created to represent the page. Delete the Binary resource if the ImplementationGuide is not saved when the user leaves the screen.
    * Consider, instead, creating a contained resource for the Binary page.
* tools/publish.ps1 and tools/installPackages.ps1
    * The script should copy the client.zip file to the root directory of the server, so that we don't assume the wwwroot folder already exists
* Export
    * Allow downloading latest IG publisher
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