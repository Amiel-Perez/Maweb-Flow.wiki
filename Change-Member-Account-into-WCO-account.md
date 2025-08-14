## Requirements
* WCO UID
* Member UID

# Without Sites
## Steps
* Create backup [FIREBASE]
* Remove yung member account node [FIREBASE]
* Remove yung member user reference node sa shard 1 or sa user reference shard [FIREBASE]
* Delete account in Authentication [FIREBASE]
* Delete customer [STRIPE]
* Delete account [DUDA]
* Ask for the payload and rerun via WCO account creation [POSTMAN]

# With Sites
## Steps
* Create backup [FIREBASE]
* Check if site is PUBLISHED
   * If yes
     * Inform SA that we will cancel the subscription of the site
     * Add metadata on the coupon [cancelled_by : "EDITOR"]
     * Canceled the coupon
      * Remove Site Permission on both WCO and Member 
   * If No
      * Remove Site Permission on both WCO and Member
* Remove member account node [FIREBASE]
* Remove member UID node in user reference [FIREBASE]
* Delete account in Authentication [FIREBASE]
* Delete customer [STRIPE]
* Delete email [DUDA]
* Ask for the payload and rerun via WCO account creation [POSTMAN]
* Do [Site Transfer Migration](https://github.com/darrielmeralles/Maweb-Flow/wiki/Site-Transfer-and-Migration) once the partner created and has member approve by the partner