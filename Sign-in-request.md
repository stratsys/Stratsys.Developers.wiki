Stratsys Identity Server supports several OpenId Connect flows:
* [Client credentials flow](https://github.com/stratsys/Stratsys.Developers/wiki/Sign-in-request#service-to-service-calls-using-client-credentials)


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
When using a shared secret, a service-to-service access token request contains the following parameters:

| **Parameter**| **Description**| **Required**|
|---|---|---|
| grant_type | Specifies the requested response type. In a Client Credentials Grant flow, the value must be **client_credentials**. | yes |
| client_id| The client id, found in **Platform Developers** under **Clients**, selecting the client you are using.| yes |
|client_secret|Enter a key registered for the calling web service or application. Keys are located in **Secrets** under **Settings**.|yes|
|scope|The **scope** allows the application to express the desired scope(s) of the access request.|yes|

### Example
The following HTTP POST requests an access token for a web service requiring the user.readwrite scope with a certificate. (HTTP body realigned for readability.)

```
POST /[tenantId]/connect/token HTTP/1.1
Host: https://platformlogin[environment].stratsys.se
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials
&scope=user.readwrite
&client_id=0818-4287-7414-35
&client_secret=K%2FMhc%2BlRGDdFWgKvl3SMnA%3D%3D
```

### Second case: Access token request with a certificate
A service-to-service access token request with a certificate contains the following parameters:

| **Parameter**| **Description**| **Required**|
|---|---|---|
| grant_type | Specifies the requested response type. In a Client Credentials Grant flow, the value must be **client_credentials**. | yes |
| client_id| The client id, found in **Platform Developers** under **Clients**, selecting the client you are using.| yes |
|client_assertion_type|The value must be `urn:ietf:params:oauth:client-assertion-type:jwt-bearer`|yes|
|client_assertion|An assertion (a JSON Web Token) that you need to create and sign with the certificate you registered as credentials for your application. Read about [certificate credentials](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-certificate-credentials) to learn how to register your certificate and the format of the assertion.|yes|
|scope|The **scope** allows the application to express the desired scope(s) of the access request. Go to **Platform Developers** -> **Clients** -> your **client** -> **Settings** -> **API resources** to view or edit the scopes available.|yes|

### Example
The following HTTP POST requests an access token for a web service requiring the `user.readwrite` scope with a certificate. (HTTP body realigned for readability.)

```
POST /[tenantId]/connect/token HTTP/1.1
Host: https://platformlogin[environment].stratsys.se
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials
&scope=user.readwrite
&client_id=0818-4287-7414-35
&client_assertion_type=urn%3Aietf%3Aparams%3Aoauth%3Aclient-assertion-type%3Ajwt-bearer
&client_assertion=ey{a lot of characters here}O9WGWUyMdLiDipnmv5w
```

## Service-to-Service Access Token Response
A success response contains a JSON OAuth 2.0 response with the following parameters:

| **Parameter**| **Description**|
|---|---|
|access_token|The requested access token. The calling web service can use this token to authenticate to the receiving web service.|
|token_type|	Indicates the token type value. The only type that Identity Server supports is **Bearer**. For more information about bearer tokens, see [The OAuth 2.0 Authorization Framework: Bearer Token Usage (RFC 6750)](https://www.rfc-editor.org/rfc/rfc6750.txt).|
|expires_in|How long the access token is valid (in seconds).|

## See also
- [Blog post](https://leastprivilege.com/2018/06/18/making-the-identitymodel-client-libraries-httpclientfactory-friendly/) describing how to use the IdentityModel nuget package for the client credentials flow. In C#.
