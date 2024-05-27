# Requirements:
* Distributor ID

# Postman
* Endpoint
* Notes: replace the  green text using clients Sitename

```curl
curl --location 'https://www.webcenter.tech/modulesrc/php/actions.php' \
--header 'Authorization: Basic bWF3ZWJjZW50ZXJzOmx6N2E4ajFON21lcWNHajg=' \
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
* Run the Curl on Postman and replace the Partners Distributor ID