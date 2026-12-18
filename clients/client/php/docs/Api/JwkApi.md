# Ory\Client\JwkApi



All URIs are relative to https://playground.projects.oryapis.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**createJsonWebKeySet()**](JwkApi.md#createJsonWebKeySet) | **POST** /admin/keys/{set} | Create JSON Web Key |
| [**deleteJsonWebKey()**](JwkApi.md#deleteJsonWebKey) | **DELETE** /admin/keys/{set}/{kid} | Delete JSON Web Key |
| [**deleteJsonWebKeySet()**](JwkApi.md#deleteJsonWebKeySet) | **DELETE** /admin/keys/{set} | Delete JSON Web Key Set |
| [**getJsonWebKey()**](JwkApi.md#getJsonWebKey) | **GET** /admin/keys/{set}/{kid} | Get JSON Web Key |
| [**getJsonWebKeySet()**](JwkApi.md#getJsonWebKeySet) | **GET** /admin/keys/{set} | Retrieve a JSON Web Key Set |
| [**setJsonWebKey()**](JwkApi.md#setJsonWebKey) | **PUT** /admin/keys/{set}/{kid} | Set JSON Web Key |
| [**setJsonWebKeySet()**](JwkApi.md#setJsonWebKeySet) | **PUT** /admin/keys/{set} | Create or Replace a JSON Web Key Set |


## `createJsonWebKeySet()`

```php
createJsonWebKeySet($set, $createJsonWebKeySet): \Ory\Client\Model\JsonWebKeySet
```

Create JSON Web Key

This endpoint generates an RSA, ECDSA, EdDSA, or ML-DSA key and adds it to a JSON Web Key Set. The `alg` field selects the algorithm. If the specified JSON Web Key Set does not exist, it will be created.  If the set already exists, the newly generated key is added to it and all existing keys are kept. This allows you to rotate keys: tokens signed with an older key in the set remain verifiable. Exception: when Ory Hydra is configured to use a Hardware Security Module (HSM), generating a key replaces the set, which then contains only the new key. To replace a set and all of its keys instead, use the `setJsonWebKeySet` operation (`PUT /admin/keys/{set}`).  The response contains only the generated key, not the whole set. Ory Hydra signs with the newest private key of a set, so a key generated in `hydra.openid.id-token` or `hydra.jwt.access-token` signs new tokens from then on. If the set already holds a key with the requested `kid`, the request fails with `409`.  A JSON Web Key (JWK) is a JSON data structure that represents a cryptographic key, and a JSON Web Key Set is a JSON data structure that holds several of them. Ory Hydra identifies a key by its set and key ID. It signs OpenID Connect ID tokens with the key set `hydra.openid.id-token` and JWT access tokens with the key set `hydra.jwt.access-token`, and you can store your own key sets.  By default, the response includes the private key material of the generated key. In a self-hosted deployment, set `jwks.admin_api.expose_private_keys` to `false` to return the public key only. Keys stored in a Hardware Security Module (HSM) are always returned as public keys. The generated key is stored in full either way.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: oryAccessToken
$config = Ory\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Ory\Client\Api\JwkApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$set = my-key-set; // string | The ID of the JSON Web Key Set.
$createJsonWebKeySet = new \Ory\Client\Model\CreateJsonWebKeySet(); // \Ory\Client\Model\CreateJsonWebKeySet

try {
    $result = $apiInstance->createJsonWebKeySet($set, $createJsonWebKeySet);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling JwkApi->createJsonWebKeySet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **set** | **string**| The ID of the JSON Web Key Set. | |
| **createJsonWebKeySet** | [**\Ory\Client\Model\CreateJsonWebKeySet**](../Model/CreateJsonWebKeySet.md)|  | |

### Return type

[**\Ory\Client\Model\JsonWebKeySet**](../Model/JsonWebKeySet.md)

### Authorization

[oryAccessToken](../../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteJsonWebKey()`

```php
deleteJsonWebKey($set, $kid)
```

Delete JSON Web Key

Use this endpoint to delete a single JSON Web Key.  Deleting a key also deletes the trust relationships of the JWT bearer grant that use it. If you delete the last private key of `hydra.openid.id-token` or `hydra.jwt.access-token`, Ory Hydra generates a new key pair the next time it needs one, and tokens signed with the deleted key can no longer be verified. Deleting a key that does not exist succeeds with `204`.  A JSON Web Key (JWK) is a JSON data structure that represents a cryptographic key, and a JSON Web Key Set is a JSON data structure that holds several of them. Ory Hydra identifies a key by its set and key ID. It signs OpenID Connect ID tokens with the key set `hydra.openid.id-token` and JWT access tokens with the key set `hydra.jwt.access-token`, and you can store your own key sets.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: oryAccessToken
$config = Ory\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Ory\Client\Api\JwkApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$set = my-key-set; // string | The ID of the JSON Web Key Set.
$kid = b2b6c3f1-6e0a-4c4f-8a43-1f8c2d9e7a15; // string | The key ID (`kid`) of the JSON Web Key.

try {
    $apiInstance->deleteJsonWebKey($set, $kid);
} catch (Exception $e) {
    echo 'Exception when calling JwkApi->deleteJsonWebKey: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **set** | **string**| The ID of the JSON Web Key Set. | |
| **kid** | **string**| The key ID (&#x60;kid&#x60;) of the JSON Web Key. | |

### Return type

void (empty response body)

### Authorization

[oryAccessToken](../../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteJsonWebKeySet()`

```php
deleteJsonWebKeySet($set)
```

Delete JSON Web Key Set

Use this endpoint to delete a complete JSON Web Key Set and all the keys in that set.  Deleting a key set also deletes the trust relationships of the JWT bearer grant whose keys it holds. If you delete `hydra.openid.id-token` or `hydra.jwt.access-token`, Ory Hydra generates a new key pair the next time it needs one, and tokens signed with the deleted keys can no longer be verified. Deleting a key set that does not exist succeeds with `204`.  A JSON Web Key (JWK) is a JSON data structure that represents a cryptographic key, and a JSON Web Key Set is a JSON data structure that holds several of them. Ory Hydra identifies a key by its set and key ID. It signs OpenID Connect ID tokens with the key set `hydra.openid.id-token` and JWT access tokens with the key set `hydra.jwt.access-token`, and you can store your own key sets.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: oryAccessToken
$config = Ory\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Ory\Client\Api\JwkApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$set = my-key-set; // string | The ID of the JSON Web Key Set.

try {
    $apiInstance->deleteJsonWebKeySet($set);
} catch (Exception $e) {
    echo 'Exception when calling JwkApi->deleteJsonWebKeySet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **set** | **string**| The ID of the JSON Web Key Set. | |

### Return type

void (empty response body)

### Authorization

[oryAccessToken](../../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getJsonWebKey()`

```php
getJsonWebKey($set, $kid): \Ory\Client\Model\JsonWebKeySet
```

Get JSON Web Key

This endpoint returns a JSON Web Key Set that contains only the key with the given key ID (`kid`). If the key has no public part and private keys are withheld, the set is empty.  By default, the response includes the private key material of the keys that Ory Hydra stores in its database. In a self-hosted deployment, set `jwks.admin_api.expose_private_keys` to `false` to return public keys only; a key that has no public part, such as a symmetric key, is then left out of the response. Keys stored in a Hardware Security Module (HSM) are always returned as public keys.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: oryAccessToken
$config = Ory\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Ory\Client\Api\JwkApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$set = hydra.openid.id-token; // string | The ID of the JSON Web Key Set.
$kid = b2b6c3f1-6e0a-4c4f-8a43-1f8c2d9e7a15; // string | The key ID (`kid`) of the JSON Web Key.

try {
    $result = $apiInstance->getJsonWebKey($set, $kid);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling JwkApi->getJsonWebKey: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **set** | **string**| The ID of the JSON Web Key Set. | |
| **kid** | **string**| The key ID (&#x60;kid&#x60;) of the JSON Web Key. | |

### Return type

[**\Ory\Client\Model\JsonWebKeySet**](../Model/JsonWebKeySet.md)

### Authorization

[oryAccessToken](../../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getJsonWebKeySet()`

```php
getJsonWebKeySet($set): \Ory\Client\Model\JsonWebKeySet
```

Retrieve a JSON Web Key Set

This endpoint returns a JSON Web Key Set. The keys are listed newest first, and Ory Hydra signs with the newest key of a set that has a private key.  A JSON Web Key (JWK) is a JSON data structure that represents a cryptographic key, and a JSON Web Key Set is a JSON data structure that holds several of them. Ory Hydra identifies a key by its set and key ID. It signs OpenID Connect ID tokens with the key set `hydra.openid.id-token` and JWT access tokens with the key set `hydra.jwt.access-token`, and you can store your own key sets.  By default, the response includes the private key material of the keys that Ory Hydra stores in its database. In a self-hosted deployment, set `jwks.admin_api.expose_private_keys` to `false` to return public keys only; a key that has no public part, such as a symmetric key, is then left out of the response. Keys stored in a Hardware Security Module (HSM) are always returned as public keys.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: oryAccessToken
$config = Ory\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Ory\Client\Api\JwkApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$set = hydra.openid.id-token; // string | The ID of the JSON Web Key Set.

try {
    $result = $apiInstance->getJsonWebKeySet($set);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling JwkApi->getJsonWebKeySet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **set** | **string**| The ID of the JSON Web Key Set. | |

### Return type

[**\Ory\Client\Model\JsonWebKeySet**](../Model/JsonWebKeySet.md)

### Authorization

[oryAccessToken](../../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `setJsonWebKey()`

```php
setJsonWebKey($set, $kid, $jsonWebKey): \Ory\Client\Model\JsonWebKey
```

Set JSON Web Key

Use this operation to store your own key instead of letting Ory Hydra generate it.  The key is created or updated under the `{kid}` path parameter. If the request body carries a `kid`, it must equal the path parameter, or the request is rejected with `400`. A body without a `kid` takes the path parameter as its `kid`.  A JSON Web Key (JWK) is a JSON data structure that represents a cryptographic key, and a JSON Web Key Set is a JSON data structure that holds several of them. Ory Hydra identifies a key by its set and key ID. It signs OpenID Connect ID tokens with the key set `hydra.openid.id-token` and JWT access tokens with the key set `hydra.jwt.access-token`, and you can store your own key sets.  The response echoes the key as it was stored, including any private key material the request carried. `jwks.admin_api.expose_private_keys` governs what a read discloses and does not apply here, because this response returns only what the request already contained.  While that setting is disabled, writing a public key over the last private key of a set is rejected with `400`, because reading the set returns public keys only and writing that response back would discard the key it signs with.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: oryAccessToken
$config = Ory\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Ory\Client\Api\JwkApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$set = hydra.openid.id-token; // string | The ID of the JSON Web Key Set.
$kid = b2b6c3f1-6e0a-4c4f-8a43-1f8c2d9e7a15; // string | The key ID (`kid`) of the JSON Web Key.
$jsonWebKey = new \Ory\Client\Model\JsonWebKey(); // \Ory\Client\Model\JsonWebKey

try {
    $result = $apiInstance->setJsonWebKey($set, $kid, $jsonWebKey);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling JwkApi->setJsonWebKey: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **set** | **string**| The ID of the JSON Web Key Set. | |
| **kid** | **string**| The key ID (&#x60;kid&#x60;) of the JSON Web Key. | |
| **jsonWebKey** | [**\Ory\Client\Model\JsonWebKey**](../Model/JsonWebKey.md)|  | [optional] |

### Return type

[**\Ory\Client\Model\JsonWebKey**](../Model/JsonWebKey.md)

### Authorization

[oryAccessToken](../../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `setJsonWebKeySet()`

```php
setJsonWebKeySet($set, $jsonWebKeySet): \Ory\Client\Model\JsonWebKeySet
```

Create or Replace a JSON Web Key Set

Use this operation to store your own keys instead of letting Ory Hydra generate them.  This operation replaces the entire JSON Web Key Set: keys that exist in the set but are not part of the request body are deleted. To add a newly generated key to the set while keeping the existing keys, use the `createJsonWebKeySet` operation (`POST /admin/keys/{set}`). The keys in the request must have distinct key IDs; otherwise, the request fails with `409`.  Removing a key from a set also deletes the trust relationships of the JWT bearer grant that use the key.  A JSON Web Key (JWK) is a JSON data structure that represents a cryptographic key, and a JSON Web Key Set is a JSON data structure that holds several of them. Ory Hydra identifies a key by its set and key ID. It signs OpenID Connect ID tokens with the key set `hydra.openid.id-token` and JWT access tokens with the key set `hydra.jwt.access-token`, and you can store your own key sets.  The response echoes the key set as it was stored, including any private key material the request carried. `jwks.admin_api.expose_private_keys` governs what a read discloses and does not apply here, because this response returns only what the request already contained.  While that setting is disabled, a request that would leave the key set without a private key is rejected with `400`. Reading a key set returns public keys only, so writing that response back would discard the private keys the set signs with. Retiring one key to its public half stays possible as long as the set keeps another private key, and a key set is removed with the `deleteJsonWebKeySet` operation.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: oryAccessToken
$config = Ory\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Ory\Client\Api\JwkApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$set = my-key-set; // string | The ID of the JSON Web Key Set.
$jsonWebKeySet = new \Ory\Client\Model\JsonWebKeySet(); // \Ory\Client\Model\JsonWebKeySet

try {
    $result = $apiInstance->setJsonWebKeySet($set, $jsonWebKeySet);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling JwkApi->setJsonWebKeySet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **set** | **string**| The ID of the JSON Web Key Set. | |
| **jsonWebKeySet** | [**\Ory\Client\Model\JsonWebKeySet**](../Model/JsonWebKeySet.md)|  | [optional] |

### Return type

[**\Ory\Client\Model\JsonWebKeySet**](../Model/JsonWebKeySet.md)

### Authorization

[oryAccessToken](../../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
