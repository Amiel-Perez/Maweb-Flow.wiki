## Requirements
* WCO UID
* Member UID
* Site alias
* Shop.com advertiser ID

**Steps:**
* Check the Advertiser ID on the Shop.com Merchants table
  * If it doesn't exist, tell the SA that Shop.com haven't added it yet 
  * If it exist, do this:
    * Change its status value to "In-Progress"
    * Get and copy the SHOP.COM Tracker [here](https://codefile.io/f/23xnlkfsnq) 
    * Paste the code on the body-end.html of the provided site
    * Add the site alias and change the status to "Code Deployed"