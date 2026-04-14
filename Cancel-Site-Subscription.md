**Requirements:**
* WCO UID
* Member UID
* Site alias

**Steps:**
* Step 1: Cross-check website status via Duda API
* Step 2: In Stripe, find the site alias. Under the 'Subscriptions' section, click on a subscription that has active status. Then add metadata on the active subscription [cancelled_by : "EDITOR"] and then go to Actions > Cancel subscription
* Step 3: [OPTIONAL] Unpublish via Duda API and then double check the website status
* Step 4: In console, create backup via export, search member's site via member UID and delete the site node
* Step 5: Migrate the site to refresh the site's node with updated data that will be used upon republishing.