## Requirements
* Email

## Curl
```php
curl --location 'https://www.webcenter.tech/modulesrc/php/webhook-wco-membership.php' \
--header 'Authorization: Basic bWF3ZWJjZW50ZXJzOmx6N2E4ajFON21lcWNHajg=' \
--header 'Content-Type: application/json' \
--data-raw '{
    "type": "succeeded_payments",
    "email": "sumsum940731@gmail.com"
}'
```

## Steps
* Change the email to client email and run on the postman