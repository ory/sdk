# WellknownApi

All URIs are relative to *https://playground.projects.oryapis.com*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**discoverJsonWebKeys**](WellknownApi.md#discoverjsonwebkeys) | **GET** /.well-known/jwks.json | Discover Well-Known JSON Web Keys |
| [**discoverOidcConfiguration**](WellknownApi.md#discoveroidcconfiguration) | **GET** /.well-known/openid-configuration | OpenID Connect Discovery |



## discoverJsonWebKeys

> JsonWebKeySet discoverJsonWebKeys()

Discover Well-Known JSON Web Keys

This endpoint returns the public JSON Web Keys that verify OpenID Connect ID tokens and OAuth 2.0 JWT access tokens. Use it with client libraries such as [node-jwks-rsa](https://github.com/auth0/node-jwks-rsa). It always includes the key sets &#x60;hydra.openid.id-token&#x60; and &#x60;hydra.jwt.access-token&#x60;, and the key sets listed in the &#x60;webfinger.jwks.broadcast_keys&#x60; configuration value. Each key is reduced to its public part, and symmetric keys are left out. If a listed key set does not exist yet, Ory Hydra generates an RS256 key pair for it.  To publish your own keys, create or import a key set with the &#x60;createJsonWebKeySet&#x60; or &#x60;setJsonWebKeySet&#x60; operation, and add its name to &#x60;webfinger.jwks.broadcast_keys&#x60;.

### Example

```ts
import {
  Configuration,
  WellknownApi,
} from '@ory/client-fetch';
import type { DiscoverJsonWebKeysRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const api = new WellknownApi();

  try {
    const data = await api.discoverJsonWebKeys();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**JsonWebKeySet**](JsonWebKeySet.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | JSON Web Key Set |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## discoverOidcConfiguration

> OidcConfiguration discoverOidcConfiguration()

OpenID Connect Discovery

Returns the OpenID Connect discovery document. It contains the endpoint URLs, the supported grant types, and the supported signing algorithms that a client needs to interact with Ory Hydra. The same document is also served at &#x60;/.well-known/oauth-authorization-server&#x60; (RFC 8414). Use a certified OpenID Connect client library to consume it: https://openid.net/developers/certified/

### Example

```ts
import {
  Configuration,
  WellknownApi,
} from '@ory/client-fetch';
import type { DiscoverOidcConfigurationRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const api = new WellknownApi();

  try {
    const data = await api.discoverOidcConfiguration();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**OidcConfiguration**](OidcConfiguration.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OpenID Connect Discovery Metadata |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

