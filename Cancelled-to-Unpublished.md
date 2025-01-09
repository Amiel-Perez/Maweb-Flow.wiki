## Requirements
* Site alias

**Steps:**
* 1. Check site status
  * 1.1 If the status is "suspended", rerun the webhook
  * 1.2 If the status is "cancelled",
    * 1.2.1 On Console, create a backup and delete the site node
    * 1.2.2 Migrate the site. By this, the status will be changed to "unpublished" and the client can publish again the site.