# Requirements:
* Payload

# Postman
* Endpoint
* Notes: replace the  green text using clients Sitename

## Payload
```json
{ 
   "rep_id": "09262023", 
   "distributor_id": "09262023-001", 
   "first_name": "Trek", 
   "last_name": " Partner 3", 
   "phone_number": "0123456789", 
   "email": "trekramospacleb+p3@gmail.com", 
   "geo_country_id": "1", 
   "default_language": "en" 
}  
```

## Postman: 
```php
curl --location 'https://www.webcenter.tech/modulesrc/php/account-creation.php' \
--header 'Authorization: Basic API-KEY' \
--header 'Content-Type: application/json' \
--data-raw '{
    "rep_id":"10380327",
    "distributor_id":"893640318",
    "first_name":"JENNY POH YING",
    "last_name":"SIN",
    "phone_number":"6582252511",
    "email":"jennysin07@gmail.com",
    "geo_country_id":"1",
    "default_language":"en"
}'   
```

## Steps
* Run the Postman

