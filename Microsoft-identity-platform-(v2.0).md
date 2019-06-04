## Overview
Microsoft identity platform is an evolution of the Azure Active Directory (Azure AD) developer platform. It allows developers to build applications that sign in all Microsoft identities and get tokens to call Microsoft APIs, such as Microsoft Graph, or APIs that developers have built. The Microsoft identity platform consists of:

OAuth 2.0 and OpenID Connect standard-compliant authentication service that enables developers to authenticate any Microsoft identity, including:
* Work or school accounts (provisioned through Azure AD)
* Personal Microsoft accounts (such as Skype, Xbox, and Outlook.com)
* Social or local accounts (via Azure AD B2C)
* Open-source libraries: Microsoft Authentication Libraries (MSAL) and support for other standards-compliant libraries
* Application management portal: A registration and configuration experience built in the Azure portal, along with all your other Azure management capabilities.
* Application configuration API and PowerShell: which allows programmatic configuration of your applications through REST API (Microsoft Graph and Azure Active Directory Graph 1.6) and PowerShell, so you can automate your DevOps tasks.

### The basics
You must register each app that uses the Microsoft identity platform endpoint in the new App registrations portal. The app registration process collects and assigns these values for your app:

* An Application (client) ID that uniquely identifies your app
* A Redirect URI that you can use to direct responses back to your app
* A few other scenario-specific values such as supported account types

After the app is registered, the app communicates with Microsoft identity platform by sending requests to the endpoint. You also have the option to implement the authentication logic yourself by creating requests to these endpoints:

```
https://login.microsoftonline.com/common/oauth2/v2.0/authorize
https://login.microsoftonline.com/common/oauth2/v2.0/token
```