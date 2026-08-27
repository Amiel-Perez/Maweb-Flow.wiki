## Requirements
* WCO UID
* Member UID
* Site alias
* Shop.com advertiser ID

**Steps:**
* Check the Advertiser ID on the Shop.com Merchants table
  * If it doesn't exist, tell the SA that Shop.com haven't added it yet 
  * If it exist, do this:
    * Change its status value to "In-Progress"
    * Get and copy the site alias and input it to the siteName column
    * Search the site alias on the Duda dashboard
    * Get and copy the SHOP.COM Tracker [here](https://codefile.io/f/23xnlkfsnq) or check the code below
    * Paste the code on the body-end.html of the provided site
    * Add the site alias and change the status to "Code Deployed"

SHOP.com Tracker
```js
<script> let conversionData, conversionParameter = getAllUrlParameters(), stringifyConversionParameter = JSON.stringify(conversionParameter), encodedData = btoa(stringifyConversionParameter), updateParams = checkURLParams(["AID"]); updateParams && sessionStorage.setItem("conversionData", encodedData); let encodedconversionData = sessionStorage.getItem("conversionData"); conversionData = sessionStorage.getItem("conversionData") ? JSON.parse(atob(encodedconversionData)) : !1, dmAPI.runOnReady("initialize", function() { document.addEventListener("DOMContentLoaded", function() { // hideGoogleTranslateIframe() }), document.addEventListener("snipcart.ready", async () => { if (conversionData) try { await Snipcart.api.cart.update({ metadata: conversionData }) } catch (e) { console.log(e) } }) }); function checkURLParams(e) { const t = new URLSearchParams(window.location.search); return e.every(e => t.has(e)) } function getAllUrlParameters() { let e = {}, t = window.location.search.substring(1).split("&"); for (i = 0; i < t.length; i++) { let n = t[i].split("="); e[n[0]] = decodeURIComponent(n[1]) } return e } </script>