# Without Subscriptions or checkout session

## Steps
* Backup Database
* Disable WCO Account
* Remove default currency
* Remove products (Stripe/Firebase Node)
* Enable WCO Account
* Relogin WCO Account
* Reload Site

# With Subscriptions or checkout session

## Steps
* Backup Database
* Disable WCO Account
* Delete all accounts associated with WCO
* Refund subscription fee (if qualified)
* Re-create WCO and Members Account
  * Get members email
* Site Turn Over (If there are sites)
* Backup and Delete WCO data in WCO Airtable (WCO Accounts Table)
  * Retain the creation date

