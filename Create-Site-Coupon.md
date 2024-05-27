# Requirements:
* WCO UID
* Member UID
* Site Name

# Postman
* Endpoint
* Notes: replace the  green text using clients Sitename

```php
curl --location 'https://www.webcenter.tech/modulesrc/php/actions.php' \  
--header 'Authorization: Basic bWF3ZWJjZW50ZXJzOmx6N2E4ajFON21lcWNHajg=' \  
--header 'Content-Type: application/json' \  
--data '{  
    "action": "Create Site Coupon",  
    "name": "MA3215146e - Website Setup Fee",  
    "id": "3215146e-MAWSF",  
    "percent_off": 100,  
    "duration": "once",  
    "max_redemptions": 1,  
    "siteName": "3215146e"  
} 
```

# Steps
* Check  if the site exists on Airtable **_Maweb to Migrate_** Table
   * If yes and have coupon code already, delete the following fields https://prnt.sc/q_xpqRcjMy7d  and Add suffix on site name if already exist
   * If not exist, create a new fields and add the site name https://prnt.sc/PjPq4tKQlH9Z, and do  step 2 and 3
* Get Site ID, and use as parameter on Postman Endpoint
* Run the postman, and it will automatically add on Airtable 
