**Requirements:**
* WCO UID
* Member UID
* Site alias

**Steps:**
* [DUDA API] Check website status via Duda API
* [STRIPE] Add metadata "cancelled_by" EDITOR
* [STRIPE] Actions > Cancel subscription
* [DUDA API] Unpublish via Duda API
* [DUDA API] Check website status via Duda API
* [FIREBASE] In console, create backup via export
* [FIREBASE] Search member's site via member UID
* [FIREBASE] Delete site node
* [AIRTABLE] In airtable, Migration, replace member UID and sitename. remove site permissions, site details, migration status
* Go here https://www.webcenter.tech/tools/migration.html