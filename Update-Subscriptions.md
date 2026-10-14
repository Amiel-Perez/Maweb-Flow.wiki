Covers downgrade and upgrade subscriptions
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

//Ecomm Type
18 third-party
48 native

//Hosting
Basic = A
Standard = B
Managed = C

//Ecomm
Standard = 03
Advanced = 04
Elite = 05

Oasis Monthly Hosting - Basic
Oasis Monthly Hosting - Basic + Ecomm Standard
Oasis Monthly Hosting - Basic + Ecomm Advanced
Oasis Monthly Hosting - Basic + Ecomm Elite

Oasis Monthly Hosting - Standard
Oasis Monthly Hosting - Standard + Ecomm Standard
Oasis Monthly Hosting - Standard + Ecomm Advanced
Oasis Monthly Hosting - Standard + Ecomm Elite

Oasis Monthly Hosting - Managed
Oasis Monthly Hosting - Managed + Ecomm Standard
Oasis Monthly Hosting - Managed + Ecomm Advanced
Oasis Monthly Hosting - Managed + Ecomm Elite


Sample Product Code: A4802

```

## Steps
* Fill out the body using clients and subscription info and run in the postman
* Make sure to check the current plan and whether the site has a Store so you can determine the correct product code to use. For example, 18** for Third-party Store and 48** for Native Store)

## Fields
* "userUID": memberUID
* "site_name": "07f15f58"
* "product_code": Code: custom-function.php[Target],

   ![image](https://irt-cdn.multiscreensite.com/5262533d8aca4c75a073f9131045178a/dms3rep/multi/maweb-40.JPG)

* "product_name": Code: products.js [Target],

   ![image](https://irt-cdn.multiscreensite.com/5262533d8aca4c75a073f9131045178a/dms3rep/multi/maweb-41.JPG)
   * Alternatively, you can check the product_nickname key of the target plan under the WCO's activated product node 
     <img width="857" height="432" alt="image" src="https://github.com/user-attachments/assets/6a3b2a0a-5f2b-41e5-81e7-a905af96e206" />

* "external_uid": WCO UID,
* "subscription_id": Stripe[Current],

   ![image](https://irt-cdn.multiscreensite.com/5262533d8aca4c75a073f9131045178a/dms3rep/multi/maweb-42.JPG)

* "pricingID": Firebase: WCO Product List [Target]

   ![image](https://irt-cdn.multiscreensite.com/5262533d8aca4c75a073f9131045178a/dms3rep/multi/maweb-43.JPG)

* "stripe_account":"acct_1NR5nPI4tMtFxQqW" [Either Global or Taiwan depends where the account is created]

* [For downgrade from with eComm to free] If with store, request sa Duda support na ipatanggal ang store


