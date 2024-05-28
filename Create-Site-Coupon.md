# Requirements:
* WCO UID
* Member UID
* Site Name

# Postman
* Endpoint
* Notes: replace the  green text using clients Sitename

```php
curl --location 'https://www.webcenter.tech/modulesrc/php/actions.php' \  
--header 'Authorization: Basic API-KEY' \  
--header 'Content-Type: application/json' \  
--data '{  
    "action": "Create Site Coupon",  
    "name": "MA3215146e - Website Setup Fee",  
    "id": "3215146e-MAWSF",  
    "percent_off": 100,  
    "duration": "once",  
    "max_redemptions": 1,  
    "siteName": "3215146e"  
}'
```

# Steps
* Check  if the site exists on Airtable **_Maweb to Migrate_** Table
   * If yes and have coupon code already, delete the following fields and Add suffix on site name if already exist(if they want to add new coupon to the site)

      ![image](https://irt-cdn.multiscreensite.com/5262533d8aca4c75a073f9131045178a/dms3rep/multi/maweb-4.JPG)
      ![image](https://irt-cdn.multiscreensite.com/5262533d8aca4c75a073f9131045178a/dms3rep/multi/maweb-6.JPG)

   * If not exist, create a new fields and add the site name and do  step 2 and 3

      ![image](https://irt-cdn.multiscreensite.com/5262533d8aca4c75a073f9131045178a/dms3rep/multi/maweb-5.JPG)

* Get Site ID, and use as parameter on Postman Endpoint
* Run the postman, and it will automatically add on Airtable 
