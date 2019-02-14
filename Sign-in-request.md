This is described in detail by Microsoft [here](https://docs.microsoft.com/en-gb/azure/active-directory/develop/active-directory-protocols-openid-connect-code#send-the-sign-in-request).

# How the sign-in is made with different grant types

## Service to service calls using client credentials 
> This is the simplest grant type and is used for server to server communication - tokens are always requested on behalf of a client, not a user.

The  client credential flow works as follows:
1. The client application authenticates to the Identity Server token issuance endpoint and requests an access token.
2. The Identity Server token issuance endpoint issues the access token.