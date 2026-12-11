# Ory.Client.Api.JwkApi

All URIs are relative to *https://playground.projects.oryapis.com*

| Method | HTTP request | Description |
|--------|--------------|-------------|
| [**CreateJsonWebKeySet**](JwkApi.md#createjsonwebkeyset) | **POST** /admin/keys/{set} | Create JSON Web Key |
| [**DeleteJsonWebKey**](JwkApi.md#deletejsonwebkey) | **DELETE** /admin/keys/{set}/{kid} | Delete JSON Web Key |
| [**DeleteJsonWebKeySet**](JwkApi.md#deletejsonwebkeyset) | **DELETE** /admin/keys/{set} | Delete JSON Web Key Set |
| [**GetJsonWebKey**](JwkApi.md#getjsonwebkey) | **GET** /admin/keys/{set}/{kid} | Get JSON Web Key |
| [**GetJsonWebKeySet**](JwkApi.md#getjsonwebkeyset) | **GET** /admin/keys/{set} | Retrieve a JSON Web Key Set |
| [**SetJsonWebKey**](JwkApi.md#setjsonwebkey) | **PUT** /admin/keys/{set}/{kid} | Set JSON Web Key |
| [**SetJsonWebKeySet**](JwkApi.md#setjsonwebkeyset) | **PUT** /admin/keys/{set} | Create or Replace a JSON Web Key Set |

<a id="createjsonwebkeyset"></a>
# **CreateJsonWebKeySet**
> Task&lt;ICreateJsonWebKeySetApiResponse&gt; CreateJsonWebKeySetAsync(string set, ClientCreateJsonWebKeySet clientCreateJsonWebKeySet, System.Threading.CancellationToken cancellationToken = default)

Create JSON Web Key

This endpoint generates an RSA, ECDSA, or EdDSA key and adds it to a JSON Web Key Set. The `alg` field selects the algorithm. If the specified JSON Web Key Set does not exist, it will be created.  If the set already exists, the newly generated key is added to it and all existing keys are kept. This allows you to rotate keys: tokens signed with an older key in the set remain verifiable. Exception: when Ory Hydra is configured to use a Hardware Security Module (HSM), generating a key replaces the set, which then contains only the new key. To replace a set and all of its keys instead, use the `setJsonWebKeySet` operation (`PUT /admin/keys/{set}`).  The response contains only the generated key, not the whole set. Ory Hydra signs with the newest private key of a set, so a key generated in `hydra.openid.id-token` or `hydra.jwt.access-token` signs new tokens from then on. If the set already holds a key with the requested `kid`, the request fails with `409`.  A JSON Web Key (JWK) is a JSON data structure that represents a cryptographic key, and a JSON Web Key Set is a JSON data structure that holds several of them. Ory Hydra identifies a key by its set and key ID. It signs OpenID Connect ID tokens with the key set `hydra.openid.id-token` and JWT access tokens with the key set `hydra.jwt.access-token`, and you can store your own key sets.  By default, the response includes the private key material of the generated key. In a self-hosted deployment, set `jwks.admin_api.expose_private_keys` to `false` to return the public key only. Keys stored in a Hardware Security Module (HSM) are always returned as public keys. The generated key is stored in full either way.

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
    public class CreateJsonWebKeySetExample
    {
        public static async Task Main()
        {
            var host = Host.CreateDefaultBuilder()
                .ConfigureApi((context, services, options) =>
                {
                    // Available token types are ApiKeyToken, BasicToken, BearerToken, HttpSigningToken, and OAuthToken.
                    options.AddTokens(new BearerToken("<your token>"));
                    options.AddApiHttpClients();
                })
                .Build();

            var api = host.Services.GetRequiredService<IJwkApi>();
            string set = default!; // The ID of the JSON Web Key Set.
            ClientCreateJsonWebKeySet clientCreateJsonWebKeySet = default!; // 
            var response = await api.CreateJsonWebKeySetAsync(set, clientCreateJsonWebKeySet);
            ClientJsonWebKeySet? model = response.Created();
        }
    }
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **set** | **string** | The ID of the JSON Web Key Set. |  |
| **clientCreateJsonWebKeySet** | [**ClientCreateJsonWebKeySet**](../models/ClientCreateJsonWebKeySet.md) |  |  |

### Return type

[**ClientJsonWebKeySet**](../models/ClientJsonWebKeySet.md)

### Authorization

[oryAccessToken](../../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | JSON Web Key Set |  -  |
| **400** | The request is invalid. |  -  |
| **409** | The request conflicts with an existing resource. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="deletejsonwebkey"></a>
# **DeleteJsonWebKey**
> Task&lt;IDeleteJsonWebKeyApiResponse&gt; DeleteJsonWebKeyAsync(string set, string kid, System.Threading.CancellationToken cancellationToken = default)

Delete JSON Web Key

Use this endpoint to delete a single JSON Web Key.  Deleting a key also deletes the trust relationships of the JWT bearer grant that use it. If you delete the last private key of `hydra.openid.id-token` or `hydra.jwt.access-token`, Ory Hydra generates a new key pair the next time it needs one, and tokens signed with the deleted key can no longer be verified. Deleting a key that does not exist succeeds with `204`.  A JSON Web Key (JWK) is a JSON data structure that represents a cryptographic key, and a JSON Web Key Set is a JSON data structure that holds several of them. Ory Hydra identifies a key by its set and key ID. It signs OpenID Connect ID tokens with the key set `hydra.openid.id-token` and JWT access tokens with the key set `hydra.jwt.access-token`, and you can store your own key sets.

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
    public class DeleteJsonWebKeyExample
    {
        public static async Task Main()
        {
            var host = Host.CreateDefaultBuilder()
                .ConfigureApi((context, services, options) =>
                {
                    // Available token types are ApiKeyToken, BasicToken, BearerToken, HttpSigningToken, and OAuthToken.
                    options.AddTokens(new BearerToken("<your token>"));
                    options.AddApiHttpClients();
                })
                .Build();

            var api = host.Services.GetRequiredService<IJwkApi>();
            string set = default!; // The ID of the JSON Web Key Set.
            string kid = default!; // The key ID (`kid`) of the JSON Web Key.
            await api.DeleteJsonWebKeyAsync(set, kid);
        }
    }
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **set** | **string** | The ID of the JSON Web Key Set. |  |
| **kid** | **string** | The key ID (&#x60;kid&#x60;) of the JSON Web Key. |  |

### Return type

void (empty response body)

### Authorization

[oryAccessToken](../../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | Empty responses are sent when, for example, resources are deleted. The HTTP status code for empty responses is typically 201. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="deletejsonwebkeyset"></a>
# **DeleteJsonWebKeySet**
> Task&lt;IDeleteJsonWebKeySetApiResponse&gt; DeleteJsonWebKeySetAsync(string set, System.Threading.CancellationToken cancellationToken = default)

Delete JSON Web Key Set

Use this endpoint to delete a complete JSON Web Key Set and all the keys in that set.  Deleting a key set also deletes the trust relationships of the JWT bearer grant whose keys it holds. If you delete `hydra.openid.id-token` or `hydra.jwt.access-token`, Ory Hydra generates a new key pair the next time it needs one, and tokens signed with the deleted keys can no longer be verified. Deleting a key set that does not exist succeeds with `204`.  A JSON Web Key (JWK) is a JSON data structure that represents a cryptographic key, and a JSON Web Key Set is a JSON data structure that holds several of them. Ory Hydra identifies a key by its set and key ID. It signs OpenID Connect ID tokens with the key set `hydra.openid.id-token` and JWT access tokens with the key set `hydra.jwt.access-token`, and you can store your own key sets.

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
    public class DeleteJsonWebKeySetExample
    {
        public static async Task Main()
        {
            var host = Host.CreateDefaultBuilder()
                .ConfigureApi((context, services, options) =>
                {
                    // Available token types are ApiKeyToken, BasicToken, BearerToken, HttpSigningToken, and OAuthToken.
                    options.AddTokens(new BearerToken("<your token>"));
                    options.AddApiHttpClients();
                })
                .Build();

            var api = host.Services.GetRequiredService<IJwkApi>();
            string set = default!; // The ID of the JSON Web Key Set.
            await api.DeleteJsonWebKeySetAsync(set);
        }
    }
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **set** | **string** | The ID of the JSON Web Key Set. |  |

### Return type

void (empty response body)

### Authorization

[oryAccessToken](../../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | Empty responses are sent when, for example, resources are deleted. The HTTP status code for empty responses is typically 201. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="getjsonwebkey"></a>
# **GetJsonWebKey**
> Task&lt;IGetJsonWebKeyApiResponse&gt; GetJsonWebKeyAsync(string set, string kid, System.Threading.CancellationToken cancellationToken = default)

Get JSON Web Key

This endpoint returns a JSON Web Key Set that contains only the key with the given key ID (`kid`). If the key has no public part and private keys are withheld, the set is empty.  By default, the response includes the private key material of the keys that Ory Hydra stores in its database. In a self-hosted deployment, set `jwks.admin_api.expose_private_keys` to `false` to return public keys only; a key that has no public part, such as a symmetric key, is then left out of the response. Keys stored in a Hardware Security Module (HSM) are always returned as public keys.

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
    public class GetJsonWebKeyExample
    {
        public static async Task Main()
        {
            var host = Host.CreateDefaultBuilder()
                .ConfigureApi((context, services, options) =>
                {
                    // Available token types are ApiKeyToken, BasicToken, BearerToken, HttpSigningToken, and OAuthToken.
                    options.AddTokens(new BearerToken("<your token>"));
                    options.AddApiHttpClients();
                })
                .Build();

            var api = host.Services.GetRequiredService<IJwkApi>();
            string set = default!; // The ID of the JSON Web Key Set.
            string kid = default!; // The key ID (`kid`) of the JSON Web Key.
            var response = await api.GetJsonWebKeyAsync(set, kid);
            ClientJsonWebKeySet? model = response.Ok();
        }
    }
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **set** | **string** | The ID of the JSON Web Key Set. |  |
| **kid** | **string** | The key ID (&#x60;kid&#x60;) of the JSON Web Key. |  |

### Return type

[**ClientJsonWebKeySet**](../models/ClientJsonWebKeySet.md)

### Authorization

[oryAccessToken](../../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | JSON Web Key Set |  -  |
| **404** | The requested resource does not exist. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="getjsonwebkeyset"></a>
# **GetJsonWebKeySet**
> Task&lt;IGetJsonWebKeySetApiResponse&gt; GetJsonWebKeySetAsync(string set, System.Threading.CancellationToken cancellationToken = default)

Retrieve a JSON Web Key Set

This endpoint returns a JSON Web Key Set. The keys are listed newest first, and Ory Hydra signs with the newest key of a set that has a private key.  A JSON Web Key (JWK) is a JSON data structure that represents a cryptographic key, and a JSON Web Key Set is a JSON data structure that holds several of them. Ory Hydra identifies a key by its set and key ID. It signs OpenID Connect ID tokens with the key set `hydra.openid.id-token` and JWT access tokens with the key set `hydra.jwt.access-token`, and you can store your own key sets.  By default, the response includes the private key material of the keys that Ory Hydra stores in its database. In a self-hosted deployment, set `jwks.admin_api.expose_private_keys` to `false` to return public keys only; a key that has no public part, such as a symmetric key, is then left out of the response. Keys stored in a Hardware Security Module (HSM) are always returned as public keys.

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
    public class GetJsonWebKeySetExample
    {
        public static async Task Main()
        {
            var host = Host.CreateDefaultBuilder()
                .ConfigureApi((context, services, options) =>
                {
                    // Available token types are ApiKeyToken, BasicToken, BearerToken, HttpSigningToken, and OAuthToken.
                    options.AddTokens(new BearerToken("<your token>"));
                    options.AddApiHttpClients();
                })
                .Build();

            var api = host.Services.GetRequiredService<IJwkApi>();
            string set = default!; // The ID of the JSON Web Key Set.
            var response = await api.GetJsonWebKeySetAsync(set);
            ClientJsonWebKeySet? model = response.Ok();
        }
    }
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **set** | **string** | The ID of the JSON Web Key Set. |  |

### Return type

[**ClientJsonWebKeySet**](../models/ClientJsonWebKeySet.md)

### Authorization

[oryAccessToken](../../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | JSON Web Key Set |  -  |
| **404** | The requested resource does not exist. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="setjsonwebkey"></a>
# **SetJsonWebKey**
> Task&lt;ISetJsonWebKeyApiResponse&gt; SetJsonWebKeyAsync(string set, string kid, Option<ClientJsonWebKey> clientJsonWebKey = default, System.Threading.CancellationToken cancellationToken = default)

Set JSON Web Key

Use this operation to store your own key instead of letting Ory Hydra generate it.  The key is created or updated under the `{kid}` path parameter. If the request body carries a `kid`, it must equal the path parameter, or the request is rejected with `400`. A body without a `kid` takes the path parameter as its `kid`.  A JSON Web Key (JWK) is a JSON data structure that represents a cryptographic key, and a JSON Web Key Set is a JSON data structure that holds several of them. Ory Hydra identifies a key by its set and key ID. It signs OpenID Connect ID tokens with the key set `hydra.openid.id-token` and JWT access tokens with the key set `hydra.jwt.access-token`, and you can store your own key sets.  The response echoes the key as it was stored, including any private key material the request carried. `jwks.admin_api.expose_private_keys` governs what a read discloses and does not apply here, because this response returns only what the request already contained.  While that setting is disabled, writing a public key over the last private key of a set is rejected with `400`, because reading the set returns public keys only and writing that response back would discard the key it signs with.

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
    public class SetJsonWebKeyExample
    {
        public static async Task Main()
        {
            var host = Host.CreateDefaultBuilder()
                .ConfigureApi((context, services, options) =>
                {
                    // Available token types are ApiKeyToken, BasicToken, BearerToken, HttpSigningToken, and OAuthToken.
                    options.AddTokens(new BearerToken("<your token>"));
                    options.AddApiHttpClients();
                })
                .Build();

            var api = host.Services.GetRequiredService<IJwkApi>();
            string set = default!; // The ID of the JSON Web Key Set.
            string kid = default!; // The key ID (`kid`) of the JSON Web Key.
            Option<ClientJsonWebKey> clientJsonWebKey = default!; //  (optional)
            var response = await api.SetJsonWebKeyAsync(set, kid, clientJsonWebKey);
            ClientJsonWebKey? model = response.Ok();
        }
    }
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **set** | **string** | The ID of the JSON Web Key Set. |  |
| **kid** | **string** | The key ID (&#x60;kid&#x60;) of the JSON Web Key. |  |
| **clientJsonWebKey** | [**ClientJsonWebKey**](../models/ClientJsonWebKey.md) |  | [optional]  |

### Return type

[**ClientJsonWebKey**](../models/ClientJsonWebKey.md)

### Authorization

[oryAccessToken](../../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | The request is invalid. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="setjsonwebkeyset"></a>
# **SetJsonWebKeySet**
> Task&lt;ISetJsonWebKeySetApiResponse&gt; SetJsonWebKeySetAsync(string set, Option<ClientJsonWebKeySet> clientJsonWebKeySet = default, System.Threading.CancellationToken cancellationToken = default)

Create or Replace a JSON Web Key Set

Use this operation to store your own keys instead of letting Ory Hydra generate them.  This operation replaces the entire JSON Web Key Set: keys that exist in the set but are not part of the request body are deleted. To add a newly generated key to the set while keeping the existing keys, use the `createJsonWebKeySet` operation (`POST /admin/keys/{set}`). The keys in the request must have distinct key IDs; otherwise, the request fails with `409`.  Removing a key from a set also deletes the trust relationships of the JWT bearer grant that use the key.  A JSON Web Key (JWK) is a JSON data structure that represents a cryptographic key, and a JSON Web Key Set is a JSON data structure that holds several of them. Ory Hydra identifies a key by its set and key ID. It signs OpenID Connect ID tokens with the key set `hydra.openid.id-token` and JWT access tokens with the key set `hydra.jwt.access-token`, and you can store your own key sets.  The response echoes the key set as it was stored, including any private key material the request carried. `jwks.admin_api.expose_private_keys` governs what a read discloses and does not apply here, because this response returns only what the request already contained.  While that setting is disabled, a request that would leave the key set without a private key is rejected with `400`. Reading a key set returns public keys only, so writing that response back would discard the private keys the set signs with. Retiring one key to its public half stays possible as long as the set keeps another private key, and a key set is removed with the `deleteJsonWebKeySet` operation.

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
    public class SetJsonWebKeySetExample
    {
        public static async Task Main()
        {
            var host = Host.CreateDefaultBuilder()
                .ConfigureApi((context, services, options) =>
                {
                    // Available token types are ApiKeyToken, BasicToken, BearerToken, HttpSigningToken, and OAuthToken.
                    options.AddTokens(new BearerToken("<your token>"));
                    options.AddApiHttpClients();
                })
                .Build();

            var api = host.Services.GetRequiredService<IJwkApi>();
            string set = default!; // The ID of the JSON Web Key Set.
            Option<ClientJsonWebKeySet> clientJsonWebKeySet = default!; //  (optional)
            var response = await api.SetJsonWebKeySetAsync(set, clientJsonWebKeySet);
            ClientJsonWebKeySet? model = response.Ok();
        }
    }
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **set** | **string** | The ID of the JSON Web Key Set. |  |
| **clientJsonWebKeySet** | [**ClientJsonWebKeySet**](../models/ClientJsonWebKeySet.md) |  | [optional]  |

### Return type

[**ClientJsonWebKeySet**](../models/ClientJsonWebKeySet.md)

### Authorization

[oryAccessToken](../../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | JSON Web Key Set |  -  |
| **400** | The request is invalid. |  -  |
| **409** | The request conflicts with an existing resource. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

