# ory_client.JwkApi

All URIs are relative to *https://playground.projects.oryapis.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_json_web_key_set**](JwkApi.md#create_json_web_key_set) | **POST** /admin/keys/{set} | Create JSON Web Key
[**delete_json_web_key**](JwkApi.md#delete_json_web_key) | **DELETE** /admin/keys/{set}/{kid} | Delete JSON Web Key
[**delete_json_web_key_set**](JwkApi.md#delete_json_web_key_set) | **DELETE** /admin/keys/{set} | Delete JSON Web Key Set
[**get_json_web_key**](JwkApi.md#get_json_web_key) | **GET** /admin/keys/{set}/{kid} | Get JSON Web Key
[**get_json_web_key_set**](JwkApi.md#get_json_web_key_set) | **GET** /admin/keys/{set} | Retrieve a JSON Web Key Set
[**set_json_web_key**](JwkApi.md#set_json_web_key) | **PUT** /admin/keys/{set}/{kid} | Set JSON Web Key
[**set_json_web_key_set**](JwkApi.md#set_json_web_key_set) | **PUT** /admin/keys/{set} | Create or Replace a JSON Web Key Set


# **create_json_web_key_set**
> JsonWebKeySet create_json_web_key_set(set, create_json_web_key_set)

Create JSON Web Key

This endpoint generates an RSA, ECDSA, or EdDSA key and adds it to a JSON Web Key Set. The `alg` field selects the algorithm. If the specified JSON Web Key Set does not exist, it will be created.

If the set already exists, the newly generated key is added to it and all existing keys are kept. This allows you to rotate keys: tokens signed with an older key in the set remain verifiable. Exception: when Ory Hydra is configured to use a Hardware Security Module (HSM), generating a key replaces the set, which then contains only the new key. To replace a set and all of its keys instead, use the `setJsonWebKeySet` operation (`PUT /admin/keys/{set}`).

The response contains only the generated key, not the whole set. Ory Hydra signs with the newest private key of a set, so a key generated in `hydra.openid.id-token` or `hydra.jwt.access-token` signs new tokens from then on. If the set already holds a key with the requested `kid`, the request fails with `409`.

A JSON Web Key (JWK) is a JSON data structure that represents a cryptographic key, and a JSON Web Key Set is a JSON
data structure that holds several of them. Ory Hydra identifies a key by its set and key ID. It signs OpenID Connect
ID tokens with the key set `hydra.openid.id-token` and JWT access tokens with the key set `hydra.jwt.access-token`,
and you can store your own key sets.

By default, the response includes the private key material of the generated key. In a self-hosted deployment, set
`jwks.admin_api.expose_private_keys` to `false` to return the public key only. Keys stored in a Hardware Security
Module (HSM) are always returned as public keys. The generated key is stored in full either way.

### Example

* Bearer Authentication (oryAccessToken):

```python
import ory_client
from ory_client.models.create_json_web_key_set import CreateJsonWebKeySet
from ory_client.models.json_web_key_set import JsonWebKeySet
from ory_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://playground.projects.oryapis.com
# See configuration.py for a list of all supported configuration parameters.
configuration = ory_client.Configuration(
    host = "https://playground.projects.oryapis.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: oryAccessToken
configuration = ory_client.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with ory_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ory_client.JwkApi(api_client)
    set = 'my-key-set' # str | The ID of the JSON Web Key Set.
    create_json_web_key_set = ory_client.CreateJsonWebKeySet() # CreateJsonWebKeySet | 

    try:
        # Create JSON Web Key
        api_response = api_instance.create_json_web_key_set(set, create_json_web_key_set)
        print("The response of JwkApi->create_json_web_key_set:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling JwkApi->create_json_web_key_set: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **set** | **str**| The ID of the JSON Web Key Set. | 
 **create_json_web_key_set** | [**CreateJsonWebKeySet**](CreateJsonWebKeySet.md)|  | 

### Return type

[**JsonWebKeySet**](JsonWebKeySet.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | JSON Web Key Set |  -  |
**400** | The request is invalid. |  -  |
**409** | The request conflicts with an existing resource. |  -  |
**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_json_web_key**
> delete_json_web_key(set, kid)

Delete JSON Web Key

Use this endpoint to delete a single JSON Web Key.

Deleting a key also deletes the trust relationships of the JWT bearer grant that use it. If you delete the last
private key of `hydra.openid.id-token` or `hydra.jwt.access-token`, Ory Hydra generates a new key pair the next time
it needs one, and tokens signed with the deleted key can no longer be verified. Deleting a key that does not exist
succeeds with `204`.

A JSON Web Key (JWK) is a JSON data structure that represents a cryptographic key, and a JSON Web Key Set is a JSON
data structure that holds several of them. Ory Hydra identifies a key by its set and key ID. It signs OpenID Connect
ID tokens with the key set `hydra.openid.id-token` and JWT access tokens with the key set `hydra.jwt.access-token`,
and you can store your own key sets.

### Example

* Bearer Authentication (oryAccessToken):

```python
import ory_client
from ory_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://playground.projects.oryapis.com
# See configuration.py for a list of all supported configuration parameters.
configuration = ory_client.Configuration(
    host = "https://playground.projects.oryapis.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: oryAccessToken
configuration = ory_client.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with ory_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ory_client.JwkApi(api_client)
    set = 'my-key-set' # str | The ID of the JSON Web Key Set.
    kid = 'b2b6c3f1-6e0a-4c4f-8a43-1f8c2d9e7a15' # str | The key ID (`kid`) of the JSON Web Key.

    try:
        # Delete JSON Web Key
        api_instance.delete_json_web_key(set, kid)
    except Exception as e:
        print("Exception when calling JwkApi->delete_json_web_key: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **set** | **str**| The ID of the JSON Web Key Set. | 
 **kid** | **str**| The key ID (&#x60;kid&#x60;) of the JSON Web Key. | 

### Return type

void (empty response body)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Empty responses are sent when, for example, resources are deleted. The HTTP status code for empty responses is typically 201. |  -  |
**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_json_web_key_set**
> delete_json_web_key_set(set)

Delete JSON Web Key Set

Use this endpoint to delete a complete JSON Web Key Set and all the keys in that set.

Deleting a key set also deletes the trust relationships of the JWT bearer grant whose keys it holds. If you delete
`hydra.openid.id-token` or `hydra.jwt.access-token`, Ory Hydra generates a new key pair the next time it needs one,
and tokens signed with the deleted keys can no longer be verified. Deleting a key set that does not exist succeeds
with `204`.

A JSON Web Key (JWK) is a JSON data structure that represents a cryptographic key, and a JSON Web Key Set is a JSON
data structure that holds several of them. Ory Hydra identifies a key by its set and key ID. It signs OpenID Connect
ID tokens with the key set `hydra.openid.id-token` and JWT access tokens with the key set `hydra.jwt.access-token`,
and you can store your own key sets.

### Example

* Bearer Authentication (oryAccessToken):

```python
import ory_client
from ory_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://playground.projects.oryapis.com
# See configuration.py for a list of all supported configuration parameters.
configuration = ory_client.Configuration(
    host = "https://playground.projects.oryapis.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: oryAccessToken
configuration = ory_client.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with ory_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ory_client.JwkApi(api_client)
    set = 'my-key-set' # str | The ID of the JSON Web Key Set.

    try:
        # Delete JSON Web Key Set
        api_instance.delete_json_web_key_set(set)
    except Exception as e:
        print("Exception when calling JwkApi->delete_json_web_key_set: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **set** | **str**| The ID of the JSON Web Key Set. | 

### Return type

void (empty response body)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Empty responses are sent when, for example, resources are deleted. The HTTP status code for empty responses is typically 201. |  -  |
**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_json_web_key**
> JsonWebKeySet get_json_web_key(set, kid)

Get JSON Web Key

This endpoint returns a JSON Web Key Set that contains only the key with the given key ID (`kid`). If the key has no
public part and private keys are withheld, the set is empty.

By default, the response includes the private key material of the keys that Ory Hydra stores in its database. In a
self-hosted deployment, set `jwks.admin_api.expose_private_keys` to `false` to return public keys only; a key that
has no public part, such as a symmetric key, is then left out of the response. Keys stored in a Hardware Security
Module (HSM) are always returned as public keys.

### Example

* Bearer Authentication (oryAccessToken):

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

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: oryAccessToken
configuration = ory_client.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with ory_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ory_client.JwkApi(api_client)
    set = 'hydra.openid.id-token' # str | The ID of the JSON Web Key Set.
    kid = 'b2b6c3f1-6e0a-4c4f-8a43-1f8c2d9e7a15' # str | The key ID (`kid`) of the JSON Web Key.

    try:
        # Get JSON Web Key
        api_response = api_instance.get_json_web_key(set, kid)
        print("The response of JwkApi->get_json_web_key:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling JwkApi->get_json_web_key: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **set** | **str**| The ID of the JSON Web Key Set. | 
 **kid** | **str**| The key ID (&#x60;kid&#x60;) of the JSON Web Key. | 

### Return type

[**JsonWebKeySet**](JsonWebKeySet.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | JSON Web Key Set |  -  |
**404** | The requested resource does not exist. |  -  |
**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_json_web_key_set**
> JsonWebKeySet get_json_web_key_set(set)

Retrieve a JSON Web Key Set

This endpoint returns a JSON Web Key Set. The keys are listed newest first, and Ory Hydra signs with the newest key
of a set that has a private key.

A JSON Web Key (JWK) is a JSON data structure that represents a cryptographic key, and a JSON Web Key Set is a JSON
data structure that holds several of them. Ory Hydra identifies a key by its set and key ID. It signs OpenID Connect
ID tokens with the key set `hydra.openid.id-token` and JWT access tokens with the key set `hydra.jwt.access-token`,
and you can store your own key sets.

By default, the response includes the private key material of the keys that Ory Hydra stores in its database. In a
self-hosted deployment, set `jwks.admin_api.expose_private_keys` to `false` to return public keys only; a key that
has no public part, such as a symmetric key, is then left out of the response. Keys stored in a Hardware Security
Module (HSM) are always returned as public keys.

### Example

* Bearer Authentication (oryAccessToken):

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

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: oryAccessToken
configuration = ory_client.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with ory_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ory_client.JwkApi(api_client)
    set = 'hydra.openid.id-token' # str | The ID of the JSON Web Key Set.

    try:
        # Retrieve a JSON Web Key Set
        api_response = api_instance.get_json_web_key_set(set)
        print("The response of JwkApi->get_json_web_key_set:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling JwkApi->get_json_web_key_set: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **set** | **str**| The ID of the JSON Web Key Set. | 

### Return type

[**JsonWebKeySet**](JsonWebKeySet.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | JSON Web Key Set |  -  |
**404** | The requested resource does not exist. |  -  |
**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **set_json_web_key**
> JsonWebKey set_json_web_key(set, kid, json_web_key=json_web_key)

Set JSON Web Key

Use this operation to store your own key instead of letting Ory Hydra generate it.

The key is created or updated under the `{kid}` path parameter. If the request body carries a `kid`, it must equal the path parameter, or the request is rejected with `400`. A body without a `kid` takes the path parameter as its `kid`.

A JSON Web Key (JWK) is a JSON data structure that represents a cryptographic key, and a JSON Web Key Set is a JSON
data structure that holds several of them. Ory Hydra identifies a key by its set and key ID. It signs OpenID Connect
ID tokens with the key set `hydra.openid.id-token` and JWT access tokens with the key set `hydra.jwt.access-token`,
and you can store your own key sets.

The response echoes the key as it was stored, including any private key material the request carried. `jwks.admin_api.expose_private_keys` governs what a read discloses and does not apply here, because this response returns only what the request already contained.

While that setting is disabled, writing a public key over the last private key of a set is rejected with `400`, because reading the set returns public keys only and writing that response back would discard the key it signs with.

### Example

* Bearer Authentication (oryAccessToken):

```python
import ory_client
from ory_client.models.json_web_key import JsonWebKey
from ory_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://playground.projects.oryapis.com
# See configuration.py for a list of all supported configuration parameters.
configuration = ory_client.Configuration(
    host = "https://playground.projects.oryapis.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: oryAccessToken
configuration = ory_client.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with ory_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ory_client.JwkApi(api_client)
    set = 'hydra.openid.id-token' # str | The ID of the JSON Web Key Set.
    kid = 'b2b6c3f1-6e0a-4c4f-8a43-1f8c2d9e7a15' # str | The key ID (`kid`) of the JSON Web Key.
    json_web_key = ory_client.JsonWebKey() # JsonWebKey |  (optional)

    try:
        # Set JSON Web Key
        api_response = api_instance.set_json_web_key(set, kid, json_web_key=json_web_key)
        print("The response of JwkApi->set_json_web_key:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling JwkApi->set_json_web_key: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **set** | **str**| The ID of the JSON Web Key Set. | 
 **kid** | **str**| The key ID (&#x60;kid&#x60;) of the JSON Web Key. | 
 **json_web_key** | [**JsonWebKey**](JsonWebKey.md)|  | [optional] 

### Return type

[**JsonWebKey**](JsonWebKey.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | The request is invalid. |  -  |
**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **set_json_web_key_set**
> JsonWebKeySet set_json_web_key_set(set, json_web_key_set=json_web_key_set)

Create or Replace a JSON Web Key Set

Use this operation to store your own keys instead of letting Ory Hydra generate them.

This operation replaces the entire JSON Web Key Set: keys that exist in the set but are not part of the request body are deleted. To add a newly generated key to the set while keeping the existing keys, use the `createJsonWebKeySet` operation (`POST /admin/keys/{set}`). The keys in the request must have distinct key IDs; otherwise, the request fails with `409`.

Removing a key from a set also deletes the trust relationships of the JWT bearer grant that use the key.

A JSON Web Key (JWK) is a JSON data structure that represents a cryptographic key, and a JSON Web Key Set is a JSON
data structure that holds several of them. Ory Hydra identifies a key by its set and key ID. It signs OpenID Connect
ID tokens with the key set `hydra.openid.id-token` and JWT access tokens with the key set `hydra.jwt.access-token`,
and you can store your own key sets.

The response echoes the key set as it was stored, including any private key material the request carried. `jwks.admin_api.expose_private_keys` governs what a read discloses and does not apply here, because this response returns only what the request already contained.

While that setting is disabled, a request that would leave the key set without a private key is rejected with `400`. Reading a key set returns public keys only, so writing that response back would discard the private keys the set signs with. Retiring one key to its public half stays possible as long as the set keeps another private key, and a key set is removed with the `deleteJsonWebKeySet` operation.

### Example

* Bearer Authentication (oryAccessToken):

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

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: oryAccessToken
configuration = ory_client.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with ory_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ory_client.JwkApi(api_client)
    set = 'my-key-set' # str | The ID of the JSON Web Key Set.
    json_web_key_set = ory_client.JsonWebKeySet() # JsonWebKeySet |  (optional)

    try:
        # Create or Replace a JSON Web Key Set
        api_response = api_instance.set_json_web_key_set(set, json_web_key_set=json_web_key_set)
        print("The response of JwkApi->set_json_web_key_set:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling JwkApi->set_json_web_key_set: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **set** | **str**| The ID of the JSON Web Key Set. | 
 **json_web_key_set** | [**JsonWebKeySet**](JsonWebKeySet.md)|  | [optional] 

### Return type

[**JsonWebKeySet**](JsonWebKeySet.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | JSON Web Key Set |  -  |
**400** | The request is invalid. |  -  |
**409** | The request conflicts with an existing resource. |  -  |
**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

