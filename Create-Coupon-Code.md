# Requirements:
* WCO UID: 7nbZKIyTC3Ttsj8T9U1fSsmX7EO2
* Member UID: HrS65gPBVYTV4qmGKa5w0aJqasJ3
* Site: c608b89a

# Postman
* Endpoint
* Notes: replace the  green text using clients Sitename

```curl
curl --location 'https://www.webcenter.tech/modulesrc/php/actions.php' \  
--header 'Authorization: Basic bWF3ZWJjZW50ZXJzOmx6N2E4ajFON21lcWNHajg=' \  
--header 'Content-Type: application/json' \  
--data '{  
    "action": "Create Site Coupon",  
    "name": "MA3215146e - Website Setup Fee",  
    "id": "3215146e-MAWSF",  
    "percent_off": 100,  
    "duration": "once",  
    "max_redemptions": 1,  
    "siteName": "3215146e"  
}
```


# Steps: 
1. Check  if the site exists on Airtable **Maweb to Migrate **Table