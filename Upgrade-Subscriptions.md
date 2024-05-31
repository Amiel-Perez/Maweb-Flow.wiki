## Requirements
* userUID
* site_name
* product_code
* product_name
* external_uid
* subscription_id
* pricingID

## Curl
```php
curl --location 'https://www.webcenter.tech/modulesrc/php/actions.php' \
--header 'Authorization: Basic bWF3ZWJjZW50ZXJzOmx6N2E4ajFON21lcWNHajg=' \
--header 'Content-Type: application/json' \
--data '{
    "action":"Upgrade Ecom Published",
    "accountType": "2",
    "userUID": "qgIGbmDpknP3a2OTmnX4mCj2Hy12",
    "site_name": "07f15f58",
    "product_code": "B1803",
    "product_name":"Oasis Monthly Hosting - Standard + Ecomm 100",
    "external_uid": "0AXLC2887JPlKlYDdqoeQ7Y18SU2",
    "subscription_id":"sub_1P9E3uI4tMtFxQqW78Dvb26S",
    "pricingID": "price_1Nzi8wI4tMtFxQqWiIKJuV1Q",
    "stripe_account":"acct_1NR5nPI4tMtFxQqW"
}'
```

## Body
```json
{
    "action":"Upgrade Ecom Published",
    "accountType": "2",
    "userUID": "qgIGbmDpknP3a2OTmnX4mCj2Hy12",
    "site_name": "07f15f58",
    "product_code": "B1803",
    "product_name":"Oasis Monthly Hosting - Standard + Ecomm 100",
    "external_uid": "0AXLC2887JPlKlYDdqoeQ7Y18SU2",
    "subscription_id":"sub_1P9E3uI4tMtFxQqW78Dvb26S",
    "pricingID": "price_1Nzi8wI4tMtFxQqWiIKJuV1Q",
    "stripe_account":"acct_1NR5nPI4tMtFxQqW"
}
```

## Steps
* Fill out the body using clients and subscription info and run in the postman

## Fields
* "userUID": memberUID
* "site_name": "07f15f58"
* "product_code": Code: init.php[Target],

   ![image](https://irt-cdn.multiscreensite.com/5262533d8aca4c75a073f9131045178a/dms3rep/multi/maweb-40.JPG)

* "product_name": Code: products.js [Target],

   ![image](https://irt-cdn.multiscreensite.com/5262533d8aca4c75a073f9131045178a/dms3rep/multi/maweb-41.JPG)

* "external_uid": WCO UID,
* "subscription_id": Stripe[Current],

   ![image](https://irt-cdn.multiscreensite.com/5262533d8aca4c75a073f9131045178a/dms3rep/multi/maweb-42.JPG)

* "pricingID": Firebase [Target]
   * Can be found WCO product list
      ![image](https://irt-cdn.multiscreensite.com/5262533d8aca4c75a073f9131045178a/dms3rep/multi/maweb-43.JPG)

* "stripe_account":"acct_1NR5nPI4tMtFxQqW" [Fixed]