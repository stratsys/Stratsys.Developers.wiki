## How to configure the use of an external source (Stratsys API V1 only) ##

> Stratsys API V1 provides several APIs that are accessible by using access token from StratsysIdentityServer. These APIs can (optionally) be configured to internally use the external IDs mapped for a given source system.

1. First, check the name on the external source that you want to map.
   1. Go to Stratsys 
   2. Go **Administration -> Source system and external codes** -> **add** or, if you already have a source system, **edit**.
   3. Note the name of the `Source system`, this will be mapped as a claim in Platform.Developers.
2. In the left hand navigation pane, click on **Clients**, then select **client**, and under **Settings** click on **Claims**.
3. Add claim with type `externalsource` and the name of the `Source system` as value.
4. You will also need to enable sending client claims along with the access token. This is done in Settings, then under Properties select Always send claims.
5. You can now use configured IdMappings for a source system together with Stratsys API V1.