### Requirements
* WCO UID
* Member UID
* Site name

### Without published site
* If the member doesn't have a site, proceed with the Step 2
* Step 1: Remove site permission for member(and WCO if necessary) using UUID via Duda API
* Step 2: Removing member in Firebase
   * Create backup and remove member node in RDB
   * Delete member UUID in the user reference
   * Delete member email in 'Authentication'
* Step 3: Delete customer in Stripe
* Step 4: Delete client using the UUID in Maweb Duda dashboard https://prnt.sc/qX1_Y9Q0zC0u

### With published site
* Step 1: Cancel Subscription on Stripe to unpublished the site and remove the subscription to the current owner
  * In Firebase, get the subscription ID of member site owner
  * In Stripe, search for the subscription ID, select the Subscription result, add metadata on the active subscription [cancelled_by : "EDITOR"] and go to Actions > Cancel subscription
  * Unpublish via Duda API and then double check the website status
* Step 2: Follow steps from 'Without published site' section above



