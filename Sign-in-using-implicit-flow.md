# Browser based calls using implicit flow
> The OAuth2 implicit grant allows a client to obtain an access token (and id_token, when using OpenId Connect) directly from the authorization endpoint, without contacting the token endpoint nor authenticating the client. 

The  implicit flow works as follows:
1. The client sends an authentication request to the Identity Server.
2. The Identity Server redirects user to login page. 
3. The user logs in.
4. Identity Server redirects the user to a specified redirect url with an Id Token and, if requested, an access Token.
5. The client validates the Id Token and gets the user subject Id.

## See also
- In-depth explanation of the [implicit flow in Azure AD](https://docs.microsoft.com/en-us/azure/active-directory/develop/v1-oauth2-implicit-grant-flow)
- Read the [specification](https://openid.net/specs/openid-connect-core-1_0.html#ImplicitFlowAuth)