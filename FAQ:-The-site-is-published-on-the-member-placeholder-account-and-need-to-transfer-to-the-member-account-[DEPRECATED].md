### [DEPRECATED] Follow the instruction for Site Transfer of WCO Account Member to Member on this [link](https://github.com/darrielmeralles/Maweb-Flow/wiki/Site-Transfer-and-Migration)

## Requirements
* WCO UID
* Member UID: where the site is to be transfer
* Member UID: of the owner of the site
* SiteID

## * Steps
* Remind PM to down the site before proceed
* Firebase: get subscription ID of member site owner

   ![image](https://irt-cdn.multiscreensite.com/5262533d8aca4c75a073f9131045178a/dms3rep/multi/maweb-14.JPG)

* Stripe: search subscription ID on stripe

   ![image](https://irt-cdn.multiscreensite.com/5262533d8aca4c75a073f9131045178a/dms3rep/multi/maweb-15.JPG)

* Unpublished the site and check site details through postman
* Stripe: go to stripe and find the coupon used then add metadata on the active subscription [cancelled_by : "EDITOR"]
   * go to stripe and edit metadata

      ![image](https://irt-cdn.multiscreensite.com/5262533d8aca4c75a073f9131045178a/dms3rep/multi/maweb-16.JPG)

* Cancel the subscription
   * Stripe: cancel subscription

      ![image](https://irt-cdn.multiscreensite.com/5262533d8aca4c75a073f9131045178a/dms3rep/multi/maweb-17.JPG)

* Migrate the site to the member account
* Remove permission to the member placeholder
   * Postman:
* Remove the site data node on firebase from the member placeholder of the site
* Double check the site data on the member's account if complete


