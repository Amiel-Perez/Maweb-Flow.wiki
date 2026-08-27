### Requirements
* WCO UID
* Member UID

### Application
* Webcenter: https://www.webcenter.tech/admin/tools/migration.html
* PWD: Developer123!

# Migration
## Legacy to All Access 
* Step 1: Open Airtable, go to Migration Table and replace the existing Member UUID and Site Name fields and empty the Site Permissions, Details and Migration Status fields. Set Plan Type: A1802 and Site Type: advance. 
* Step 2: Go to https://www.webcenter.tech/admin/tools/migration.html and validate partner UID(WCO UID:), and migrate the site/s. Site Permissions, Details and Migration Status fields will automatically populated after migrations.
* Step 3: Go to Airtable Maweb  to Migrate table(Admin View) and add the new records
* Step 4: Copy these fields from on Migration table and paste to to Maweb to Migrate table(Admin View)
* Step 5: Add details on the following fields, set memberEmaiPlaceHolder and memberUUIDPlaceholder fields to N/A if no details provided.

<br></br>
# Site Transfer
## WCO Account Member to Member 
### Published Site
* Step 1: Cancel Subscription on Stripe to unpublished the site and  remove the subscription to the current owner
  * In Firebase, get the subscription ID of member site owner
  * In Stripe, search for the subscription ID, select the Subscription result, add metadata on the active subscription [cancelled_by : "EDITOR"] and go to Actions > Cancel subscription
  * Unpublish via Duda API and then double check the website status
* Step 2: Remove Site Permission and remove site node in the console from current site owner only
* Step 3: Migrate the site 
  * Fill data on [Migration Table](https://airtable.com/appHYWCaSNnApMnTj/tblM4Xcdhyz0N3QF0/viwiXwAcaJgoaZgub?blocks=hide)
  * Migrate site using this tool https://www.webcenter.tech/admin/tools/migration.html

### Unpublished Site
* Step 1: Do the Assign Site feature in the dashboard
* Manual site transfer **(optional/requested)**
  * Follow steps 2-3 from WCO Account Member to Member > Published Site

### Optional step
* Create site coupon by following this [instruction](https://github.com/darrielmeralles/Maweb-Flow/wiki/Create-Site-Coupon)



## WCO member to WCO Member
* Step 1: Remove Site Permission on Both Current WCO and Member
* Step 2: Delete the Site node on the console from the current member
* Step 3: Migrate the site and create site coupon


