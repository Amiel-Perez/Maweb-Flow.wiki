**Requirements:**
* WCO UID
* Member UID
* Site alias

**Steps:**
* Step 1: [DUDA API] Check website status via Duda API
* Step 2: [STRIPE] Add metadata "cancelled_by" EDITOR
* Step 2.1: [STRIPE] Actions > Cancel subscription
* Step 3: [DUDA API] Unpublish via Duda API
* Step 3.1: [DUDA API] Check website status via Duda API in site 
* Step 4: [FIREBASE] In console, create backup via export
* Step 4.1: [FIREBASE] Search member's site via member UID
* Step 4.2: [FIREBASE] Delete site node