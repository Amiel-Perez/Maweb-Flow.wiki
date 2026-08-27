## Requirements
* WCO UID

## Issues
* Incomplete product display or missing product
* Unable or white screen error when creating site(DIY)
* No edit icon or can't edit product price or fee
* Can't create a website
* Error or black screen upon clicking the publish button

## Reason: 
* Client refreshed/reload the dashboard while all 12 default products didn't load completely

## Steps [Deprecated]
* Check products on Firebase if 12 products are existed https://prnt.sc/5-WzDkCbYInZ
* Inform the SA that we will delete all the products on Firebase and Stripe
* Delete products node on Firebase and Stripe
* Ask the client to reactivate the products and wait all the 12 products to be loaded before refreshing/reloading the dashboard.