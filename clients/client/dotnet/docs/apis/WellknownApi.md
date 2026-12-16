# Ory.Client.Api.WellknownApi

All URIs are relative to *https://playground.projects.oryapis.com*

| Method | HTTP request | Description |
|--------|--------------|-------------|
| [**DiscoverJsonWebKeys**](WellknownApi.md#discoverjsonwebkeys) | **GET** /.well-known/jwks.json | Discover Well-Known JSON Web Keys |
| [**DiscoverOidcConfiguration**](WellknownApi.md#discoveroidcconfiguration) | **GET** /.well-known/openid-configuration | OpenID Connect Discovery |

<a id="discoverjsonwebkeys"></a>
# **DiscoverJsonWebKeys**
> Task&lt;IDiscoverJsonWebKeysApiResponse&gt; DiscoverJsonWebKeysAsync(System.Threading.CancellationToken cancellationToken = default)

Discover Well-Known JSON Web Keys

This endpoint returns the public JSON Web Keys that verify OpenID Connect ID tokens and OAuth 2.0 JWT access tokens. Use it with client libraries such as [node-jwks-rsa](https://github.com/auth0/node-jwks-rsa). It always includes the key sets `hydra.openid.id-token` and `hydra.jwt.access-token`, and the key sets listed in the `webfinger.jwks.broadcast_keys` configuration value. Each key is reduced to its public part, and symmetric keys are left out. If a listed key set does not exist yet, Ory Hydra generates an RS256 key pair for it.  To publish your own keys, create or import a key set with the `createJsonWebKeySet` or `setJsonWebKeySet` operation, and add its name to `webfinger.jwks.broadcast_keys`.

### Example
```csharp
using System.Collections.Generic;
using System.Threading.Tasks;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Ory.Client.Api;
using Ory.Client.Client;
using Ory.Client.Extensions;
using Ory.Client.Model;

namespace Example
{
    public class DiscoverJsonWebKeysExample
    {
        public static async Task Main()
        {
            var host = Host.CreateDefaultBuilder()
                .ConfigureApi((context, services, options) =>
                {
                    options.AddApiHttpClients();
                })
                .Build();

            var api = host.Services.GetRequiredService<IWellknownApi>();
            var response = await api.DiscoverJsonWebKeysAsync();
            ClientJsonWebKeySet? model = response.Ok();
        }
    }
}
```

### Parameters
This endpoint does not need any parameter.
### Return type

[**ClientJsonWebKeySet**](../models/ClientJsonWebKeySet.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | JSON Web Key Set |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="discoveroidcconfiguration"></a>
# **DiscoverOidcConfiguration**
> Task&lt;IDiscoverOidcConfigurationApiResponse&gt; DiscoverOidcConfigurationAsync(System.Threading.CancellationToken cancellationToken = default)

OpenID Connect Discovery

Returns the OpenID Connect discovery document. It contains the endpoint URLs, the supported grant types, and the supported signing algorithms that a client needs to interact with Ory Hydra. The same document is also served at `/.well-known/oauth-authorization-server` (RFC 8414). Use a certified OpenID Connect client library to consume it: https://openid.net/developers/certified/

### Example
```csharp
using System.Collections.Generic;
using System.Threading.Tasks;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Ory.Client.Api;
using Ory.Client.Client;
using Ory.Client.Extensions;
using Ory.Client.Model;

namespace Example
{
    public class DiscoverOidcConfigurationExample
    {
        public static async Task Main()
        {
            var host = Host.CreateDefaultBuilder()
                .ConfigureApi((context, services, options) =>
                {
                    options.AddApiHttpClients();
                })
                .Build();

            var api = host.Services.GetRequiredService<IWellknownApi>();
            var response = await api.DiscoverOidcConfigurationAsync();
            ClientOidcConfiguration? model = response.Ok();
        }
    }
}
```

### Parameters
This endpoint does not need any parameter.
### Return type

[**ClientOidcConfiguration**](../models/ClientOidcConfiguration.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OpenID Connect Discovery Metadata |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

