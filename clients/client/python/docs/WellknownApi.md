# ory_client.WellknownApi

All URIs are relative to *https://playground.projects.oryapis.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**discover_json_web_keys**](WellknownApi.md#discover_json_web_keys) | **GET** /.well-known/jwks.json | Discover Well-Known JSON Web Keys
[**discover_oidc_configuration**](WellknownApi.md#discover_oidc_configuration) | **GET** /.well-known/openid-configuration | OpenID Connect Discovery


# **discover_json_web_keys**
> JsonWebKeySet discover_json_web_keys()

Discover Well-Known JSON Web Keys

This endpoint returns the public JSON Web Keys that verify OpenID Connect ID tokens and OAuth 2.0 JWT access
tokens. Use it with client libraries such as [node-jwks-rsa](https://github.com/auth0/node-jwks-rsa). It always
includes the key sets `hydra.openid.id-token` and `hydra.jwt.access-token`, and the key sets listed in the
`webfinger.jwks.broadcast_keys` configuration value. Each key is reduced to its public part, and symmetric keys are
left out. If a listed key set does not exist yet, Ory Hydra generates an RS256 key pair for it.

To publish your own keys, create or import a key set with the `createJsonWebKeySet` or `setJsonWebKeySet`
operation, and add its name to `webfinger.jwks.broadcast_keys`.

### Example


```python
import ory_client
from ory_client.models.json_web_key_set import JsonWebKeySet
from ory_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://playground.projects.oryapis.com
# See configuration.py for a list of all supported configuration parameters.
configuration = ory_client.Configuration(
    host = "https://playground.projects.oryapis.com"
)


# Enter a context with an instance of the API client
with ory_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ory_client.WellknownApi(api_client)

    try:
        # Discover Well-Known JSON Web Keys
        api_response = api_instance.discover_json_web_keys()
        print("The response of WellknownApi->discover_json_web_keys:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WellknownApi->discover_json_web_keys: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**JsonWebKeySet**](JsonWebKeySet.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | JSON Web Key Set |  -  |
**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **discover_oidc_configuration**
> OidcConfiguration discover_oidc_configuration()

OpenID Connect Discovery

Returns the OpenID Connect discovery document. It contains the endpoint URLs, the supported grant types, and the
supported signing algorithms that a client needs to interact with Ory Hydra. The same document is also served at
`/.well-known/oauth-authorization-server` (RFC 8414). Use a certified OpenID Connect client library to consume it:
https://openid.net/developers/certified/

### Example


```python
import ory_client
from ory_client.models.oidc_configuration import OidcConfiguration
from ory_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://playground.projects.oryapis.com
# See configuration.py for a list of all supported configuration parameters.
configuration = ory_client.Configuration(
    host = "https://playground.projects.oryapis.com"
)


# Enter a context with an instance of the API client
with ory_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ory_client.WellknownApi(api_client)

    try:
        # OpenID Connect Discovery
        api_response = api_instance.discover_oidc_configuration()
        print("The response of WellknownApi->discover_oidc_configuration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WellknownApi->discover_oidc_configuration: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**OidcConfiguration**](OidcConfiguration.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OpenID Connect Discovery Metadata |  -  |
**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

