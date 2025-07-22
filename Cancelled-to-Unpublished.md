## Requirements
* Site alias

**Steps:**
* Check site status
  * If the status is "suspended", rerun the webhook
    * Migrate the site. By this, the status will be changed to "unpublished" and the client can publish again the site.
  * If the status is "cancelled",
    * On Console, create a backup and delete the site node
    * Migrate the site. By this, the status will be changed to "unpublished" and the client can publish again the site.