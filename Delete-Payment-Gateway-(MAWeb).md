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
  * Create New Access Token - https://api.duda.co/api/integrationhub/application/{app-store-token}/token/refresh (use it when Expired)


**For Create New Access Token**
- Change Body use the refresh_token on the (App - Accounts Airtable) 

**For List Payment Gateways **
- Change Allias and  x-duda dudatoken use authorization_code on the (App - Accounts Airtable) 


**Delete Payment Gateway**
- Change Allias and  x-duda dudatoken use authorization_code on the (App - Accounts Airtable)

**List Payment Gateway**

`curl --location 'https://api.duda.co/api/integrationhub/application/site/d2014faf/ecommerce/payment-gateways?offset=0&limit=50' \
--header 'accept: application/json' \
--header 'authorization: Basic NzNlNGJkMTM6S1NtZWhW' \
--header 'x-duda-access-token: Bearer z22MEsRXXXCEhZ4kkc4J43Owf_M'`

**Create New Access Access token**

`curl --location 'https://api.duda.co/api/integrationhub/application/da6ce336-73aa-4ee5-93df-39c40102166a/token/refresh' \
--header 'accept: application/json' \
--header 'authorization: Basic NzNlNGJkMTM6S1NtZWhW' \
--header 'content-type: application/json' \
--header 'Cookie: AWSALB=5W0FdKiGFcR/QerXvxnIqPAl4TL7fvdFeTQEFxNFSbs+6nyUb49DFkisSvlZz+Fp1AmxiqnCaGwsdJQoae3Wt8ICac55szP8aFOOj//+q/wp/+gnyOOJOPQqbjf1; AWSALBCORS=5W0FdKiGFcR/QerXvxnIqPAl4TL7fvdFeTQEFxNFSbs+6nyUb49DFkisSvlZz+Fp1AmxiqnCaGwsdJQoae3Wt8ICac55szP8aFOOj//+q/wp/+gnyOOJOPQqbjf1; AWSALBTG=sGFPpS4jXpkPNeKKvJtKGUSfXeNKXN2/idxINEAHRU0f0YzCF2MnIzEqXGSY/SNjtFBrbow1iTPIOF0jfh7OMV5CA3mzZ6OSUwfGA+OhZbElKJsrej4wM/tyTwPKpLHWX++pC+mlKP/AV2JLXX4J8se704Ra/LdVaYjxpDYVD1AAcYIqX5I=; AWSALBTGCORS=sGFPpS4jXpkPNeKKvJtKGUSfXeNKXN2/idxINEAHRU0f0YzCF2MnIzEqXGSY/SNjtFBrbow1iTPIOF0jfh7OMV5CA3mzZ6OSUwfGA+OhZbElKJsrej4wM/tyTwPKpLHWX++pC+mlKP/AV2JLXX4J8se704Ra/LdVaYjxpDYVD1AAcYIqX5I=' \
--data '{
  "refreshToken": "xDcnwSxgQfsJEPfJMbaUKX4d0Oc"
}'`

**Delete Payment Gateway**

`curl --location --request DELETE 'https://api.duda.co/api/integrationhub/application/site/d2014faf/ecommerce/payment-gateways/cpg_68926d8ff128458c9b9d526290459638' \
--header 'accept: application/json' \
--header 'authorization: Basic NzNlNGJkMTM6S1NtZWhW' \
--header 'content-type: application/json' \
--header 'x-duda-access-token: Bearer z22MEsRXXXCEhZ4kkc4J43Owf_M' \
--header 'Cookie: AWSALB=5W0FdKiGFcR/QerXvxnIqPAl4TL7fvdFeTQEFxNFSbs+6nyUb49DFkisSvlZz+Fp1AmxiqnCaGwsdJQoae3Wt8ICac55szP8aFOOj//+q/wp/+gnyOOJOPQqbjf1; AWSALBCORS=5W0FdKiGFcR/QerXvxnIqPAl4TL7fvdFeTQEFxNFSbs+6nyUb49DFkisSvlZz+Fp1AmxiqnCaGwsdJQoae3Wt8ICac55szP8aFOOj//+q/wp/+gnyOOJOPQqbjf1; AWSALBTG=sGFPpS4jXpkPNeKKvJtKGUSfXeNKXN2/idxINEAHRU0f0YzCF2MnIzEqXGSY/SNjtFBrbow1iTPIOF0jfh7OMV5CA3mzZ6OSUwfGA+OhZbElKJsrej4wM/tyTwPKpLHWX++pC+mlKP/AV2JLXX4J8se704Ra/LdVaYjxpDYVD1AAcYIqX5I=; AWSALBTGCORS=sGFPpS4jXpkPNeKKvJtKGUSfXeNKXN2/idxINEAHRU0f0YzCF2MnIzEqXGSY/SNjtFBrbow1iTPIOF0jfh7OMV5CA3mzZ6OSUwfGA+OhZbElKJsrej4wM/tyTwPKpLHWX++pC+mlKP/AV2JLXX4J8se704Ra/LdVaYjxpDYVD1AAcYIqX5I='`


