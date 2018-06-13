1. Create s3 blob for storing the content which gets distributed by CDN.
- Create CORS for storage account
  - Click on the CORS option in left hand side

  - Create a CORS Rule

      * Allowed origins: *

      * Allowed Verbs: GET, OPTIONS

      * Allowed Headers: Access-Control-Allow-Method,Origin

      * Exposed Headers: Access-Control-Allow-Origin,Access-Control-Allow-Methods

      * Maximum Age: 200

2. Create a CDN in Azure 

- Create Edge point
  - Point Edge location origin as an azure blob
