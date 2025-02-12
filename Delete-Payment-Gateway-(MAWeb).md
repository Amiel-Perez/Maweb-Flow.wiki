**Requirements:**
* Site Alias ID
* Authorization Code (x-duda-access-token) get from Airtable - App Accounts
* Refresh Token ("refreshToken") get from Airtable - App Accounts


**Steps:**
  * Step 1: Get the list of payment gateways via API
    * If the return is invalid token, create a new access token via API
  * Step 2: Find the ids of the payment gateway on the pg_settings table (on Airtable App - Site Widgets)
  * Step 3: Delete the payment gateway that doesn't exist in pg_settings using its id via API

**APIs**
  * List Payment Gateways - https://api.duda.co/api/integrationhub/application/site/{site-alias-is}/ecommerce/payment-gateways?offset=0&limit=50
  * Delete Payment Gateway - https://api.duda.co/api/integrationhub/application/site/site_name/ecommerce/payment-gateways/id
  * Create New Access Token - https://api.duda.co/api/integrationhub/application/{app-store-token}/token/refresh