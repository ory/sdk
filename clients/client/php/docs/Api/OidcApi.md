# Ory\Client\OidcApi



All URIs are relative to https://playground.projects.oryapis.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**createOidcDynamicClient()**](OidcApi.md#createOidcDynamicClient) | **POST** /oauth2/register | Register OAuth 2.0 Client using OpenID Connect Dynamic Client Registration |
| [**createVerifiableCredential()**](OidcApi.md#createVerifiableCredential) | **POST** /credentials | Issues a Verifiable Credential |
| [**deleteOidcDynamicClient()**](OidcApi.md#deleteOidcDynamicClient) | **DELETE** /oauth2/register/{id} | Delete OAuth 2.0 Client using OpenID Connect Dynamic Client Registration |
| [**discoverOidcConfiguration()**](OidcApi.md#discoverOidcConfiguration) | **GET** /.well-known/openid-configuration | OpenID Connect Discovery |
| [**getOidcDynamicClient()**](OidcApi.md#getOidcDynamicClient) | **GET** /oauth2/register/{id} | Get OAuth 2.0 Client using OpenID Connect Dynamic Client Registration |
| [**getOidcUserInfo()**](OidcApi.md#getOidcUserInfo) | **GET** /userinfo | OpenID Connect Userinfo |
| [**revokeOidcSession()**](OidcApi.md#revokeOidcSession) | **GET** /oauth2/sessions/logout | OpenID Connect Front- and Back-channel Enabled Logout |
| [**setOidcDynamicClient()**](OidcApi.md#setOidcDynamicClient) | **PUT** /oauth2/register/{id} | Set OAuth 2.0 Client using OpenID Connect Dynamic Client Registration |


## `createOidcDynamicClient()`

```php
createOidcDynamicClient($oAuth2Client): \Ory\Client\Model\OAuth2Client
```

Register OAuth 2.0 Client using OpenID Connect Dynamic Client Registration

This endpoint behaves like the administrative counterpart (`createOAuth2Client`) but is capable of facing the public internet directly and can be used in self-service. It implements OpenID Connect Dynamic Client Registration. It is disabled by default, and an administrator can enable it. While it is disabled, it returns `404`.  Ory always generates the `client_id` and ignores a value you send. You cannot set `client_secret`: a request that includes it fails with `400`. Ory generates a secret for every client and returns it in the response, except for public clients (`token_endpoint_auth_method` `none`). Write the secret down and keep it somewhere safe; you can't retrieve it later. Requests that set `metadata`, `access_token_strategy`, `skip_consent`, `skip_logout_consent`, or a token lifespan fail with `400`; set these with the admin API. If you omit `audience`, the client gets the audience configured in `oidc.dynamic_client_registration.default_audience`. Ory ignores client metadata it does not support.  The response contains the registration access token for managing the client with the other OpenID Connect Dynamic Client Registration endpoints.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new Ory\Client\Api\OidcApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$oAuth2Client = new \Ory\Client\Model\OAuth2Client(); // \Ory\Client\Model\OAuth2Client | Dynamic Client Registration Request Body

try {
    $result = $apiInstance->createOidcDynamicClient($oAuth2Client);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OidcApi->createOidcDynamicClient: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **oAuth2Client** | [**\Ory\Client\Model\OAuth2Client**](../Model/OAuth2Client.md)| Dynamic Client Registration Request Body | |

### Return type

[**\Ory\Client\Model\OAuth2Client**](../Model/OAuth2Client.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createVerifiableCredential()`

```php
createVerifiableCredential($createVerifiableCredentialRequestBody): \Ory\Client\Model\VerifiableCredentialResponse
```

Issues a Verifiable Credential

Issues a verifiable credential that attests that the end-user who authorized the access token controls a key pair (OpenID Connect UserInfo Verifiable Credentials, draft 00). The access token must have been granted the `openid` and `userinfo_credential_draft_00` scopes.  Send the request first without `proof`: the response has status 400, the error `missing_proof`, and a `c_nonce`. Then send it again with a `proof` JWT whose `nonce` claim is that value. The token endpoint also returns a nonce in `c_nonce_draft_00` when it grants these scopes for an authenticated end-user.  More information can be found at https://openid.net/specs/openid-connect-userinfo-vc-1_0.html.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure OAuth2 access token for authorization: oauth2
$config = Ory\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Ory\Client\Api\OidcApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$createVerifiableCredentialRequestBody = new \Ory\Client\Model\CreateVerifiableCredentialRequestBody(); // \Ory\Client\Model\CreateVerifiableCredentialRequestBody

try {
    $result = $apiInstance->createVerifiableCredential($createVerifiableCredentialRequestBody);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OidcApi->createVerifiableCredential: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **createVerifiableCredentialRequestBody** | [**\Ory\Client\Model\CreateVerifiableCredentialRequestBody**](../Model/CreateVerifiableCredentialRequestBody.md)|  | [optional] |

### Return type

[**\Ory\Client\Model\VerifiableCredentialResponse**](../Model/VerifiableCredentialResponse.md)

### Authorization

[oauth2](../../README.md#oauth2)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteOidcDynamicClient()`

```php
deleteOidcDynamicClient($id)
```

Delete OAuth 2.0 Client using OpenID Connect Dynamic Client Registration

This endpoint behaves like the administrative counterpart (`deleteOAuth2Client`) but is capable of facing the public internet directly and can be used in self-service. It implements the OAuth 2.0 Dynamic Client Registration Management Protocol (RFC 7592). It is disabled by default, and an administrator can enable it.  Authenticate with the client's registration access token as a bearer token: `Authorization: Bearer <registration_access_token>`. The client ID and client secret are not accepted. A missing or wrong token, or an unknown client, returns `401`. If dynamic client registration is disabled, the endpoint returns `404`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearer
$config = Ory\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Ory\Client\Api\OidcApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c; // string | The ID of the OAuth 2.0 client.

try {
    $apiInstance->deleteOidcDynamicClient($id);
} catch (Exception $e) {
    echo 'Exception when calling OidcApi->deleteOidcDynamicClient: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| The ID of the OAuth 2.0 client. | |

### Return type

void (empty response body)

### Authorization

[bearer](../../README.md#bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `discoverOidcConfiguration()`

```php
discoverOidcConfiguration(): \Ory\Client\Model\OidcConfiguration
```

OpenID Connect Discovery

Returns the OpenID Connect discovery document. It contains the endpoint URLs, the supported grant types, and the supported signing algorithms that a client needs to interact with Ory Hydra. The same document is also served at `/.well-known/oauth-authorization-server` (RFC 8414). Use a certified OpenID Connect client library to consume it: https://openid.net/developers/certified/

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new Ory\Client\Api\OidcApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);

try {
    $result = $apiInstance->discoverOidcConfiguration();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OidcApi->discoverOidcConfiguration: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\Ory\Client\Model\OidcConfiguration**](../Model/OidcConfiguration.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getOidcDynamicClient()`

```php
getOidcDynamicClient($id): \Ory\Client\Model\OAuth2Client
```

Get OAuth 2.0 Client using OpenID Connect Dynamic Client Registration

This endpoint behaves like the administrative counterpart (`getOAuth2Client`) but is capable of facing the public internet directly and can be used in self-service. It implements the OAuth 2.0 Dynamic Client Registration Management Protocol (RFC 7592). It is disabled by default, and an administrator can enable it. The response does not include the client secret or `metadata`.  Authenticate with the client's registration access token as a bearer token: `Authorization: Bearer <registration_access_token>`. The client ID and client secret are not accepted. A missing or wrong token, or an unknown client, returns `401`. If dynamic client registration is disabled, the endpoint returns `404`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearer
$config = Ory\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Ory\Client\Api\OidcApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c; // string | The ID of the OAuth 2.0 client.

try {
    $result = $apiInstance->getOidcDynamicClient($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OidcApi->getOidcDynamicClient: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| The ID of the OAuth 2.0 client. | |

### Return type

[**\Ory\Client\Model\OAuth2Client**](../Model/OAuth2Client.md)

### Authorization

[bearer](../../README.md#bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getOidcUserInfo()`

```php
getOidcUserInfo($dPoP): \Ory\Client\Model\OidcUserInfo
```

OpenID Connect Userinfo

This endpoint returns the payload of the ID Token, including `session.id_token` values, of the provided OAuth 2.0 Access Token's consent request.  If the OAuth 2.0 client's `userinfo_signed_response_alg` is `RS256`, the response is a JWT with the content type `application/jwt` instead of a JSON object, signed with the key that signs ID tokens. The endpoint also accepts POST requests, and the access token in the `access_token` parameter.  In the case of authentication error, a WWW-Authenticate header might be set in the response with more information about the error. See [the spec](https://datatracker.ietf.org/doc/html/rfc6750#section-3) for more details about header format.  Use an OpenID Connect library for your programming language instead of the Ory SDK to call this endpoint. You can find libraries at https://oauth.net/code/.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure OAuth2 access token for authorization: oauth2
$config = Ory\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Ory\Client\Api\OidcApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$dPoP = eyJ0eXAiOiJkcG9wK2p3dCIsImFsZyI6IkVT…; // string | A DPoP proof JWT (RFC 9449). Required when the access token is bound to a DPoP key, which the client then sends with the `DPoP` authorization scheme instead of `Bearer`. The proof's `htm` and `htu` claims are the request's method and URL, and its `ath` claim is the hash of the access token.

try {
    $result = $apiInstance->getOidcUserInfo($dPoP);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OidcApi->getOidcUserInfo: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **dPoP** | **string**| A DPoP proof JWT (RFC 9449). Required when the access token is bound to a DPoP key, which the client then sends with the &#x60;DPoP&#x60; authorization scheme instead of &#x60;Bearer&#x60;. The proof&#39;s &#x60;htm&#x60; and &#x60;htu&#x60; claims are the request&#39;s method and URL, and its &#x60;ath&#x60; claim is the hash of the access token. | [optional] |

### Return type

[**\Ory\Client\Model\OidcUserInfo**](../Model/OidcUserInfo.md)

### Authorization

[oauth2](../../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`, `application/jwt`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `revokeOidcSession()`

```php
revokeOidcSession($idTokenHint, $postLogoutRedirectUri, $state, $logoutVerifier): string
```

OpenID Connect Front- and Back-channel Enabled Logout

This endpoint initiates and completes end-user logout at Ory Hydra and initiates OpenID Connect front-channel and back-channel logout:  - https://openid.net/specs/openid-connect-rpinitiated-1_0.html - https://openid.net/specs/openid-connect-frontchannel-1_0.html - https://openid.net/specs/openid-connect-backchannel-1_0.html  Back-channel logout is performed asynchronously and does not affect the logout flow.  If a client that took part in the session has a `frontchannel_logout_uri`, the response is an HTML page with status 200 that loads these URLs and then redirects to the post-logout URL. Errors redirect the end-user to the error UI.  The endpoint also accepts the parameters as a form-encoded POST request. Redirect the end-user's browser to this endpoint instead of calling it through the Ory SDK.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new Ory\Client\Api\OidcApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$idTokenHint = eyJhbGciOiJSUzI1NiIsImtpZCI6ImIyYjZj…; // string | A previously issued ID token of the logged-in end-user. It identifies the end-user and the OAuth 2.0 client that requests the logout. Without it, the logout is treated as initiated by the OpenID provider, which does not allow `post_logout_redirect_uri` and `state`. An expired ID token is accepted, but it must contain the `sid` claim.
$postLogoutRedirectUri = https://app.example.com/logout/callback; // string | The URL to redirect the end-user to after the logout. It must exactly match one of the `post_logout_redirect_uris` of the OAuth 2.0 client named in `id_token_hint`. Requires `id_token_hint`. Without it, the end-user is redirected to the configured default post-logout URL.
$state = af0ifjsldkj; // string | An opaque value that is appended to `post_logout_redirect_uri`, so the client can restore its state after the logout. Requires `id_token_hint`.
$logoutVerifier = NO7RKQ8j9o_KglDAWeZRveeVDooCoqlNf53Si7BToGDovYT6W-G-uSzky8bsN_mX; // string | The logout verifier. Ory adds it to the URL when the logout UI accepts the logout request. Do not set it yourself.

try {
    $result = $apiInstance->revokeOidcSession($idTokenHint, $postLogoutRedirectUri, $state, $logoutVerifier);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OidcApi->revokeOidcSession: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idTokenHint** | **string**| A previously issued ID token of the logged-in end-user. It identifies the end-user and the OAuth 2.0 client that requests the logout. Without it, the logout is treated as initiated by the OpenID provider, which does not allow &#x60;post_logout_redirect_uri&#x60; and &#x60;state&#x60;. An expired ID token is accepted, but it must contain the &#x60;sid&#x60; claim. | [optional] |
| **postLogoutRedirectUri** | **string**| The URL to redirect the end-user to after the logout. It must exactly match one of the &#x60;post_logout_redirect_uris&#x60; of the OAuth 2.0 client named in &#x60;id_token_hint&#x60;. Requires &#x60;id_token_hint&#x60;. Without it, the end-user is redirected to the configured default post-logout URL. | [optional] |
| **state** | **string**| An opaque value that is appended to &#x60;post_logout_redirect_uri&#x60;, so the client can restore its state after the logout. Requires &#x60;id_token_hint&#x60;. | [optional] |
| **logoutVerifier** | **string**| The logout verifier. Ory adds it to the URL when the logout UI accepts the logout request. Do not set it yourself. | [optional] |

### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `text/html`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `setOidcDynamicClient()`

```php
setOidcDynamicClient($id, $oAuth2Client): \Ory\Client\Model\OAuth2Client
```

Set OAuth 2.0 Client using OpenID Connect Dynamic Client Registration

This endpoint behaves like the administrative counterpart (`setOAuth2Client`) but is capable of facing the public internet directly to be used by third parties. It implements the OAuth 2.0 Dynamic Client Registration Management Protocol (RFC 7592). It is disabled by default, and an administrator can enable it.  The request body replaces the client's metadata. You cannot set or change `client_secret` with this endpoint: a request that includes it fails with `403`. The client keeps its secret, and the response does not include it. Invalid metadata fails with `400`.  The response contains a new `registration_access_token`. The previous token stops working, so store the new one.  Authenticate with the client's registration access token as a bearer token: `Authorization: Bearer <registration_access_token>`. The client ID and client secret are not accepted. A missing or wrong token, or an unknown client, returns `401`. If dynamic client registration is disabled, the endpoint returns `404`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearer
$config = Ory\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Ory\Client\Api\OidcApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c; // string | The ID of the OAuth 2.0 client.
$oAuth2Client = new \Ory\Client\Model\OAuth2Client(); // \Ory\Client\Model\OAuth2Client | OAuth 2.0 Client Request Body

try {
    $result = $apiInstance->setOidcDynamicClient($id, $oAuth2Client);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OidcApi->setOidcDynamicClient: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| The ID of the OAuth 2.0 client. | |
| **oAuth2Client** | [**\Ory\Client\Model\OAuth2Client**](../Model/OAuth2Client.md)| OAuth 2.0 Client Request Body | |

### Return type

[**\Ory\Client\Model\OAuth2Client**](../Model/OAuth2Client.md)

### Authorization

[bearer](../../README.md#bearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
