_Scenario: The client already avail a non-ecommerce plan then they want to upgrade with ecommerce_

## Requirements
* WCO UID
* Member UID
* SiteID

## Steps
* Check Member email using Member UID on Firebase Authentication https://prnt.sc/_mpw6uh5YUxc
* Cancel the site
   * STRIPE:
      * Search for member email https://prnt.sc/InEKvGYB7hDX and click to open
      * Go to overview tab and select active subscription https://prnt.sc/VrsVFN6bs44t
      * Click Edit Meta Data https://prnt.sc/_wHhDAFDsLD2 and Add Another Item https://prnt.sc/eMMN2wrfKLVK then add [cancelled_by : "EDITOR"] https://prnt.sc/bwdV3z4fnlTA
      * Go to Actions and click Cancel Subscription: https://prnt.sc/pkGylQBII7gf
      * Find the subscription of the site then add metadata on the active subscription [cancelled_by : "EDITOR"]
   * POSTMAN:
      * Unpublished site using postman
   * FIREBASE:
      * Check the member info on firebase Realtime database
      * Search WCO account https://prnt.sc/TrBgTRsghnkd
      * Go to clients node and search for Member UID: https://prnt.sc/Fezsba9TAh7j
      * Delete site before migrate to avoid overwrite https://prnt.sc/a-m444nqzU_7
* Migrate the site
* Change site "hosting_status" to "prospect" (Firebase)
* Re-activate site
* Create coupon for specific product

