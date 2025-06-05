## Requirements
* Invoice Number
* Record ID

**Steps:**
* Identify Invoice Record
  * Get the record ID of the provided invoice number (https://prnt.sc/dOMocZPVhXea)
* Fetch Order Data from Airtable
  * Retrieve record from Orders table using the record ID (https://prnt.sc/psRXVAtMSSUo)
  * Copy the fields' object from the response of the retrieved record (https://prnt.sc/zV1ZE6_nhaZC)
* Send Order Fields to Get the Sales Object
  * Paste the fields' object inside the body request of the "Get Order Sales Object" action (https://prnt.sc/v-qhe6lxEuEb)
* Update the Website Subscription Using Sales Info
  * Copy the response from the "Get Order Sales Object" request (https://prnt.sc/kPn-fC9FNl_W)
  * Paste the response object to the body request of the Orders API (Update Website Subscription Under Webcenter Owner)
    * Change the proper value of "billCnty", "countryCode", "homeCountry"
    * Then click 'Send'
* Check the response
  * If the response says that it is already exist, change the number next to the dash in the invNumber key
    * Any error aside from this, please reach out to Sir Glenn.
  * If response is successful then, change the "status" in the Airtable to "Posted"
