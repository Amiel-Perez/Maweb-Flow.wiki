# Requirements:
* Distributor ID

# Postman
* Endpoint

```php
curl --location 'https://www.webcenter.tech/modulesrc/php/admin-actions.php' \
--header 'Authorization: Basic API-KEY' \
--header 'Content-Type: application/json' \
--data '{ 
    "action":"Create WCO Coupon", 
    "distributorID":"314010588" 
}' 
```

## Step
* Replace the distributor ID and run it on Postman

* Notes: If it’s the 2nd, 3rd, or any subsequent coupon, delete the coupon in Airtable and Stripe, then run the endpoint again.
