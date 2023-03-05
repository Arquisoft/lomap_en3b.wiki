# Imports 
Import from **@inrupt/solid-client-authn-browser**
> * login
> * handleIncomingRedirect
> * getDefaultSession
> * fetch

# [Login Process (Since 1.3.0)](https://docs.inrupt.com/developer-tools/api/javascript/solid-client-authn-browser/functions.html)
1. Call login() function (`login(options): Promise<void>`). This method will redirect the user away from our app.

> Two options are mandatory: 
> > > * **options.oidcIssuer**, the user’s identity provider, and 
> > > * **options.redirectUrl**, the URL to which the user will be redirected after logging in their identity provider.
>
> An example of code could be:
> > `login({oidcIssuer: SELECTED_IDP, redirectUrl: window.location.href, clientName: MSG});` 
> where
> > > * **SELECTED_IDP**; is "https://login.inrupt.com" or another POD Provider.
> > > * **window.location.href**; used to come back to the current URL
> > > * **MSG**; an optional message. It can be used to inform the user what app is requesting the access.
>
> **This method does not return anything. The login process is completed by handleIncomingRedirect.**

2. Call handleIncomingRedirect() function to manage login redirect
When redirected after login, finish the process by retrieving session information in the URL to which the user is be redirected by using the previous function. This method completes the login process by processing the information provided by the Solid identity provider through redirect.
`handleIncomingRedirect(inputOptions?): Promise<undefined | [ISessionInfo]>`
> An example of code could be:
> `await handleIncomingRedirect()`
> And now we can check if the user is identified or not with the function `getDefaultSession()` and the parameter `session.info.isLoggedIn`