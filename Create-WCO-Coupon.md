# Requirements:
* Distributor ID

# Postman
* Endpoint
* Notes: replace the  green text using clients distrubutor ID

```php
curl --location 'https://www.webcenter.tech/modulesrc/php/actions.php' \
--header 'Authorization: Basic API-KEY' \
--header 'Content-Type: application/json' \
--data '{
    "action":"Create WCO Coupon",  
    "name":"MA038435715-2 - Oasis Basic Free",  
    "id":"038435715-2-MAOBF",  
    "percent_off":100,  
    "duration":"forever",  
    "max_redemptions":1,  
    "distributorID":"038435715"  
}' 
```

## Steps
* Run the Curl on Postman and replace the Partners Distributor ID, if add new coupon to existing WCo add "-2", "-3" etc..

   ![image](https://irt-cdn.multiscreensite.com/5262533d8aca4c75a073f9131045178a/dms3rep/multi/maweb-7.JPG)
   ![image](https://irt-cdn.multiscreensite.com/5262533d8aca4c75a073f9131045178a/dms3rep/multi/maweb-8.JPG)
