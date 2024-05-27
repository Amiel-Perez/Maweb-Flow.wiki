## Requirements
* Email

```php
curl --location 'https://www.webcenter.tech/modulesrc/php/webhook-wco-membership.php' \
--header 'Authorization: Basic bWF3ZWJjZW50ZXJzOmx6N2E4ajFON21lcWNHajg=' \
--header 'Content-Type: application/json' \
--data-raw '{
    "type": "cancelled_account",
    "email": "serena_yang2004@yahoo.com"
}'
```

## Steps
* Run on Postman
* Check Account Status on WCO Account table(Airtable) if suspended