## Requirements
* WCO UID
* Member UID

# Without Sites
## Steps
* Create backup [FIREBASE]
* Remove yung member account node [FIREBASE]
* Delete account in Authentication [FIREBASE]
* Delete customer [STRIPE]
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
      * Do [Site Transfer Migration](https://github.com/darrielmeralles/Maweb-Flow/wiki/Site-Transfer-Migration) once the partner created and has member 
   * If No
      * Remove Site Permission on both WCO and Member
      * Do [Site Transfer Migration](https://github.com/darrielmeralles/Maweb-Flow/wiki/Site-Transfer-Migration) once the partner created and has member approve by the partner
* Migrate the site
* Remove member account node [FIREBASE]
* Delete account in Authentication [FIREBASE]
* Delete customer [STRIPE]
* Delete email [DUDA]
* Ask for the payload and rerun via WCO account creation [POSTMAN]