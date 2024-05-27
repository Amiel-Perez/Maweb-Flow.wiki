## Requirements
* subscription_id

Curl
```php
curl --location --request GET 'https://www.webcenter.tech/modulesrc/php/actions.php' \
--header 'Content-Type: application/json' \
--data '{
    "action": "Get Subscription Details",
    "subscription_id": "sub_1P9E3uI4tMtFxQqW78Dvb26S",
    "stripe_account":"acct_1NR5nPI4tMtFxQqW"
}'
```

## Steps
* Change the subscription ID and run in the postman