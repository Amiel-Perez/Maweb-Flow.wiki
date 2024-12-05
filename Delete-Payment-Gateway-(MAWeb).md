**Requirements:**
* Site Alias ID
* Authorization Code (x-duda-access-token) get from Airtable - App Accounts
* Refresh Token ("refreshToken") get from Airtable - App Accounts


**Steps:**
  * Step 1: Get the list of payment gateways via API
    * If the return is invalid token, create a new access token via API
  * Step 2: Get the id of the duplicate payment gateway
  * Step 3: Delete the payment gateways using id via API