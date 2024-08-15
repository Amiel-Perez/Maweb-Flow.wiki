Issues:
* https://github.com/darrielmeralles/Maweb-Flow/wiki/Product-Related-Issues

**Requirements:**
* WCO UID
* Default currency

**Existing data:**
* Name
* Rep ID
* Distributor ID
* Default Language

**Steps:**
* Create backup
* Delete products on console and Stripe
   * On Stripe, search for the WCO distributor ID, view all the product results, and delete them one by one.
   * If the WCO name in console is different on the customer name in Stripe, just follow the name in console and change the customer name in Stripe
* Visit this page {{your_ngrok_static_domain}}/CamelDev/tcmlgit/wct-webcenter/project/tools/migration.html (i.e. https://exciting-clear-crab.ngrok-free.app/CamelDev/tcmlgit/wct-webcenter/project/tools/migration.html
* Fill out the fields under WCO Product Activator and then submit

