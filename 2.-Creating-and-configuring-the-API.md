### Step by step guide:

**1- App registration:**

[https://portal.azure.com/#home](https://portal.azure.com/#home)

Azure Active Directory -> App Registration -> New Registration 

* Name your API
* Accounts in this organizational directory only (Single Tenant)
* Redirect URI is not needed as our app running and authenticating in the background
* Click register

Info needed from the new API:
* Application (client) ID
* Directory (tenant) ID
* OAuth 2.0 authorization endpoint (v2)

**2- Configure API permissions** 

API permissions -> Add a permission -> Microsoft APIs -> Microsoft Graph -> Delegated permissions -> Select permissions

Then click add permissions (In this tutorial, permissions needed are “Sites.ReadWrite.All” and “Files.ReadWrite.All”)

**3- Expose the API by adding a scope**

Expose an API -> Add a scope -> Fill Scope name -> Select consent: Admins and users -> Fill description -> Click add scope

**4- Expose the API by adding a client application**

Expose an API -> Add a client application -> Enter Client ID -> select the Authorized scopes -> click add application

**5- Edit the Manifest**

Last very important step in the API set up is to go to Manifest and set the Oauth2IdToken and ImplicitFlow to true
