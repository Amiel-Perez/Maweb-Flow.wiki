![image](https://github.com/darrielmeralles/Maweb-Flow/assets/76947769/e6620728-1d17-4692-b106-a10e4967cac7)

Requirements:
* WCO UID
* WCO Email
* Member UID
* Site alias

Steps:
* Check site status
  * If there's no edit site button and the site status is "Cancelled", just inform the SA about the status (note that the client must settle the payment first)
  * If site is unpublished and the edit site button was clicked and nothing happens, advice to allow pop-ups and redirects from https://www.webcenter.tech/. This is to redirect from webcenter to oasis-admin for checkout.
    * It is just a browser security measures.
  