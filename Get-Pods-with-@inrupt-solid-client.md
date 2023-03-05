# Imports
> * getPodUrlAll
# [Get Pod(s) associated with the WebID](https://docs.inrupt.com/developer-tools/api/javascript/solid-client/modules/profile_webid.html#getpodurlall)
We can know the webID with `session.info.webId` used in [Login a user with @inrupt solid client authn browser Edit New page](https://github.com/Arquisoft/lomap_en3b/wiki/Login-a-user-with-@inrupt-solid-client-authn-browser). 

With the function `getPodUrlAll(webId, options?): Promise<[UrlString]>` we can discover the Pods an agent advertises for in their profile resources. Both the agent’s WebID and alternative profiles are fetched. 

Since the returning value is a list, we can use the javascript foreach to iterate over it. An example will be:
`const mypods = await getPodUrlAll(webID, { fetch: fetch });`
`mypods.forEach((mypod) => {doSometing(mepod)}); `

# Links of interest
[Read/Write Structured Data](https://docs.inrupt.com/developer-tools/javascript/client-libraries/tutorial/read-write-data/)