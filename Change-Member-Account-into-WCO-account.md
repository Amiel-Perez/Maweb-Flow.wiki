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
* Check if Site is PUBLISHED
   * If yes
     * Add metadata on the wrong coupon [cancelled_by : "EDITOR"]
     * Canceled the wrong coupon
   * If No
      * Remove Site Permission on both WCO and Member
      * Do [Site Transfer Migration](https://github.com/darrielmeralles/Maweb-Flow/wiki/Site-Transfer-Migration) once the partner created and has member approve by the partner
Migrate the site
* Remove yung member account node [FIREBASE]
* Delete account in Authentication [FIREBASE]
* Delete customer [STRIPE]
* Ask for the payload and rerun via WCO account creation [POSTMAN]