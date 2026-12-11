# OidcApi

All URIs are relative to *https://playground.projects.oryapis.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**createOidcDynamicClient**](#createoidcdynamicclient) | **POST** /oauth2/register | Register OAuth 2.0 Client using OpenID Connect Dynamic Client Registration|
|[**createVerifiableCredential**](#createverifiablecredential) | **POST** /credentials | Issues a Verifiable Credential|
|[**deleteOidcDynamicClient**](#deleteoidcdynamicclient) | **DELETE** /oauth2/register/{id} | Delete OAuth 2.0 Client using OpenID Connect Dynamic Client Registration|
|[**discoverOidcConfiguration**](#discoveroidcconfiguration) | **GET** /.well-known/openid-configuration | OpenID Connect Discovery|
|[**getOidcDynamicClient**](#getoidcdynamicclient) | **GET** /oauth2/register/{id} | Get OAuth 2.0 Client using OpenID Connect Dynamic Client Registration|
|[**getOidcUserInfo**](#getoidcuserinfo) | **GET** /userinfo | OpenID Connect Userinfo|
|[**revokeOidcSession**](#revokeoidcsession) | **GET** /oauth2/sessions/logout | OpenID Connect Front- and Back-channel Enabled Logout|
|[**setOidcDynamicClient**](#setoidcdynamicclient) | **PUT** /oauth2/register/{id} | Set OAuth 2.0 Client using OpenID Connect Dynamic Client Registration|

# **createOidcDynamicClient**
> OAuth2Client createOidcDynamicClient(oAuth2Client)

This endpoint behaves like the administrative counterpart (`createOAuth2Client`) but is capable of facing the public internet directly and can be used in self-service. It implements OpenID Connect Dynamic Client Registration. It is disabled by default, and an administrator can enable it. While it is disabled, it returns `404`.  Ory always generates the `client_id` and ignores a value you send. You cannot set `client_secret`: a request that includes it fails with `400`. Ory generates a secret for every client and returns it in the response, except for public clients (`token_endpoint_auth_method` `none`). Write the secret down and keep it somewhere safe; you can\'t retrieve it later. Requests that set `metadata`, `access_token_strategy`, `skip_consent`, `skip_logout_consent`, or a token lifespan fail with `400`; set these with the admin API. If you omit `audience`, the client gets the audience configured in `oidc.dynamic_client_registration.default_audience`. Ory ignores client metadata it does not support.  The response contains the registration access token for managing the client with the other OpenID Connect Dynamic Client Registration endpoints.

### Example

```typescript
import {
    OidcApi,
    Configuration,
    OAuth2Client
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new OidcApi(configuration);

let oAuth2Client: OAuth2Client; //Dynamic Client Registration Request Body

const { status, data } = await apiInstance.createOidcDynamicClient(
    oAuth2Client
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **oAuth2Client** | **OAuth2Client**| Dynamic Client Registration Request Body | |


### Return type

**OAuth2Client**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**201** | OAuth 2.0 Client |  -  |
|**400** | The request is invalid. |  -  |
|**404** | The requested resource does not exist. |  -  |
|**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **createVerifiableCredential**
> VerifiableCredentialResponse createVerifiableCredential()

Issues a verifiable credential that attests that the end-user who authorized the access token controls a key pair (OpenID Connect UserInfo Verifiable Credentials, draft 00). The access token must have been granted the `openid` and `userinfo_credential_draft_00` scopes.  Send the request first without `proof`: the response has status 400, the error `missing_proof`, and a `c_nonce`. Then send it again with a `proof` JWT whose `nonce` claim is that value. The token endpoint also returns a nonce in `c_nonce_draft_00` when it grants these scopes for an authenticated end-user.  More information can be found at https://openid.net/specs/openid-connect-userinfo-vc-1_0.html.

### Example

```typescript
import {
    OidcApi,
    Configuration,
    CreateVerifiableCredentialRequestBody
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new OidcApi(configuration);

let createVerifiableCredentialRequestBody: CreateVerifiableCredentialRequestBody; // (optional)

const { status, data } = await apiInstance.createVerifiableCredential(
    createVerifiableCredentialRequestBody
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **createVerifiableCredentialRequestBody** | **CreateVerifiableCredentialRequestBody**|  | |


### Return type

**VerifiableCredentialResponse**

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | The issued verifiable credential. |  -  |
|**400** | The nonce to include in the proof-of-possession JWT. |  -  |
|**401** | The access token is missing, invalid, or expired, or the DPoP proof is invalid. The &#x60;WWW-Authenticate&#x60; header describes the error (RFC 6750 Section 3, RFC 9449 Section 7.1). |  * WWW-Authenticate - The authentication scheme and the error, for example &#x60;Bearer error&#x3D;\&quot;invalid_token\&quot;, error_description&#x3D;\&quot;The access token expired\&quot;&#x60;. <br>  |
|**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **deleteOidcDynamicClient**
> deleteOidcDynamicClient()

This endpoint behaves like the administrative counterpart (`deleteOAuth2Client`) but is capable of facing the public internet directly and can be used in self-service. It implements the OAuth 2.0 Dynamic Client Registration Management Protocol (RFC 7592). It is disabled by default, and an administrator can enable it.  Authenticate with the client\'s registration access token as a bearer token: `Authorization: Bearer <registration_access_token>`. The client ID and client secret are not accepted. A missing or wrong token, or an unknown client, returns `401`. If dynamic client registration is disabled, the endpoint returns `404`.

### Example

```typescript
import {
    OidcApi,
    Configuration
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new OidcApi(configuration);

let id: string; //The ID of the OAuth 2.0 client. (default to undefined)

const { status, data } = await apiInstance.deleteOidcDynamicClient(
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] | The ID of the OAuth 2.0 client. | defaults to undefined|


### Return type

void (empty response body)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**204** | Empty responses are sent when, for example, resources are deleted. The HTTP status code for empty responses is typically 201. |  -  |
|**401** | The request is not authenticated, or its credentials are invalid. |  -  |
|**404** | The requested resource does not exist. |  -  |
|**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **discoverOidcConfiguration**
> OidcConfiguration discoverOidcConfiguration()

Returns the OpenID Connect discovery document. It contains the endpoint URLs, the supported grant types, and the supported signing algorithms that a client needs to interact with Ory Hydra. The same document is also served at `/.well-known/oauth-authorization-server` (RFC 8414). Use a certified OpenID Connect client library to consume it: https://openid.net/developers/certified/

### Example

```typescript
import {
    OidcApi,
    Configuration
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new OidcApi(configuration);

const { status, data } = await apiInstance.discoverOidcConfiguration();
```

### Parameters
This endpoint does not have any parameters.


### Return type

**OidcConfiguration**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OpenID Connect Discovery Metadata |  -  |
|**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getOidcDynamicClient**
> OAuth2Client getOidcDynamicClient()

This endpoint behaves like the administrative counterpart (`getOAuth2Client`) but is capable of facing the public internet directly and can be used in self-service. It implements the OAuth 2.0 Dynamic Client Registration Management Protocol (RFC 7592). It is disabled by default, and an administrator can enable it. The response does not include the client secret or `metadata`.  Authenticate with the client\'s registration access token as a bearer token: `Authorization: Bearer <registration_access_token>`. The client ID and client secret are not accepted. A missing or wrong token, or an unknown client, returns `401`. If dynamic client registration is disabled, the endpoint returns `404`.

### Example

```typescript
import {
    OidcApi,
    Configuration
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new OidcApi(configuration);

let id: string; //The ID of the OAuth 2.0 client. (default to undefined)

const { status, data } = await apiInstance.getOidcDynamicClient(
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] | The ID of the OAuth 2.0 client. | defaults to undefined|


### Return type

**OAuth2Client**

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OAuth 2.0 Client |  -  |
|**401** | The request is not authenticated, or its credentials are invalid. |  -  |
|**404** | The requested resource does not exist. |  -  |
|**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getOidcUserInfo**
> OidcUserInfo getOidcUserInfo()

This endpoint returns the payload of the ID Token, including `session.id_token` values, of the provided OAuth 2.0 Access Token\'s consent request.  If the OAuth 2.0 client\'s `userinfo_signed_response_alg` is `RS256`, the response is a JWT with the content type `application/jwt` instead of a JSON object, signed with the key that signs ID tokens. The endpoint also accepts POST requests, and the access token in the `access_token` parameter.  In the case of authentication error, a WWW-Authenticate header might be set in the response with more information about the error. See [the spec](https://datatracker.ietf.org/doc/html/rfc6750#section-3) for more details about header format.  Use an OpenID Connect library for your programming language instead of the Ory SDK to call this endpoint. You can find libraries at https://oauth.net/code/.

### Example

```typescript
import {
    OidcApi,
    Configuration
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new OidcApi(configuration);

let dPoP: string; //A DPoP proof JWT (RFC 9449). Required when the access token is bound to a DPoP key, which the client then sends with the `DPoP` authorization scheme instead of `Bearer`. The proof\'s `htm` and `htu` claims are the request\'s method and URL, and its `ath` claim is the hash of the access token. (optional) (default to undefined)

const { status, data } = await apiInstance.getOidcUserInfo(
    dPoP
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **dPoP** | [**string**] | A DPoP proof JWT (RFC 9449). Required when the access token is bound to a DPoP key, which the client then sends with the &#x60;DPoP&#x60; authorization scheme instead of &#x60;Bearer&#x60;. The proof\&#39;s &#x60;htm&#x60; and &#x60;htu&#x60; claims are the request\&#39;s method and URL, and its &#x60;ath&#x60; claim is the hash of the access token. | (optional) defaults to undefined|


### Return type

**OidcUserInfo**

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/jwt


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OpenID Connect Userinfo |  -  |
|**401** | The access token is missing, invalid, or expired, or the DPoP proof is invalid. The &#x60;WWW-Authenticate&#x60; header describes the error (RFC 6750 Section 3, RFC 9449 Section 7.1). |  * WWW-Authenticate - The authentication scheme and the error, for example &#x60;Bearer error&#x3D;\&quot;invalid_token\&quot;, error_description&#x3D;\&quot;The access token expired\&quot;&#x60;. <br>  |
|**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **revokeOidcSession**
> string revokeOidcSession()

This endpoint initiates and completes end-user logout at Ory Hydra and initiates OpenID Connect front-channel and back-channel logout:  - https://openid.net/specs/openid-connect-rpinitiated-1_0.html - https://openid.net/specs/openid-connect-frontchannel-1_0.html - https://openid.net/specs/openid-connect-backchannel-1_0.html  Back-channel logout is performed asynchronously and does not affect the logout flow.  If a client that took part in the session has a `frontchannel_logout_uri`, the response is an HTML page with status 200 that loads these URLs and then redirects to the post-logout URL. Errors redirect the end-user to the error UI.  The endpoint also accepts the parameters as a form-encoded POST request. Redirect the end-user\'s browser to this endpoint instead of calling it through the Ory SDK.

### Example

```typescript
import {
    OidcApi,
    Configuration
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new OidcApi(configuration);

let idTokenHint: string; //A previously issued ID token of the logged-in end-user. It identifies the end-user and the OAuth 2.0 client that requests the logout. Without it, the logout is treated as initiated by the OpenID provider, which does not allow `post_logout_redirect_uri` and `state`. An expired ID token is accepted, but it must contain the `sid` claim. (optional) (default to undefined)
let postLogoutRedirectUri: string; //The URL to redirect the end-user to after the logout. It must exactly match one of the `post_logout_redirect_uris` of the OAuth 2.0 client named in `id_token_hint`. Requires `id_token_hint`. Without it, the end-user is redirected to the configured default post-logout URL. (optional) (default to undefined)
let state: string; //An opaque value that is appended to `post_logout_redirect_uri`, so the client can restore its state after the logout. Requires `id_token_hint`. (optional) (default to undefined)
let logoutVerifier: string; //The logout verifier. Ory adds it to the URL when the logout UI accepts the logout request. Do not set it yourself. (optional) (default to undefined)

const { status, data } = await apiInstance.revokeOidcSession(
    idTokenHint,
    postLogoutRedirectUri,
    state,
    logoutVerifier
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **idTokenHint** | [**string**] | A previously issued ID token of the logged-in end-user. It identifies the end-user and the OAuth 2.0 client that requests the logout. Without it, the logout is treated as initiated by the OpenID provider, which does not allow &#x60;post_logout_redirect_uri&#x60; and &#x60;state&#x60;. An expired ID token is accepted, but it must contain the &#x60;sid&#x60; claim. | (optional) defaults to undefined|
| **postLogoutRedirectUri** | [**string**] | The URL to redirect the end-user to after the logout. It must exactly match one of the &#x60;post_logout_redirect_uris&#x60; of the OAuth 2.0 client named in &#x60;id_token_hint&#x60;. Requires &#x60;id_token_hint&#x60;. Without it, the end-user is redirected to the configured default post-logout URL. | (optional) defaults to undefined|
| **state** | [**string**] | An opaque value that is appended to &#x60;post_logout_redirect_uri&#x60;, so the client can restore its state after the logout. Requires &#x60;id_token_hint&#x60;. | (optional) defaults to undefined|
| **logoutVerifier** | [**string**] | The logout verifier. Ory adds it to the URL when the logout UI accepts the logout request. Do not set it yourself. | (optional) defaults to undefined|


### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/html


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | An HTML page that loads the front-channel logout URIs of the clients that took part in the session, and then redirects the browser to the post-logout redirect URI. Hydra sends it when a client in the session has a &#x60;frontchannel_logout_uri&#x60;. |  -  |
|**302** | A redirect to the logout UI, the post-logout redirect URI, or the error UI. The &#x60;Location&#x60; header contains the URL. |  * Location - The URL to redirect the browser to. <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **setOidcDynamicClient**
> OAuth2Client setOidcDynamicClient(oAuth2Client)

This endpoint behaves like the administrative counterpart (`setOAuth2Client`) but is capable of facing the public internet directly to be used by third parties. It implements the OAuth 2.0 Dynamic Client Registration Management Protocol (RFC 7592). It is disabled by default, and an administrator can enable it.  The request body replaces the client\'s metadata. You cannot set or change `client_secret` with this endpoint: a request that includes it fails with `403`. The client keeps its secret, and the response does not include it. Invalid metadata fails with `400`.  The response contains a new `registration_access_token`. The previous token stops working, so store the new one.  Authenticate with the client\'s registration access token as a bearer token: `Authorization: Bearer <registration_access_token>`. The client ID and client secret are not accepted. A missing or wrong token, or an unknown client, returns `401`. If dynamic client registration is disabled, the endpoint returns `404`.

### Example

```typescript
import {
    OidcApi,
    Configuration,
    OAuth2Client
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new OidcApi(configuration);

let id: string; //The ID of the OAuth 2.0 client. (default to undefined)
let oAuth2Client: OAuth2Client; //OAuth 2.0 Client Request Body

const { status, data } = await apiInstance.setOidcDynamicClient(
    id,
    oAuth2Client
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **oAuth2Client** | **OAuth2Client**| OAuth 2.0 Client Request Body | |
| **id** | [**string**] | The ID of the OAuth 2.0 client. | defaults to undefined|


### Return type

**OAuth2Client**

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OAuth 2.0 Client |  -  |
|**400** | The request is invalid. |  -  |
|**401** | The request is not authenticated, or its credentials are invalid. |  -  |
|**403** | The request is not allowed. |  -  |
|**404** | The requested resource does not exist. |  -  |
|**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

