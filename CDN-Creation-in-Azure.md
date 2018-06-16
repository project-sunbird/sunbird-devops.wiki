> CDN and Azure Blob must be in same resource group
1. Create a resource group for CDN AND BLOB

2. Create Azure blob for storing the content which gets distributed by CDN. 

  * To create CORS rule, Click on the CORS option in left hand side

    * Allowed origins: *

    * Allowed Verbs: GET, OPTIONS

    * Allowed Headers: Access-Control-Allow-Method,Origin

    * Exposed Headers: Access-Control-Allow-Origin,Access-Control-Allow-Methods

    * Maximum Age: 200

3. Create a CDN in Azure 

  * Create Edge point

  * Point Edge location origin as an azure blob

  * In caching rules, enable caching for unique strings
