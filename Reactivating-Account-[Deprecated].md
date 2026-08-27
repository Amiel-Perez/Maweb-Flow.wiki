## Requirements
* Email

## Curl
```php
curl --location 'https://www.webcenter.tech/modulesrc/php/webhook-wco-membership.php' \
--header 'Authorization: Basic API-KEY' \
--header 'Content-Type: application/json' \
--data-raw '{
    "type": "succeeded_payments",
    "email": "sumsum940731@gmail.com"
}'
```

## Steps
* Change the email to client email and run on the postman