## Requirements
* WCO UID

# Without Subscriptions or checkout session

## Steps
* Backup Database
* Disable WCO Account: https://prnt.sc/ED3w039_1Yv_
* Remove default currency: https://prnt.sc/wV7WvhcWHkRR
* Remove products (Stripe/Firebase Node)
   * Search client name: https://prnt.sc/bXV0ALFBFv7U on stripe  https://prnt.sc/S9gkks4sb1qU and delete all the products https://prnt.sc/R8UiPWon2SHh
   * If products can't be deleted https://prnt.sc/fAyAhL26NCzm
     * Archive products https://prnt.sc/WgTC-lilPnuQ
* Enable WCO Account
* Relogin WCO Account
* Reload Site

# With Subscriptions or checkout session

## Steps
* Backup Database - Firebase
   * https://prnt.sc/q0CktLKE4PaN
* Disable WCO Account - Firebase
   * https://prnt.sc/UpM-VbIiLnJE
* Cancel Active Subscription - Stripe
* Make sure to add this data to the subs metadata (cancelled_by : "EDITOR")
* Refund subscription fee (if qualified)
* Remove all accounts associated with WCO – Firebase
   * Delete Authentication to avoid login https://prnt.sc/09BGoOeoJInN,  https://prnt.sc/GYDxGt4CK3hG
   * Delete WCO account nodes on firebase https://prnt.sc/38AzUutO3RwO
* Remove all activated products – Stripe & Firebase
* Delete Stripe Account - https://prnt.sc/N6pFLkp1xnu3
* Re-create WCO – Postman
* Wait for the referral code from the client after activating their products
* Add Members Account through WCO referral link – All Access Site
   * Set initial password
   * Site Migration (If there are sites)
   * Backup and Delete WCO data in WCO Airtable (WCO Accounts Table)
   * Retain the creation date





