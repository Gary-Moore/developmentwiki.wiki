## MSAL.js

The MSAL library for JavaScript enables client-side JavaScript web applications, running in a web browser, to authenticate users using Azure AD work and school accounts (AAD), Microsoft personal accounts (MSA) and social identity providers like Facebook, Google, LinkedIn, Microsoft accounts, etc. through Azure AD B2C service. It also enables your app to get tokens to access Microsoft Cloud services such as Microsoft Graph.

[msal.js github](https://github.com/AzureAD/microsoft-authentication-library-for-js)

[getting started](https://docs.microsoft.com/en-gb/azure/active-directory/develop/tutorial-v2-javascript-spa)

[Angular MSAL library](https://github.com/AzureAD/microsoft-authentication-library-for-js/tree/dev/lib/msal-angular)

#### Install npm

```
npm install msal
```
#### Install angular msal package
```
npm install @azure/msal-angular --save
```

### Include and initialize the MSAL module in your app module.
```
@NgModule({
  imports: [ MsalModule.forRoot({
                    clientID: "Your client ID"
                })]
         })

  export class AppModule { }
```

### Secure the routes in your application
You can add authentication to secure specific routes in your application by just adding canActivate : [MsalGuard] to your route definition. It can be added at the parent or child routes.
```
 { path: 'product', component: ProductComponent, canActivate : [MsalGuard],
    children: [
      { path: 'detail/:id', component: ProductDetailComponent  }
    ]
   },
  { path: 'myProfile' ,component: MsGraphComponent, canActivate : [MsalGuard] },
```

### Get tokens for Web API calls
MSAL Angular allows you to add an Http interceptor (MsalInterceptor) in your app.module.ts as follows. MsalInterceptor will obtain tokens and add them to all your Http requests in API calls except the API endpoints listed as unprotectedResources.
```
providers: [ ProductService, {
        provide: HTTP_INTERCEPTORS,
        useClass: MsalInterceptor,
        multi: true
    }
   ],
```