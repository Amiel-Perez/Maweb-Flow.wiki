## Requirements
* WCO UID
* Member UID: where the site is to be transfer
* Member UID: of the owner of the site
* SiteID

* Steps
* Remind PM to down the site before proceed
* Firebase: get subscription ID of member site owner: https://prnt.sc/Q8v5F5m4-Ybo
* Stripe: search subscription ID on stripe https://prnt.sc/KBqkumUE5p6G
* Unpublished the site and check site details through postman
* Stripe: go to stripe and find the coupon used then add metadata on the active subscription [cancelled_by : "EDITOR"]
   * go to stripe and edit metadata: https://prnt.sc/LqvdOGseL6-0
* Cancel the subscription
   * Stripe: cancel subscription https://prnt.sc/8OP9jumVGMCq
* Migrate the site to the member account
* Remove permission to the member placeholder
   * Postman:
* Remove the site data node on firebase from the member placeholder of the site
* Double check the site data on the member's account if complete


