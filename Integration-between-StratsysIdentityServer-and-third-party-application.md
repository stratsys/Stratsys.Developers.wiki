## How to set up integration between StratsysIdentityServer and third party application ##

## Create client ##

> Clients represent applications that can request tokens from your identityserver.

1. In the left hand navigation pane, click on **Clients**.
2. Click **Add client** and fill in name and type.
3. Provide a **Redirect URI**, which Platform developers will use to return token responses. Enter a value specific to your application, .e.g `https://mycustommadeapp.example.se/*/callback.`
4. Provide a **Postlogout URI**, this can be used to allow the user to redirect back to the client after sign-out, .e.g `https://mycustommadeapp.example.se/*/home`.
5. Provide a **Cors origin URI**, simply add the origins of the client under **CORS origins** and Platform developers will consult these values to allow cross-origin calls from the origins. .e.g `https://mycustommadeapp.example.se`.
6. Once you've completed adding the client, Platform developers will assign your application a unique client identifier, the _Client ID_.

## Create Api resource ##

> To allow the client to request access tokens for an Api, you need to define Api resources.
> More often than not, the Api resources will already be created. In that case it's only a matter of Connecting Api resources to client, see subject below.

1. In the left hand navigation pane, click on **Api resources**.
2. Click **Add Api resource** and fill in name and display name.
3. You also need to define _scopes_ on your _resource_.
4. The _scope_ allows the application to express the desired scope of the access request.

## Connecting Api resource to client ##
1. The _client_ needs to be allowed access to an Api in order to use it.
2. To do this, click **Clients** in the left hand navigation pane.
3. Select desired _client_, then **Settings** and **Api resources**.
4. Click **Add resource**, then select the desired **Api resource**.
5. Expand the selected **Api resource**, and select which _Scopes_ you wish the _client_ should have access to.