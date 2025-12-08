### Requirements
* WCO UID (Current and Future)
* WCO Email (Current and Future)
* Member UID and Email
* Website Alias
* WCO referral link
* Inform SA that the account has subscription/checkout session. Afterhand, the SA must know if the subscription fee is available for refund. They must communicated this to Ms. Ann.
* Firebase Backup Database

## Cancel subscription and removing member details
### Without subscription or published site
* Step 1: Remove site permission and remove member node in the console from member and WCO
* Step 2: Remove member UID node in the user reference in Firebase
* Step 3: Delete member email in Authentication
* Step 4: Delete member email in Stripe customer
* Step 5: Delete member email in DUDA

<br></br>

### With subscription or published site
* Step 1: Cancel Subscription on Stripe to unpublished the site and  remove the subscription to the current owner
  * In Firebase, get the subscription ID of member site owner
  * In Stripe, search for the subscription ID, select the Subscription result, add metadata on the active subscription [cancelled_by : "EDITOR"] and go to Actions > Cancel subscription
  * Unpublish via Duda API and then double check the website status
* Step 2: Remove site permission and remove member node in the console from member and WCO
* Step 3: Delete member UID in userReference
* Step 3: Delete member email in Authentication
* Step 4: Delete member email in Stripe customer
* Step 5: Delete member email in DUDA

<br></br>

## Member Signup and Site Transfer
* Step 1: Set initial password. Save the email and password and provide to the SA
* Step 2: Site Migration (If there's any)

