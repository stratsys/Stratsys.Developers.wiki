This is described in detail by Microsoft [here](https://docs.microsoft.com/en-gb/azure/active-directory/develop/active-directory-protocols-openid-connect-code#send-the-sign-in-request).

# Service to service calls using client credentials 
> This is the simplest grant type and is used for server to server communication - tokens are always requested on behalf of a client, not a user.

The  client credential flow works as follows:
1. The client application authenticates to the Identity Server token issuance endpoint and requests an access token.
2. The Identity Server token issuance endpoint issues the access token.

## Request an Access Token
To request an access token, use an HTTP POST to the tenant-specific Identity Server endpoint.
```
https://platformlogin[environment].stratsys.se/[tenantId]/connect/token
```
## Service-to-service access token request
There are two cases depending on whether the client application chooses to be secured by a shared secret, or a certificate.

### First case: Access token request with a shared secret
TODO!

### Second case: Access token request with a certificate
A service-to-service access token request with a certificate contains the following parameters:

| **Parameter**| **Description**| **Required**|
|---|---|---|
| grant_type | Specifies the requested response type. In a Client Credentials Grant flow, the value must be **client_credentials**. | yes |
| client_id| The client id, found in **Platform Developers** under **Clients**, selecting the client you are using. | yes |
|client_assertion_type|The value must be `urn:ietf:params:oauth:client-assertion-type:jwt-bearer`|yes|
|client_assertion|An assertion (a JSON Web Token) that you need to create and sign with the certificate you registered as credentials for your application. Read about [certificate credentials](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-certificate-credentials) to learn how to register your certificate and the format of the assertion.|yes|
|scope|The **scope** allows the application to express the desired scope(s) of the access request. Got to **Platform Developers** -> **Clients** -> your **client** -> **Settings** -> **API resources** to view or edit the scopes available.|yes|
