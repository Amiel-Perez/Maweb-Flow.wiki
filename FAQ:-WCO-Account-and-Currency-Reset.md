## Requirements
* WCO UID

# Without Subscriptions or checkout session

## Steps
* Inform SA that the account will be temporarily disabled until products are removed
* Backup Database - Firebase

   ![image](https://irt-cdn.multiscreensite.com/5262533d8aca4c75a073f9131045178a/dms3rep/multi/currency-reset6.JPG)

* Disable WCO Account, set accountStatus to "0"

   ![image](https://irt-cdn.multiscreensite.com/5262533d8aca4c75a073f9131045178a/dms3rep/multi/currency-reset7.JPG)

* Remove default currency

   ![image](https://irt-cdn.multiscreensite.com/5262533d8aca4c75a073f9131045178a/dms3rep/multi/currency-reset2.JPG)

* Remove products (Stripe/Firebase Node)
   * Delete product node
   * Get client distributor ID on console and Search on stripe then delete all the products

      ![image](https://irt-cdn.multiscreensite.com/5262533d8aca4c75a073f9131045178a/dms3rep/multi/currency-reset3.JPG)
      ![image](https://irt-cdn.multiscreensite.com/5262533d8aca4c75a073f9131045178a/dms3rep/multi/currency-reset4.JPG)
      ![image](https://irt-cdn.multiscreensite.com/5262533d8aca4c75a073f9131045178a/dms3rep/multi/currency-reset5.JPG)

* Enable WCO Account, set accountStatus to "1"
* Inform the SA that the client should relogin their account

# With Subscriptions or checkout session

## Steps
* Inform SA that the account has subscription/checkout session. Afterhand, the SA must know if the subscription fee is available for refund. They must communicated this to Ms. Ann.
* Backup Database - Firebase

   ![image](https://irt-cdn.multiscreensite.com/5262533d8aca4c75a073f9131045178a/dms3rep/multi/currency-reset6.JPG)

* Add this data to the subs metadata (cancelled_by : "EDITOR")
* Cancel Active Subscription - Stripe
* Remove all activated products – Stripe & Firebase
   * If products can't be deleted, select Archive products

      ![image](https://irt-cdn.multiscreensite.com/5262533d8aca4c75a073f9131045178a/dms3rep/multi/currency-reset11.JPG)
      ![image](https://irt-cdn.multiscreensite.com/5262533d8aca4c75a073f9131045178a/dms3rep/multi/currency-reset12.JPG)

* Delete WCO Stripe Account

   ![image](https://irt-cdn.multiscreensite.com/5262533d8aca4c75a073f9131045178a/dms3rep/multi/currency-reset13.JPG)


* Remove all accounts/clients associated with WCO – Firebase, Stripe and in Duda
   * Delete Authentication to avoid login, get email on firebase client nodes and search on Firebase Auth then remove the account

      ![image](https://irt-cdn.multiscreensite.com/5262533d8aca4c75a073f9131045178a/dms3rep/multi/currency-reset9.JPG)
      ![image](https://irt-cdn.multiscreensite.com/5262533d8aca4c75a073f9131045178a/dms3rep/multi/currency-reset8.JPG)

   * Delete WCO account node on Firebase

      ![image](https://irt-cdn.multiscreensite.com/5262533d8aca4c75a073f9131045178a/dms3rep/multi/currency-reset10.JPG)

* Re-create WCO – Postman
   * Reference: https://github.com/darrielmeralles/Maweb-Flow/wiki/Partner-Creation
* Wait for the referral code from the client after activating their products
* Add Members Account through WCO referral link – All Access Site
   * Set initial password. Save the email and password and provide to the SA
   * Site Migration (If there are sites)
   * Backup and replace WCO data in WCO Airtable (WCO Accounts Table)
   * Retain the creation date of WCO






