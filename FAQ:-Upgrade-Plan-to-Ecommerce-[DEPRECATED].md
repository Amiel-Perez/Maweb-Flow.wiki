_Scenario: The client already avail a non-ecommerce plan then they want to upgrade with ecommerce_

## Requirements
* WCO UID
* Member UID
* SiteID

## Steps
* Check Member email using Member UID on Firebase Authentication

   ![image](https://irt-cdn.multiscreensite.com/5262533d8aca4c75a073f9131045178a/dms3rep/multi/maweb-18.JPG)

* Cancel the site
   * STRIPE:
      * Search for member email

         ![image](https://irt-cdn.multiscreensite.com/5262533d8aca4c75a073f9131045178a/dms3rep/multi/maweb-19.JPG)

      * Go to overview tab and select active subscription

         ![image](https://irt-cdn.multiscreensite.com/5262533d8aca4c75a073f9131045178a/dms3rep/multi/maweb-20.JPG)

      * Click Edit Meta Data and Add Another Item then add [cancelled_by : "EDITOR"]

         ![image](https://irt-cdn.multiscreensite.com/5262533d8aca4c75a073f9131045178a/dms3rep/multi/maweb-21.JPG)
         ![image](https://irt-cdn.multiscreensite.com/5262533d8aca4c75a073f9131045178a/dms3rep/multi/maweb-22.JPG)
         ![image](https://irt-cdn.multiscreensite.com/5262533d8aca4c75a073f9131045178a/dms3rep/multi/maweb-23.JPG)

      * Go to Actions and click Cancel Subscription

         ![image](https://irt-cdn.multiscreensite.com/5262533d8aca4c75a073f9131045178a/dms3rep/multi/maweb-24.JPG)

      * Find the subscription of the site then add metadata on the active subscription [cancelled_by : "EDITOR"]
   * POSTMAN:
      * Unpublished site using postman
   * FIREBASE:
      * Check the member info on firebase Realtime database
      * Search WCO account

         ![image](https://irt-cdn.multiscreensite.com/5262533d8aca4c75a073f9131045178a/dms3rep/multi/maweb-25.JPG)

      * Go to clients node and search for Member UID

         ![image](https://irt-cdn.multiscreensite.com/5262533d8aca4c75a073f9131045178a/dms3rep/multi/maweb-26.JPG)

      * Delete site before migrate to avoid overwrite

         ![image](https://irt-cdn.multiscreensite.com/5262533d8aca4c75a073f9131045178a/dms3rep/multi/maweb-27.JPG)

* Migrate the site
* Change site "hosting_status" to "prospect" (Firebase)
* Re-activate site
* Create coupon for specific product

