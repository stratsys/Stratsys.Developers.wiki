## How to migrate an existing Stratsys Application to Platform.Developers ##

### How to create new client ###
> If your old application had both **Administrator account** and **OAuth2 clients**, we recommend creating one client per type.
* To see your existing application, go to **Stratsys -> Applications -> your application -> Edit**. The type of your new client depends on your old application settings.  

#### General ####
1. Source system: If you have a Source system defined, please follow [How to configure the use of an external source (Stratsys API V1 only)] to add your existing Source system to your new client.
2. Version: If your application uses a planning version, you need to add a claim to indicate this. Go to **Client -> Settings -> Claims** and add a claim with Type `useplanningversion` and Value `true`.

#### Administrator account ####
> The **Administrator account** used basic authentication. The Client ID and Client Secret where base64 encoded and sent in an Authorization header.
Basic authentication is not supported in Platform.Developers. Instead, you create a client with the **Client credentials** grant type.
1. Go to **Clients -> Add client**, then create a new client with client type **Web application/Server to server** and Grant type **Client credentials**.
 2. To authorize API requests using this new client, an access token needs to be fetched. This is done by requesting a token from the _token_endpoint_ , described in the [Metadata document](https://github.com/stratsys/Platform.Developers/wiki/Metadata-document#metadata-document).
#### OAuth2 clients ####
> If your old application was a of type **Web application**, you have several choices:
1. If the client was used in a _javascript app_, then your new client should have grant type **Implicit**.
   1. Go to Clients -> Add client, then create a new client with client type **Web application/Server to server** and Grant type **Implicit**.
   2. For detailed instructions of how to setup a client please click [here](https://github.com/stratsys/Platform.Developers/wiki/How-to-set-up-integration-between-StratsysIdentityServer-and-third-party-application#create-client).
   3. In the implicit flow there is no need to make separate calls; a call to the _authorization_endpoint_ , described in the [Metadata document](https://github.com/stratsys/Platform.Developers/wiki/Metadata-document#metadata-document), will fetch both the ID Token and the Access Token.
   4. The client also need to be able to receive access tokens via the browser. To enable this, go to **Client -> Settings -> Properties ->** check **Allow access token via browser**.
2. If your old client was a web application able to maintain a secret, then use the **Hybrid** grant type.
   * The **Hybrid flow** is a combination of the implicit and authorization code flow, use this flow if you want to allow the application front-end and back-end to receive tokens separately from one another.
3. If you don't have support for OpenId (and thus cannot use the Implicit flow), then use the **Authorization code** grant type.
   * In the **Authorization code** flow, no tokens are exposed to the user agent or applications with access to the user agent.
4. If the client was used for _SSO only_, then your new client should have grant type **Implicit**.
   * Notice that the scope **Profile** is no longer supported. If you need profile data, call the userinfo_endpoint (see [Metadata document](https://github.com/stratsys/Platform.Developers/wiki/Metadata-document#metadata-document)) or extract the user information from the Id Token.
5. To be able to make calls against **Stratsys API v1**, you need to add the Stratsys API v1 API resource to your new client. 
   1. Go to **Client -> Settings -> Api resources -> Add resource -> Stratsys API v1**. 
   2. Pick the **Stratsys API v1 full access** scope and click **Save**.
4. You should now be ready to go using your new client! 🥇 