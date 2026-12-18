# OAuth2Api

All URIs are relative to *https://playground.projects.oryapis.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**acceptOAuth2ConsentRequest**](#acceptoauth2consentrequest) | **PUT** /admin/oauth2/auth/requests/consent/accept | Accept OAuth 2.0 Consent Request|
|[**acceptOAuth2LoginRequest**](#acceptoauth2loginrequest) | **PUT** /admin/oauth2/auth/requests/login/accept | Accept OAuth 2.0 Login Request|
|[**acceptOAuth2LogoutRequest**](#acceptoauth2logoutrequest) | **PUT** /admin/oauth2/auth/requests/logout/accept | Accept OAuth 2.0 Session Logout Request|
|[**acceptUserCodeRequest**](#acceptusercoderequest) | **PUT** /admin/oauth2/auth/requests/device/accept | Accept OAuth 2.0 Device User Code Request|
|[**createOAuth2Client**](#createoauth2client) | **POST** /admin/clients | Create OAuth 2.0 Client|
|[**deleteOAuth2Client**](#deleteoauth2client) | **DELETE** /admin/clients/{id} | Delete OAuth 2.0 Client|
|[**deleteOAuth2Token**](#deleteoauth2token) | **DELETE** /admin/oauth2/tokens | Delete All Access Tokens of an OAuth 2.0 Client|
|[**deleteRotatedOAuth2ClientSecrets**](#deleterotatedoauth2clientsecrets) | **DELETE** /admin/clients/{id}/secrets/rotate | Delete Rotated OAuth 2.0 Client Secrets|
|[**deleteTrustedOAuth2JwtGrantIssuer**](#deletetrustedoauth2jwtgrantissuer) | **DELETE** /admin/trust/grants/jwt-bearer/issuers/{id} | Delete Trusted OAuth2 JWT Bearer Grant Type Issuer|
|[**getOAuth2Client**](#getoauth2client) | **GET** /admin/clients/{id} | Get an OAuth 2.0 Client|
|[**getOAuth2ConsentRequest**](#getoauth2consentrequest) | **GET** /admin/oauth2/auth/requests/consent | Get OAuth 2.0 Consent Request|
|[**getOAuth2LoginRequest**](#getoauth2loginrequest) | **GET** /admin/oauth2/auth/requests/login | Get OAuth 2.0 Login Request|
|[**getOAuth2LogoutRequest**](#getoauth2logoutrequest) | **GET** /admin/oauth2/auth/requests/logout | Get OAuth 2.0 Session Logout Request|
|[**getTrustedOAuth2JwtGrantIssuer**](#gettrustedoauth2jwtgrantissuer) | **GET** /admin/trust/grants/jwt-bearer/issuers/{id} | Get Trusted OAuth2 JWT Bearer Grant Type Issuer|
|[**introspectOAuth2Token**](#introspectoauth2token) | **POST** /admin/oauth2/introspect | Introspect OAuth2 Access and Refresh Tokens|
|[**listOAuth2Clients**](#listoauth2clients) | **GET** /admin/clients | List OAuth 2.0 Clients|
|[**listOAuth2ConsentSessions**](#listoauth2consentsessions) | **GET** /admin/oauth2/auth/sessions/consent | List OAuth 2.0 Consent Sessions of a Subject|
|[**listTrustedOAuth2JwtGrantIssuers**](#listtrustedoauth2jwtgrantissuers) | **GET** /admin/trust/grants/jwt-bearer/issuers | List Trusted OAuth2 JWT Bearer Grant Type Issuers|
|[**oAuth2Authorize**](#oauth2authorize) | **GET** /oauth2/auth | OAuth 2.0 Authorize Endpoint|
|[**oAuth2DeviceFlow**](#oauth2deviceflow) | **POST** /oauth2/device/auth | OAuth 2.0 Device Authorization Endpoint|
|[**oauth2TokenExchange**](#oauth2tokenexchange) | **POST** /oauth2/token | The OAuth 2.0 Token Endpoint|
|[**patchOAuth2Client**](#patchoauth2client) | **PATCH** /admin/clients/{id} | Patch OAuth 2.0 Client|
|[**performOAuth2DeviceVerificationFlow**](#performoauth2deviceverificationflow) | **GET** /oauth2/device/verify | OAuth 2.0 Device Verification Endpoint|
|[**rejectOAuth2ConsentRequest**](#rejectoauth2consentrequest) | **PUT** /admin/oauth2/auth/requests/consent/reject | Reject OAuth 2.0 Consent Request|
|[**rejectOAuth2LoginRequest**](#rejectoauth2loginrequest) | **PUT** /admin/oauth2/auth/requests/login/reject | Reject OAuth 2.0 Login Request|
|[**rejectOAuth2LogoutRequest**](#rejectoauth2logoutrequest) | **PUT** /admin/oauth2/auth/requests/logout/reject | Reject OAuth 2.0 Session Logout Request|
|[**revokeOAuth2ConsentSessions**](#revokeoauth2consentsessions) | **DELETE** /admin/oauth2/auth/sessions/consent | Revoke OAuth 2.0 Consent Sessions of a Subject|
|[**revokeOAuth2LoginSessions**](#revokeoauth2loginsessions) | **DELETE** /admin/oauth2/auth/sessions/login | Revoke OAuth 2.0 Login Sessions by Subject or Session ID|
|[**revokeOAuth2Token**](#revokeoauth2token) | **POST** /oauth2/revoke | Revoke OAuth 2.0 Access or Refresh Token|
|[**rotateOAuth2ClientSecret**](#rotateoauth2clientsecret) | **POST** /admin/clients/{id}/secrets/rotate | Rotate OAuth 2.0 Client Secret|
|[**setOAuth2Client**](#setoauth2client) | **PUT** /admin/clients/{id} | Set OAuth 2.0 Client|
|[**setOAuth2ClientLifespans**](#setoauth2clientlifespans) | **PUT** /admin/clients/{id}/lifespans | Set OAuth 2.0 Client Token Lifespans|
|[**trustOAuth2JwtGrantIssuer**](#trustoauth2jwtgrantissuer) | **POST** /admin/trust/grants/jwt-bearer/issuers | Trust OAuth2 JWT Bearer Grant Type Issuer|

# **acceptOAuth2ConsentRequest**
> OAuth2RedirectTo acceptOAuth2ConsentRequest()

After the end-user logged in, Ory redirects the browser to your consent UI with a `consent_challenge` query parameter. The consent UI uses the challenge to fetch the consent request, asks the end-user whether the OAuth 2.0 client that started the flow may access resources on their behalf, and then accepts or rejects the request.  A consent challenge is valid until `ttl.login_consent_request` (30 minutes by default) after the authorization request started. An expired challenge returns `401` with the error `request_unauthorized`, and an unknown challenge returns `404`.  This endpoint tells Ory that the end-user authorized the OAuth 2.0 client. The request body contains the granted scopes and audiences, session data for the tokens, and whether Ory should remember the consent for later requests. The response contains the URL to redirect the browser to.  In Ory Network, the Ory Account Experience is the default consent UI.

### Example

```typescript
import {
    OAuth2Api,
    Configuration,
    AcceptOAuth2ConsentRequest
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new OAuth2Api(configuration);

let consentChallenge: string; //OAuth 2.0 Consent Request Challenge (default to undefined)
let acceptOAuth2ConsentRequest: AcceptOAuth2ConsentRequest; // (optional)

const { status, data } = await apiInstance.acceptOAuth2ConsentRequest(
    consentChallenge,
    acceptOAuth2ConsentRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **acceptOAuth2ConsentRequest** | **AcceptOAuth2ConsentRequest**|  | |
| **consentChallenge** | [**string**] | OAuth 2.0 Consent Request Challenge | defaults to undefined|


### Return type

**OAuth2RedirectTo**

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OAuth 2.0 Redirect Browser To |  -  |
|**400** | The request is invalid. |  -  |
|**401** | The request is not authenticated, or its credentials are invalid. |  -  |
|**404** | The requested resource does not exist. |  -  |
|**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **acceptOAuth2LoginRequest**
> OAuth2RedirectTo acceptOAuth2LoginRequest()

When an authorization code, hybrid, implicit, or device flow starts, Ory redirects the end-user\'s browser to your login UI with a `login_challenge` query parameter. The login UI uses the challenge to fetch the login request, authenticates the end-user, and then accepts or rejects the request.  A login challenge is valid until `ttl.login_consent_request` (30 minutes by default) after the authorization request started. An expired challenge returns `401` with the error `request_unauthorized`, and an unknown challenge returns `404`.  This endpoint tells Ory that the end-user authenticated. The request body contains the end-user\'s ID (`subject`) and whether Ory should remember the login session in a browser cookie for later authorization requests. The response contains the URL to redirect the browser to.  Ory remembers only the subject and the authentication time with a login session. When `skip` is `true`, send `acr`, `amr`, `context`, and `force_subject_identifier` again; Ory doesn\'t reuse the values of earlier logins.

### Example

```typescript
import {
    OAuth2Api,
    Configuration,
    AcceptOAuth2LoginRequest
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new OAuth2Api(configuration);

let loginChallenge: string; //OAuth 2.0 Login Request Challenge (default to undefined)
let acceptOAuth2LoginRequest: AcceptOAuth2LoginRequest; // (optional)

const { status, data } = await apiInstance.acceptOAuth2LoginRequest(
    loginChallenge,
    acceptOAuth2LoginRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **acceptOAuth2LoginRequest** | **AcceptOAuth2LoginRequest**|  | |
| **loginChallenge** | [**string**] | OAuth 2.0 Login Request Challenge | defaults to undefined|


### Return type

**OAuth2RedirectTo**

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OAuth 2.0 Redirect Browser To |  -  |
|**400** | The request is invalid. |  -  |
|**401** | The request is not authenticated, or its credentials are invalid. |  -  |
|**404** | The requested resource does not exist. |  -  |
|**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **acceptOAuth2LogoutRequest**
> OAuth2RedirectTo acceptOAuth2LogoutRequest()

Confirms a logout request. The response contains a `redirect_to` URL; redirect the browser there. When the browser follows it, Ory ends the login session, notifies clients through OpenID Connect front-channel and back-channel logout, and redirects the browser to the client\'s `post_logout_redirect_uri` or to the default post-logout URL. The logout challenge stays valid until `expires_at`.

### Example

```typescript
import {
    OAuth2Api,
    Configuration
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new OAuth2Api(configuration);

let logoutChallenge: string; //OAuth 2.0 Logout Request Challenge (default to undefined)

const { status, data } = await apiInstance.acceptOAuth2LogoutRequest(
    logoutChallenge
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **logoutChallenge** | [**string**] | OAuth 2.0 Logout Request Challenge | defaults to undefined|


### Return type

**OAuth2RedirectTo**

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OAuth 2.0 Redirect Browser To |  -  |
|**401** | The request is not authenticated, or its credentials are invalid. |  -  |
|**404** | The requested resource does not exist. |  -  |
|**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **acceptUserCodeRequest**
> OAuth2RedirectTo acceptUserCodeRequest()

Checks the user code that the end-user entered in your device verification UI. If it belongs to an active device authorization request, the response contains a `redirect_to` URL; redirect the browser there to continue with the login and consent flow for the client that started the device authorization. Ory marks the user code as used when that flow completes. An unknown or expired user code returns `400`.

### Example

```typescript
import {
    OAuth2Api,
    Configuration,
    AcceptDeviceUserCodeRequest
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new OAuth2Api(configuration);

let deviceChallenge: string; //The `device_challenge` query parameter that Ory appended to the device verification URL. (default to undefined)
let acceptDeviceUserCodeRequest: AcceptDeviceUserCodeRequest; // (optional)

const { status, data } = await apiInstance.acceptUserCodeRequest(
    deviceChallenge,
    acceptDeviceUserCodeRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **acceptDeviceUserCodeRequest** | **AcceptDeviceUserCodeRequest**|  | |
| **deviceChallenge** | [**string**] | The &#x60;device_challenge&#x60; query parameter that Ory appended to the device verification URL. | defaults to undefined|


### Return type

**OAuth2RedirectTo**

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OAuth 2.0 Redirect Browser To |  -  |
|**400** | The request is invalid. |  -  |
|**401** | The request is not authenticated, or its credentials are invalid. |  -  |
|**404** | The requested resource does not exist. |  -  |
|**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **createOAuth2Client**
> OAuth2Client createOAuth2Client(oAuth2Client)

Create a new OAuth 2.0 client. If you pass `client_secret` the secret is used, otherwise a random secret is generated. The secret is echoed in the response. It is not possible to retrieve it later on.  The response also contains a registration access token for the OpenID Connect Dynamic Client Registration endpoints. If a client with the same ID exists, or was deleted a short time ago, the request fails with `409`.

### Example

```typescript
import {
    OAuth2Api,
    Configuration,
    OAuth2Client
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new OAuth2Api(configuration);

let oAuth2Client: OAuth2Client; //OAuth 2.0 Client Request Body

const { status, data } = await apiInstance.createOAuth2Client(
    oAuth2Client
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **oAuth2Client** | **OAuth2Client**| OAuth 2.0 Client Request Body | |


### Return type

**OAuth2Client**

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**201** | OAuth 2.0 Client |  -  |
|**400** | The request is invalid. |  -  |
|**409** | The request conflicts with an existing resource. |  -  |
|**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **deleteOAuth2Client**
> deleteOAuth2Client()

Deletes an OAuth 2.0 client and the data that belongs to it, such as its tokens and consent sessions. Deleting a client that does not exist fails with `404`. The client ID stays reserved for a short time after the deletion; creating a client with that ID during this time fails with `409`.

### Example

```typescript
import {
    OAuth2Api,
    Configuration
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new OAuth2Api(configuration);

let id: string; //The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to `-` and send the ID in the `client_id` query parameter. (default to undefined)
let clientId: string; //The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the `id` path parameter to `-` and send the client ID in this parameter. If you set `id` to another value, both must name the same client, or the request fails with `400`. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: `client_id=https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json` (optional) (default to undefined)

const { status, data } = await apiInstance.deleteOAuth2Client(
    id,
    clientId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] | The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to &#x60;-&#x60; and send the ID in the &#x60;client_id&#x60; query parameter. | defaults to undefined|
| **clientId** | [**string**] | The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the &#x60;id&#x60; path parameter to &#x60;-&#x60; and send the client ID in this parameter. If you set &#x60;id&#x60; to another value, both must name the same client, or the request fails with &#x60;400&#x60;. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: &#x60;client_id&#x3D;https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json&#x60; | (optional) defaults to undefined|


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
|**204** | The request succeeded. The response has no body. |  -  |
|**400** | The request is invalid. |  -  |
|**404** | The requested resource does not exist. |  -  |
|**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **deleteOAuth2Token**
> deleteOAuth2Token()

Deletes all access tokens issued to the OAuth 2.0 client. Refresh tokens are not deleted, so the client can still use them to get new access tokens. To revoke a client\'s tokens completely, revoke its refresh tokens or its consent sessions. JWT access tokens remain valid for resource servers that verify them without introspection until they expire. The endpoint returns status 204 even if the client has no access tokens.

### Example

```typescript
import {
    OAuth2Api,
    Configuration
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new OAuth2Api(configuration);

let clientId: string; //OAuth 2.0 Client ID (default to undefined)

const { status, data } = await apiInstance.deleteOAuth2Token(
    clientId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **clientId** | [**string**] | OAuth 2.0 Client ID | defaults to undefined|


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
|**204** | The request succeeded. The response has no body. |  -  |
|**400** | The request is invalid. |  -  |
|**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **deleteRotatedOAuth2ClientSecrets**
> OAuth2Client deleteRotatedOAuth2ClientSecrets()

Removes all rotated secrets from an OAuth 2.0 client. This should be called after all services have been updated to use the new secret and the old secrets are no longer needed.  Only clients that use the `client_secret_basic` or `client_secret_post` authentication method have rotated secrets; for other clients, the request fails with `400`.

### Example

```typescript
import {
    OAuth2Api,
    Configuration
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new OAuth2Api(configuration);

let id: string; //The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to `-` and send the ID in the `client_id` query parameter. (default to undefined)
let clientId: string; //The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the `id` path parameter to `-` and send the client ID in this parameter. If you set `id` to another value, both must name the same client, or the request fails with `400`. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: `client_id=https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json` (optional) (default to undefined)

const { status, data } = await apiInstance.deleteRotatedOAuth2ClientSecrets(
    id,
    clientId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] | The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to &#x60;-&#x60; and send the ID in the &#x60;client_id&#x60; query parameter. | defaults to undefined|
| **clientId** | [**string**] | The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the &#x60;id&#x60; path parameter to &#x60;-&#x60; and send the client ID in this parameter. If you set &#x60;id&#x60; to another value, both must name the same client, or the request fails with &#x60;400&#x60;. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: &#x60;client_id&#x3D;https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json&#x60; | (optional) defaults to undefined|


### Return type

**OAuth2Client**

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OAuth 2.0 Client |  -  |
|**400** | The request is invalid. |  -  |
|**404** | The requested resource does not exist. |  -  |
|**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **deleteTrustedOAuth2JwtGrantIssuer**
> deleteTrustedOAuth2JwtGrantIssuer()

Use this endpoint to delete a trust relationship of the JWT bearer grant. The ID is the one returned when you created the trust relationship.

### Example

```typescript
import {
    OAuth2Api,
    Configuration
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new OAuth2Api(configuration);

let id: string; //The ID of the trust relationship. (default to undefined)

const { status, data } = await apiInstance.deleteTrustedOAuth2JwtGrantIssuer(
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] | The ID of the trust relationship. | defaults to undefined|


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
|**204** | The request succeeded. The response has no body. |  -  |
|**400** | The request is invalid. |  -  |
|**404** | The requested resource does not exist. |  -  |
|**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getOAuth2Client**
> OAuth2Client getOAuth2Client()

Get an OAuth 2.0 client by its ID. This endpoint never returns the client secret.

### Example

```typescript
import {
    OAuth2Api,
    Configuration
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new OAuth2Api(configuration);

let id: string; //The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to `-` and send the ID in the `client_id` query parameter. (default to undefined)
let clientId: string; //The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the `id` path parameter to `-` and send the client ID in this parameter. If you set `id` to another value, both must name the same client, or the request fails with `400`. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: `client_id=https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json` (optional) (default to undefined)

const { status, data } = await apiInstance.getOAuth2Client(
    id,
    clientId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] | The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to &#x60;-&#x60; and send the ID in the &#x60;client_id&#x60; query parameter. | defaults to undefined|
| **clientId** | [**string**] | The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the &#x60;id&#x60; path parameter to &#x60;-&#x60; and send the client ID in this parameter. If you set &#x60;id&#x60; to another value, both must name the same client, or the request fails with &#x60;400&#x60;. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: &#x60;client_id&#x3D;https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json&#x60; | (optional) defaults to undefined|


### Return type

**OAuth2Client**

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OAuth 2.0 Client |  -  |
|**400** | The request is invalid. |  -  |
|**404** | The requested resource does not exist. |  -  |
|**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getOAuth2ConsentRequest**
> OAuth2ConsentRequest getOAuth2ConsentRequest()

After the end-user logged in, Ory redirects the browser to your consent UI with a `consent_challenge` query parameter. The consent UI uses the challenge to fetch the consent request, asks the end-user whether the OAuth 2.0 client that started the flow may access resources on their behalf, and then accepts or rejects the request.  A consent challenge is valid until `ttl.login_consent_request` (30 minutes by default) after the authorization request started. An expired challenge returns `401` with the error `request_unauthorized`, and an unknown challenge returns `404`.  In Ory Network, the Ory Account Experience is the default consent UI.

### Example

```typescript
import {
    OAuth2Api,
    Configuration
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new OAuth2Api(configuration);

let consentChallenge: string; //OAuth 2.0 Consent Request Challenge (default to undefined)

const { status, data } = await apiInstance.getOAuth2ConsentRequest(
    consentChallenge
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **consentChallenge** | [**string**] | OAuth 2.0 Consent Request Challenge | defaults to undefined|


### Return type

**OAuth2ConsentRequest**

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Contains information on an ongoing consent request. |  -  |
|**400** | The request is invalid. |  -  |
|**401** | The request is not authenticated, or its credentials are invalid. |  -  |
|**404** | The requested resource does not exist. |  -  |
|**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getOAuth2LoginRequest**
> OAuth2LoginRequest getOAuth2LoginRequest()

When an authorization code, hybrid, implicit, or device flow starts, Ory redirects the end-user\'s browser to your login UI with a `login_challenge` query parameter. The login UI uses the challenge to fetch the login request, authenticates the end-user, and then accepts or rejects the request.  A login challenge is valid until `ttl.login_consent_request` (30 minutes by default) after the authorization request started. An expired challenge returns `401` with the error `request_unauthorized`, and an unknown challenge returns `404`.  In Ory Network, the Ory Account Experience is the default login UI.

### Example

```typescript
import {
    OAuth2Api,
    Configuration
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new OAuth2Api(configuration);

let loginChallenge: string; //OAuth 2.0 Login Request Challenge (default to undefined)

const { status, data } = await apiInstance.getOAuth2LoginRequest(
    loginChallenge
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **loginChallenge** | [**string**] | OAuth 2.0 Login Request Challenge | defaults to undefined|


### Return type

**OAuth2LoginRequest**

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Contains information on an ongoing login request. |  -  |
|**400** | The request is invalid. |  -  |
|**401** | The request is not authenticated, or its credentials are invalid. |  -  |
|**404** | The requested resource does not exist. |  -  |
|**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getOAuth2LogoutRequest**
> OAuth2LogoutRequest getOAuth2LogoutRequest()

Returns the logout request identified by the `logout_challenge` query parameter that Ory appended to the URL of your logout UI. Use it to show the end-user which session ends and which client asked for it.

### Example

```typescript
import {
    OAuth2Api,
    Configuration
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new OAuth2Api(configuration);

let logoutChallenge: string; //OAuth 2.0 Logout Request Challenge (default to undefined)

const { status, data } = await apiInstance.getOAuth2LogoutRequest(
    logoutChallenge
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **logoutChallenge** | [**string**] | OAuth 2.0 Logout Request Challenge | defaults to undefined|


### Return type

**OAuth2LogoutRequest**

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Contains information about an ongoing logout request. |  -  |
|**401** | The request is not authenticated, or its credentials are invalid. |  -  |
|**404** | The requested resource does not exist. |  -  |
|**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getTrustedOAuth2JwtGrantIssuer**
> TrustedOAuth2JwtGrantIssuer getTrustedOAuth2JwtGrantIssuer()

Use this endpoint to get a trust relationship of the JWT bearer grant. The ID is the one returned when you created the trust relationship.

### Example

```typescript
import {
    OAuth2Api,
    Configuration
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new OAuth2Api(configuration);

let id: string; //The ID of the trust relationship. (default to undefined)

const { status, data } = await apiInstance.getTrustedOAuth2JwtGrantIssuer(
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] | The ID of the trust relationship. | defaults to undefined|


### Return type

**TrustedOAuth2JwtGrantIssuer**

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OAuth2 JWT Bearer Grant Type Issuer Trust Relationship |  -  |
|**400** | The request is invalid. |  -  |
|**404** | The requested resource does not exist. |  -  |
|**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **introspectOAuth2Token**
> IntrospectedOAuth2Token introspectOAuth2Token()

Checks whether an access or refresh token is active, that is, neither expired nor revoked, and returns its metadata. An inactive or unknown token returns status 200 with `{\"active\": false}`. You can add data to the `ext` field by setting `session.access_token` when you accept the consent request.

### Example

```typescript
import {
    OAuth2Api,
    Configuration
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new OAuth2Api(configuration);

let token: string; //The string value of the token. For access tokens, this is the \\\"access_token\\\" value returned from the token endpoint defined in OAuth 2.0. For refresh tokens, this is the \\\"refresh_token\\\" value returned. (default to undefined)
let scope: string; //Space-delimited scopes that the token must have. If the token lacks any of them, `active` is `false`. (optional) (default to undefined)
let tokenTypeHint: string; //The type of the token, `access_token` or `refresh_token`. The server uses it to look up the token faster and still introspects a token of the other type. (optional) (default to undefined)

const { status, data } = await apiInstance.introspectOAuth2Token(
    token,
    scope,
    tokenTypeHint
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **token** | [**string**] | The string value of the token. For access tokens, this is the \\\&quot;access_token\\\&quot; value returned from the token endpoint defined in OAuth 2.0. For refresh tokens, this is the \\\&quot;refresh_token\\\&quot; value returned. | defaults to undefined|
| **scope** | [**string**] | Space-delimited scopes that the token must have. If the token lacks any of them, &#x60;active&#x60; is &#x60;false&#x60;. | (optional) defaults to undefined|
| **tokenTypeHint** | [**string**] | The type of the token, &#x60;access_token&#x60; or &#x60;refresh_token&#x60;. The server uses it to look up the token faster and still introspects a token of the other type. | (optional) defaults to undefined|


### Return type

**IntrospectedOAuth2Token**

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: application/x-www-form-urlencoded
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | The session data of an access or refresh token as specified by [IETF RFC 7662](https://tools.ietf.org/html/rfc7662). |  -  |
|**400** | The request is invalid. |  -  |
|**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **listOAuth2Clients**
> Array<OAuth2Client> listOAuth2Clients()

Lists the OAuth 2.0 clients, ordered by client ID. The response never includes client secrets.  The list is paginated: it returns up to `page_size` clients, 100 by default and at most 500. Follow the `next` link in the `Link` response header to get the next page.

### Example

```typescript
import {
    OAuth2Api,
    Configuration
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new OAuth2Api(configuration);

let pageSize: number; //The number of items per page. Values above the maximum are reduced to the maximum. For details on pagination, see the [pagination documentation](https://www.ory.com/docs/ecosystem/api-design#pagination). (optional) (default to 100)
let pageToken: string; //The `page_token` of the `next` link in the `Link` header of the previous page. Omit it to get the first page. (optional) (default to undefined)
let clientName: string; //Only return clients whose `client_name` is exactly this value.  URL-encoded in the query: `client_name=Example%20App` (optional) (default to undefined)
let owner: string; //Only return clients whose `owner` is exactly this value. (optional) (default to undefined)

const { status, data } = await apiInstance.listOAuth2Clients(
    pageSize,
    pageToken,
    clientName,
    owner
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **pageSize** | [**number**] | The number of items per page. Values above the maximum are reduced to the maximum. For details on pagination, see the [pagination documentation](https://www.ory.com/docs/ecosystem/api-design#pagination). | (optional) defaults to 100|
| **pageToken** | [**string**] | The &#x60;page_token&#x60; of the &#x60;next&#x60; link in the &#x60;Link&#x60; header of the previous page. Omit it to get the first page. | (optional) defaults to undefined|
| **clientName** | [**string**] | Only return clients whose &#x60;client_name&#x60; is exactly this value.  URL-encoded in the query: &#x60;client_name&#x3D;Example%20App&#x60; | (optional) defaults to undefined|
| **owner** | [**string**] | Only return clients whose &#x60;owner&#x60; is exactly this value. | (optional) defaults to undefined|


### Return type

**Array<OAuth2Client>**

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Paginated OAuth2 Client List Response |  * link - Links to the first page and, except on the last page, to the next page. For example, for the client list:  &lt;/admin/clients?page_size&#x3D;50&amp;page_token&#x3D;...&gt;; rel&#x3D;\&quot;first\&quot;,&lt;/admin/clients?page_size&#x3D;50&amp;page_token&#x3D;...&gt;; rel&#x3D;\&quot;next\&quot;  To get the next page, request the &#x60;next&#x60; link or pass its &#x60;page_token&#x60;. <br>  |
|**400** | The request is invalid. |  -  |
|**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **listOAuth2ConsentSessions**
> Array<OAuth2ConsentSession> listOAuth2ConsentSessions()

This endpoint lists the consent sessions that a subject granted, with the client and the granted scopes and audiences. The list includes consent sessions granted without `remember`. It excludes authorizations in which consent was skipped, consent sessions whose `remember_for` has elapsed, and consent sessions of deleted clients. If the subject is unknown or has not granted any consent yet, the endpoint returns an empty JSON array.  The results are paginated: follow the `next` link in the `Link` header until it is absent. A page can contain fewer items than `page_size`.

### Example

```typescript
import {
    OAuth2Api,
    Configuration
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new OAuth2Api(configuration);

let subject: string; //The subject to list the consent sessions for. (default to undefined)
let pageSize: number; //The number of items per page. Values above the maximum are reduced to the maximum. For details on pagination, see the [pagination documentation](https://www.ory.com/docs/ecosystem/api-design#pagination). (optional) (default to 100)
let pageToken: string; //The `page_token` of the `next` link in the `Link` header of the previous page. Omit it to get the first page. (optional) (default to undefined)
let loginSessionId: string; //The login session id to list the consent sessions for. (optional) (default to undefined)

const { status, data } = await apiInstance.listOAuth2ConsentSessions(
    subject,
    pageSize,
    pageToken,
    loginSessionId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **subject** | [**string**] | The subject to list the consent sessions for. | defaults to undefined|
| **pageSize** | [**number**] | The number of items per page. Values above the maximum are reduced to the maximum. For details on pagination, see the [pagination documentation](https://www.ory.com/docs/ecosystem/api-design#pagination). | (optional) defaults to 100|
| **pageToken** | [**string**] | The &#x60;page_token&#x60; of the &#x60;next&#x60; link in the &#x60;Link&#x60; header of the previous page. Omit it to get the first page. | (optional) defaults to undefined|
| **loginSessionId** | [**string**] | The login session id to list the consent sessions for. | (optional) defaults to undefined|


### Return type

**Array<OAuth2ConsentSession>**

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Paginated OAuth 2.0 Consent Session List Response |  * link - Links to the first page and, except on the last page, to the next page. For example, for the client list:  &lt;/admin/clients?page_size&#x3D;50&amp;page_token&#x3D;...&gt;; rel&#x3D;\&quot;first\&quot;,&lt;/admin/clients?page_size&#x3D;50&amp;page_token&#x3D;...&gt;; rel&#x3D;\&quot;next\&quot;  To get the next page, request the &#x60;next&#x60; link or pass its &#x60;page_token&#x60;. <br>  |
|**400** | The request is invalid. |  -  |
|**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **listTrustedOAuth2JwtGrantIssuers**
> Array<TrustedOAuth2JwtGrantIssuer> listTrustedOAuth2JwtGrantIssuers()

Use this endpoint to list the trust relationships of the JWT bearer grant, including expired ones, which stay until you delete them. The list is paginated: follow the `next` link in the `Link` response header to get the next page.

### Example

```typescript
import {
    OAuth2Api,
    Configuration
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new OAuth2Api(configuration);

let pageSize: number; //The number of items per page. Values above the maximum are reduced to the maximum. For details on pagination, see the [pagination documentation](https://www.ory.com/docs/ecosystem/api-design#pagination). (optional) (default to 100)
let pageToken: string; //The `page_token` of the `next` link in the `Link` header of the previous page. Omit it to get the first page. (optional) (default to undefined)
let issuer: string; //If set, only trust relationships with this issuer are returned.  URL-encoded in the query: `issuer=https%3A%2F%2Fjwt-idp.example.com` (optional) (default to undefined)

const { status, data } = await apiInstance.listTrustedOAuth2JwtGrantIssuers(
    pageSize,
    pageToken,
    issuer
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **pageSize** | [**number**] | The number of items per page. Values above the maximum are reduced to the maximum. For details on pagination, see the [pagination documentation](https://www.ory.com/docs/ecosystem/api-design#pagination). | (optional) defaults to 100|
| **pageToken** | [**string**] | The &#x60;page_token&#x60; of the &#x60;next&#x60; link in the &#x60;Link&#x60; header of the previous page. Omit it to get the first page. | (optional) defaults to undefined|
| **issuer** | [**string**] | If set, only trust relationships with this issuer are returned.  URL-encoded in the query: &#x60;issuer&#x3D;https%3A%2F%2Fjwt-idp.example.com&#x60; | (optional) defaults to undefined|


### Return type

**Array<TrustedOAuth2JwtGrantIssuer>**

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Paginated Trust Relationship List Response |  * link - Links to the first page and, except on the last page, to the next page. For example, for the client list:  &lt;/admin/clients?page_size&#x3D;50&amp;page_token&#x3D;...&gt;; rel&#x3D;\&quot;first\&quot;,&lt;/admin/clients?page_size&#x3D;50&amp;page_token&#x3D;...&gt;; rel&#x3D;\&quot;next\&quot;  To get the next page, request the &#x60;next&#x60; link or pass its &#x60;page_token&#x60;. <br>  |
|**400** | The request is invalid. |  -  |
|**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **oAuth2Authorize**
> string oAuth2Authorize()

Use an OAuth 2.0 and OpenID Connect library for your programming language instead of the Ory SDK to call this endpoint. You can find libraries at https://oauth.net/code/. The SDK includes this endpoint only for technical reasons.  Errors are returned to the client\'s `redirect_uri` as `error` and `error_description` parameters. If the request has no valid redirect URI, the end-user is redirected to the error UI instead. The endpoint also accepts the parameters as a form-encoded POST request.

### Example

```typescript
import {
    OAuth2Api,
    Configuration
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new OAuth2Api(configuration);

let resource: Array<string>; //An RFC 8707 resource indicator, repeated for several resources. When resource indicators are enabled (`feature_flags.resource_indicators_enabled`), each value must be an absolute URI without a fragment that exactly matches an entry in the client\'s `audience` list; otherwise, the request fails with `invalid_target`. The consent request lists the requested resources. When resource indicators are disabled, the parameter is ignored.  URL-encoded in the query: `resource=https%3A%2F%2Fapi.example.com` (optional) (default to undefined)
let responseType: string; //The response type determines the flow. Required. `code` starts the authorization code flow. The values `id_token`, `token`, and their space-delimited combinations with `code` start the implicit and hybrid flows, which require the client to have the `implicit` grant type. (optional) (default to undefined)
let clientId: string; //The ID of the OAuth 2.0 client. Required. (optional) (default to undefined)
let redirectUri: string; //The URL to send the authorization response to. It must exactly match one of the client\'s `redirect_uris`. Required for OpenID Connect requests and for clients with more than one redirect URI. A loopback redirect URI (`http://127.0.0.1` or `http://[::1]`) matches any port.  URL-encoded in the query: `redirect_uri=https%3A%2F%2Fapp.example.com%2Foauth2%2Fcallback` (optional) (default to undefined)
let scope: string; //The space-delimited scopes the client requests. Each scope must be allowed for the client. `openid` makes the request an OpenID Connect request, and `offline_access` or `offline` requests a refresh token.  URL-encoded in the query: `scope=openid%20offline_access` (optional) (default to undefined)
let state: string; //An opaque value that the authorization response returns unchanged, to protect against cross-site request forgery. Required. It must be at least 8 characters long. (optional) (default to undefined)
let nonce: string; //A value that the ID token returns unchanged, to protect against replay attacks. Required for the implicit and hybrid flows that return an ID token. It must be at least 8 characters long. (optional) (default to undefined)
let codeChallenge: string; //The PKCE code challenge (RFC 7636), derived from the `code_verifier` that the client sends to the token endpoint. With `S256`, it is the SHA-256 hash of the verifier, base64url-encoded without padding. With `plain`, it is the verifier itself. Required when the server or the client enforces PKCE. (optional) (default to undefined)
let codeChallengeMethod: string; //The PKCE code challenge method. Use `S256`. `plain` works only if the server allows it, as `code_challenge_methods_supported` in the discovery document shows. (optional) (default to undefined)
let responseMode: string; //How the authorization response is returned to the redirect URI: `query`, `fragment`, or `form_post`. The default is `query` for `response_type=code` and `fragment` for all other response types. (optional) (default to undefined)
let audience: string; //The audiences the client requests for the access token, space-delimited or as a repeated parameter. Each audience must match an entry in the client\'s `audience` list. A URL also matches an entry with the same scheme and host whose path is a prefix of its path.  URL-encoded in the query: `audience=https%3A%2F%2Fapi.example.com` (optional) (default to undefined)
let prompt: string; //Space-delimited values that control the login and consent screens: `none` fails instead of showing a screen, `login` and `select_account` show the login screen even if the end-user is logged in, `consent` shows the consent screen even if the end-user consented before, and `registration` shows the registration screen instead of the login screen if a registration URL is configured. (optional) (default to undefined)
let maxAge: number; //The maximum time in seconds since the end-user last authenticated. If it is older, the end-user must log in again. (optional) (default to undefined)
let idTokenHint: string; //A previously issued ID token of the end-user. If the end-user is logged in as another subject, the request fails with `login_required`. (optional) (default to undefined)
let loginHint: string; //A hint about the end-user\'s login identifier, such as an email address. The login UI receives it in the login request\'s `oidc_context`.  URL-encoded in the query: `login_hint=jane.doe%40example.com` (optional) (default to undefined)
let acrValues: string; //Space-delimited Authentication Context Class Reference values that the client requests, in order of preference. The login UI receives them in the login request\'s `oidc_context`. (optional) (default to undefined)
let uiLocales: string; //The end-user\'s preferred languages for the login and consent screens, as space-delimited BCP 47 language tags in order of preference. The login UI receives them in the login request\'s `oidc_context`.  URL-encoded in the query: `ui_locales=de-DE%20en` (optional) (default to undefined)
let display: string; //How the login and consent screens are displayed: `page`, `popup`, `touch`, or `wap`. The login UI receives it in the login request\'s `oidc_context`. (optional) (default to undefined)
let request: string; //A request object (OpenID Connect Core 1.0, Section 6): a JWT whose claims are authorization request parameters. Its claims override the query parameters of the same name. It is used only if `scope` in the query contains `openid`, and the client must have `jwks` or `jwks_uri` set. It must be signed with the client\'s key using RS256, RS384, RS512, PS256, PS384, PS512, ES256, ES384, ES512, ML-DSA-44, ML-DSA-65, or ML-DSA-87, or the algorithm in the client\'s `request_object_signing_alg`. A build with the FIPS 140-3 Go Cryptographic Module v1.0.0 does not support ML-DSA. `none` is accepted for unsigned request objects. (optional) (default to undefined)
let requestUri: string; //The URL of a request object, which Ory fetches. It must be one of the client\'s `request_uris`, and it is used only if `scope` contains `openid`.  URL-encoded in the query: `request_uri=https%3A%2F%2Fapp.example.com%2Foauth2%2Frequest.jwt` (optional) (default to undefined)
let identitySchema: string; //The ID of the identity schema to use on the login or registration screen. It is passed to the login UI. (optional) (default to undefined)

const { status, data } = await apiInstance.oAuth2Authorize(
    resource,
    responseType,
    clientId,
    redirectUri,
    scope,
    state,
    nonce,
    codeChallenge,
    codeChallengeMethod,
    responseMode,
    audience,
    prompt,
    maxAge,
    idTokenHint,
    loginHint,
    acrValues,
    uiLocales,
    display,
    request,
    requestUri,
    identitySchema
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **resource** | **Array&lt;string&gt;** | An RFC 8707 resource indicator, repeated for several resources. When resource indicators are enabled (&#x60;feature_flags.resource_indicators_enabled&#x60;), each value must be an absolute URI without a fragment that exactly matches an entry in the client\&#39;s &#x60;audience&#x60; list; otherwise, the request fails with &#x60;invalid_target&#x60;. The consent request lists the requested resources. When resource indicators are disabled, the parameter is ignored.  URL-encoded in the query: &#x60;resource&#x3D;https%3A%2F%2Fapi.example.com&#x60; | (optional) defaults to undefined|
| **responseType** | [**string**] | The response type determines the flow. Required. &#x60;code&#x60; starts the authorization code flow. The values &#x60;id_token&#x60;, &#x60;token&#x60;, and their space-delimited combinations with &#x60;code&#x60; start the implicit and hybrid flows, which require the client to have the &#x60;implicit&#x60; grant type. | (optional) defaults to undefined|
| **clientId** | [**string**] | The ID of the OAuth 2.0 client. Required. | (optional) defaults to undefined|
| **redirectUri** | [**string**] | The URL to send the authorization response to. It must exactly match one of the client\&#39;s &#x60;redirect_uris&#x60;. Required for OpenID Connect requests and for clients with more than one redirect URI. A loopback redirect URI (&#x60;http://127.0.0.1&#x60; or &#x60;http://[::1]&#x60;) matches any port.  URL-encoded in the query: &#x60;redirect_uri&#x3D;https%3A%2F%2Fapp.example.com%2Foauth2%2Fcallback&#x60; | (optional) defaults to undefined|
| **scope** | [**string**] | The space-delimited scopes the client requests. Each scope must be allowed for the client. &#x60;openid&#x60; makes the request an OpenID Connect request, and &#x60;offline_access&#x60; or &#x60;offline&#x60; requests a refresh token.  URL-encoded in the query: &#x60;scope&#x3D;openid%20offline_access&#x60; | (optional) defaults to undefined|
| **state** | [**string**] | An opaque value that the authorization response returns unchanged, to protect against cross-site request forgery. Required. It must be at least 8 characters long. | (optional) defaults to undefined|
| **nonce** | [**string**] | A value that the ID token returns unchanged, to protect against replay attacks. Required for the implicit and hybrid flows that return an ID token. It must be at least 8 characters long. | (optional) defaults to undefined|
| **codeChallenge** | [**string**] | The PKCE code challenge (RFC 7636), derived from the &#x60;code_verifier&#x60; that the client sends to the token endpoint. With &#x60;S256&#x60;, it is the SHA-256 hash of the verifier, base64url-encoded without padding. With &#x60;plain&#x60;, it is the verifier itself. Required when the server or the client enforces PKCE. | (optional) defaults to undefined|
| **codeChallengeMethod** | [**string**] | The PKCE code challenge method. Use &#x60;S256&#x60;. &#x60;plain&#x60; works only if the server allows it, as &#x60;code_challenge_methods_supported&#x60; in the discovery document shows. | (optional) defaults to undefined|
| **responseMode** | [**string**] | How the authorization response is returned to the redirect URI: &#x60;query&#x60;, &#x60;fragment&#x60;, or &#x60;form_post&#x60;. The default is &#x60;query&#x60; for &#x60;response_type&#x3D;code&#x60; and &#x60;fragment&#x60; for all other response types. | (optional) defaults to undefined|
| **audience** | [**string**] | The audiences the client requests for the access token, space-delimited or as a repeated parameter. Each audience must match an entry in the client\&#39;s &#x60;audience&#x60; list. A URL also matches an entry with the same scheme and host whose path is a prefix of its path.  URL-encoded in the query: &#x60;audience&#x3D;https%3A%2F%2Fapi.example.com&#x60; | (optional) defaults to undefined|
| **prompt** | [**string**] | Space-delimited values that control the login and consent screens: &#x60;none&#x60; fails instead of showing a screen, &#x60;login&#x60; and &#x60;select_account&#x60; show the login screen even if the end-user is logged in, &#x60;consent&#x60; shows the consent screen even if the end-user consented before, and &#x60;registration&#x60; shows the registration screen instead of the login screen if a registration URL is configured. | (optional) defaults to undefined|
| **maxAge** | [**number**] | The maximum time in seconds since the end-user last authenticated. If it is older, the end-user must log in again. | (optional) defaults to undefined|
| **idTokenHint** | [**string**] | A previously issued ID token of the end-user. If the end-user is logged in as another subject, the request fails with &#x60;login_required&#x60;. | (optional) defaults to undefined|
| **loginHint** | [**string**] | A hint about the end-user\&#39;s login identifier, such as an email address. The login UI receives it in the login request\&#39;s &#x60;oidc_context&#x60;.  URL-encoded in the query: &#x60;login_hint&#x3D;jane.doe%40example.com&#x60; | (optional) defaults to undefined|
| **acrValues** | [**string**] | Space-delimited Authentication Context Class Reference values that the client requests, in order of preference. The login UI receives them in the login request\&#39;s &#x60;oidc_context&#x60;. | (optional) defaults to undefined|
| **uiLocales** | [**string**] | The end-user\&#39;s preferred languages for the login and consent screens, as space-delimited BCP 47 language tags in order of preference. The login UI receives them in the login request\&#39;s &#x60;oidc_context&#x60;.  URL-encoded in the query: &#x60;ui_locales&#x3D;de-DE%20en&#x60; | (optional) defaults to undefined|
| **display** | [**string**] | How the login and consent screens are displayed: &#x60;page&#x60;, &#x60;popup&#x60;, &#x60;touch&#x60;, or &#x60;wap&#x60;. The login UI receives it in the login request\&#39;s &#x60;oidc_context&#x60;. | (optional) defaults to undefined|
| **request** | [**string**] | A request object (OpenID Connect Core 1.0, Section 6): a JWT whose claims are authorization request parameters. Its claims override the query parameters of the same name. It is used only if &#x60;scope&#x60; in the query contains &#x60;openid&#x60;, and the client must have &#x60;jwks&#x60; or &#x60;jwks_uri&#x60; set. It must be signed with the client\&#39;s key using RS256, RS384, RS512, PS256, PS384, PS512, ES256, ES384, ES512, ML-DSA-44, ML-DSA-65, or ML-DSA-87, or the algorithm in the client\&#39;s &#x60;request_object_signing_alg&#x60;. A build with the FIPS 140-3 Go Cryptographic Module v1.0.0 does not support ML-DSA. &#x60;none&#x60; is accepted for unsigned request objects. | (optional) defaults to undefined|
| **requestUri** | [**string**] | The URL of a request object, which Ory fetches. It must be one of the client\&#39;s &#x60;request_uris&#x60;, and it is used only if &#x60;scope&#x60; contains &#x60;openid&#x60;.  URL-encoded in the query: &#x60;request_uri&#x3D;https%3A%2F%2Fapp.example.com%2Foauth2%2Frequest.jwt&#x60; | (optional) defaults to undefined|
| **identitySchema** | [**string**] | The ID of the identity schema to use on the login or registration screen. It is passed to the login UI. | (optional) defaults to undefined|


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
|**200** | The authorization response as an HTML page that posts the result to the client\&#39;s redirect URI. Hydra sends it for &#x60;response_mode&#x3D;form_post&#x60;, for both successful and failed authorization requests. |  -  |
|**302** | A redirect to the login, registration, consent, or error UI. The &#x60;Location&#x60; header contains the URL. |  * Location - The URL to redirect the browser to. <br>  |
|**303** | A redirect to the client\&#39;s redirect URI with the authorization response or the error, for &#x60;response_mode&#x3D;query&#x60; or &#x60;response_mode&#x3D;fragment&#x60;. The &#x60;Location&#x60; header contains the URL. |  * Location - The URL to redirect the browser to. <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **oAuth2DeviceFlow**
> DeviceAuthorization oAuth2DeviceFlow()

Starts the OAuth 2.0 device authorization grant (RFC 8628). The response contains a device code for the device and a user code for the end-user to enter at `verification_uri`. The device then polls the token endpoint with the `urn:ietf:params:oauth:grant-type:device_code` grant, at most once per `interval` seconds. Until the end-user has finished, the token endpoint returns `authorization_pending`. Use an OAuth 2.0 library instead of the Ory SDK to call this endpoint.

### Example

```typescript
import {
    OAuth2Api,
    Configuration
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new OAuth2Api(configuration);

let clientId: string; //The ID of the OAuth 2.0 client. Required for every client authentication method, including HTTP Basic, and it must match the authenticated client. The client must be allowed to use the `urn:ietf:params:oauth:grant-type:device_code` grant type. (default to undefined)
let audience: string; //The audiences the client requests for the access token, space-delimited or as a repeated parameter. Each audience must match an entry in the client\\\'s `audience` list. A URL also matches an entry with the same scheme and host whose path is a prefix of its path. (optional) (default to undefined)
let clientAssertion: string; //A JWT signed with the client\\\'s private key, for clients that authenticate with `private_key_jwt` (RFC 7523). Its `iss` and `sub` claims are the client ID, its `jti` claim is a unique value that can be used only once, and its `exp` claim is in the future. Its `aud` claim is the issuer URL as the only value. If strict client assertion validation is turned off, `aud` can also contain the token endpoint URL. (optional) (default to undefined)
let clientAssertionType: string; //The type of `client_assertion`, for clients that authenticate with `private_key_jwt`. (optional) (default to undefined)
let clientSecret: string; //The client secret, for clients that authenticate with `client_secret_post`. (optional) (default to undefined)
let resource: Array<string>; //A repeated RFC 8707 resource indicator. When resource indicators are enabled, each value must be an absolute URI without a fragment that is listed in the client\\\'s audience. (optional) (default to undefined)
let scope: string; //The space-delimited scopes the client requests. Each scope must be allowed for the client. (optional) (default to undefined)

const { status, data } = await apiInstance.oAuth2DeviceFlow(
    clientId,
    audience,
    clientAssertion,
    clientAssertionType,
    clientSecret,
    resource,
    scope
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **clientId** | [**string**] | The ID of the OAuth 2.0 client. Required for every client authentication method, including HTTP Basic, and it must match the authenticated client. The client must be allowed to use the &#x60;urn:ietf:params:oauth:grant-type:device_code&#x60; grant type. | defaults to undefined|
| **audience** | [**string**] | The audiences the client requests for the access token, space-delimited or as a repeated parameter. Each audience must match an entry in the client\\\&#39;s &#x60;audience&#x60; list. A URL also matches an entry with the same scheme and host whose path is a prefix of its path. | (optional) defaults to undefined|
| **clientAssertion** | [**string**] | A JWT signed with the client\\\&#39;s private key, for clients that authenticate with &#x60;private_key_jwt&#x60; (RFC 7523). Its &#x60;iss&#x60; and &#x60;sub&#x60; claims are the client ID, its &#x60;jti&#x60; claim is a unique value that can be used only once, and its &#x60;exp&#x60; claim is in the future. Its &#x60;aud&#x60; claim is the issuer URL as the only value. If strict client assertion validation is turned off, &#x60;aud&#x60; can also contain the token endpoint URL. | (optional) defaults to undefined|
| **clientAssertionType** | [**string**] | The type of &#x60;client_assertion&#x60;, for clients that authenticate with &#x60;private_key_jwt&#x60;. | (optional) defaults to undefined|
| **clientSecret** | [**string**] | The client secret, for clients that authenticate with &#x60;client_secret_post&#x60;. | (optional) defaults to undefined|
| **resource** | **Array&lt;string&gt;** | A repeated RFC 8707 resource indicator. When resource indicators are enabled, each value must be an absolute URI without a fragment that is listed in the client\\\&#39;s audience. | (optional) defaults to undefined|
| **scope** | [**string**] | The space-delimited scopes the client requests. Each scope must be allowed for the client. | (optional) defaults to undefined|


### Return type

**DeviceAuthorization**

### Authorization

[basic](../README.md#basic)

### HTTP request headers

 - **Content-Type**: application/x-www-form-urlencoded
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OAuth2 Device Flow |  -  |
|**400** | The request is invalid. |  -  |
|**401** | The request is not authenticated, or its credentials are invalid. |  -  |
|**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **oauth2TokenExchange**
> OAuth2TokenExchange oauth2TokenExchange()

Use an OAuth 2.0 and OpenID Connect library for your programming language instead of the Ory SDK to call this endpoint. You can find libraries at https://oauth.net/code/. The SDK includes this endpoint only for technical reasons.  The endpoint returns these errors:  `error` | Status | Cause | --- | --- | --- | `invalid_request` | 400 | A parameter is missing, invalid, or repeated, or `grant_type` is unknown. | `invalid_client` | 401 | Client authentication failed: the client is unknown, sent wrong credentials, or used an authentication method it is not registered for. | `invalid_grant` | 400 | The authorization code, refresh token, device code, or assertion is invalid, expired, revoked, already used, or was issued to another client, or `redirect_uri` does not match the authorization request. | `unauthorized_client` | 400 | The client is not registered for the grant type. | `invalid_scope` | 400 | The client is not allowed to request a scope in `scope`. | `invalid_target` | 400 | The client is not allowed to request a `resource`. | `authorization_pending` | 400 | The end-user has not finished the device authorization yet. Poll again after the polling interval. | `access_denied` | 403 | The end-user denied the device authorization, or the token webhook denied the request. | `scope_not_granted` | 403 | The `refresh_token` grant needs an authorization that includes the `offline_access` or `offline` scope. | `expired_token` | 400 | The device code expired. Start a new device authorization. | `server_error` | 500 | Ory could not handle the request. |

### Example

```typescript
import {
    OAuth2Api,
    Configuration
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new OAuth2Api(configuration);

let grantType: string; //The grant type: `authorization_code`, `refresh_token`, `client_credentials`, `urn:ietf:params:oauth:grant-type:jwt-bearer`, `urn:ietf:params:oauth:grant-type:device_code`, or `password` where the resource owner password credentials grant is available. The client must be allowed to use the grant type. (default to undefined)
let dPoP: string; //A DPoP proof JWT (RFC 9449) that binds the issued tokens to the client\'s key. When DPoP is enabled and the proof is valid, the response\'s `token_type` is `DPoP`. (optional) (default to undefined)
let assertion: string; //A JWT that a trusted issuer signed (RFC 7523). Required for the `urn:ietf:params:oauth:grant-type:jwt-bearer` grant. (optional) (default to undefined)
let audience: string; //The audiences the client requests for the access token, space-delimited or as a repeated parameter, for the `client_credentials`, `urn:ietf:params:oauth:grant-type:jwt-bearer` and `password` grants. Each audience must match an entry in the client\\\'s `audience` list. A URL also matches an entry with the same scheme and host whose path is a prefix of its path. Tokens from the `password` grant get all of the client\\\'s audiences unless `resource` is set. (optional) (default to undefined)
let clientAssertion: string; //A JWT signed with the client\\\'s private key, for clients that authenticate with `private_key_jwt` (RFC 7523). Its `iss` and `sub` claims are the client ID, its `jti` claim is a unique value that can be used only once, and its `exp` claim is in the future. Its `aud` claim is the issuer URL as the only value. If strict client assertion validation is turned off, `aud` can also contain the token endpoint URL. (optional) (default to undefined)
let clientAssertionType: string; //The type of `client_assertion`, for clients that authenticate with `private_key_jwt`. (optional) (default to undefined)
let clientId: string; //The ID of the OAuth 2.0 client. Required for public clients (`token_endpoint_auth_method` is `none`) and for clients that authenticate with `client_secret_post`. Clients that use `client_secret_basic` send it in the `Authorization` header instead. (optional) (default to undefined)
let clientSecret: string; //The client secret, for clients that authenticate with `client_secret_post`. (optional) (default to undefined)
let code: string; //The authorization code from the authorization response. Required for the `authorization_code` grant. (optional) (default to undefined)
let codeVerifier: string; //The PKCE code verifier (RFC 7636): the secret from which the client derived the `code_challenge` of the authorization request. Required for the `authorization_code` grant when the authorization request contained a code challenge. (optional) (default to undefined)
let deviceCode: string; //The device code from the device authorization response. Required for the `urn:ietf:params:oauth:grant-type:device_code` grant. (optional) (default to undefined)
let password: string; //The resource owner\\\'s password. Required for the `password` grant. (optional) (default to undefined)
let redirectUri: string; //The redirect URI of the authorization request. Required for the `authorization_code` grant when the authorization request contained it, and must then be identical. (optional) (default to undefined)
let refreshToken: string; //The refresh token. Required for the `refresh_token` grant. (optional) (default to undefined)
let resource: Array<string>; //A repeated RFC 8707 resource indicator. When resource indicators are enabled, each value must be an absolute URI without a fragment. The access token audience is narrowed to the exact authorized resource values. Invalid or unauthorized values return invalid_target. (optional) (default to undefined)
let scope: string; //The space-delimited scopes the client requests, for the `client_credentials`, `urn:ietf:params:oauth:grant-type:jwt-bearer` and `password` grants. The other grants use the scopes that were granted before. With `client_credentials` and no `scope`, the client gets no scopes unless the server is configured to grant all allowed scopes by default. (optional) (default to undefined)
let username: string; //The resource owner\\\'s username. Required for the `password` grant. (optional) (default to undefined)

const { status, data } = await apiInstance.oauth2TokenExchange(
    grantType,
    dPoP,
    assertion,
    audience,
    clientAssertion,
    clientAssertionType,
    clientId,
    clientSecret,
    code,
    codeVerifier,
    deviceCode,
    password,
    redirectUri,
    refreshToken,
    resource,
    scope,
    username
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **grantType** | [**string**] | The grant type: &#x60;authorization_code&#x60;, &#x60;refresh_token&#x60;, &#x60;client_credentials&#x60;, &#x60;urn:ietf:params:oauth:grant-type:jwt-bearer&#x60;, &#x60;urn:ietf:params:oauth:grant-type:device_code&#x60;, or &#x60;password&#x60; where the resource owner password credentials grant is available. The client must be allowed to use the grant type. | defaults to undefined|
| **dPoP** | [**string**] | A DPoP proof JWT (RFC 9449) that binds the issued tokens to the client\&#39;s key. When DPoP is enabled and the proof is valid, the response\&#39;s &#x60;token_type&#x60; is &#x60;DPoP&#x60;. | (optional) defaults to undefined|
| **assertion** | [**string**] | A JWT that a trusted issuer signed (RFC 7523). Required for the &#x60;urn:ietf:params:oauth:grant-type:jwt-bearer&#x60; grant. | (optional) defaults to undefined|
| **audience** | [**string**] | The audiences the client requests for the access token, space-delimited or as a repeated parameter, for the &#x60;client_credentials&#x60;, &#x60;urn:ietf:params:oauth:grant-type:jwt-bearer&#x60; and &#x60;password&#x60; grants. Each audience must match an entry in the client\\\&#39;s &#x60;audience&#x60; list. A URL also matches an entry with the same scheme and host whose path is a prefix of its path. Tokens from the &#x60;password&#x60; grant get all of the client\\\&#39;s audiences unless &#x60;resource&#x60; is set. | (optional) defaults to undefined|
| **clientAssertion** | [**string**] | A JWT signed with the client\\\&#39;s private key, for clients that authenticate with &#x60;private_key_jwt&#x60; (RFC 7523). Its &#x60;iss&#x60; and &#x60;sub&#x60; claims are the client ID, its &#x60;jti&#x60; claim is a unique value that can be used only once, and its &#x60;exp&#x60; claim is in the future. Its &#x60;aud&#x60; claim is the issuer URL as the only value. If strict client assertion validation is turned off, &#x60;aud&#x60; can also contain the token endpoint URL. | (optional) defaults to undefined|
| **clientAssertionType** | [**string**] | The type of &#x60;client_assertion&#x60;, for clients that authenticate with &#x60;private_key_jwt&#x60;. | (optional) defaults to undefined|
| **clientId** | [**string**] | The ID of the OAuth 2.0 client. Required for public clients (&#x60;token_endpoint_auth_method&#x60; is &#x60;none&#x60;) and for clients that authenticate with &#x60;client_secret_post&#x60;. Clients that use &#x60;client_secret_basic&#x60; send it in the &#x60;Authorization&#x60; header instead. | (optional) defaults to undefined|
| **clientSecret** | [**string**] | The client secret, for clients that authenticate with &#x60;client_secret_post&#x60;. | (optional) defaults to undefined|
| **code** | [**string**] | The authorization code from the authorization response. Required for the &#x60;authorization_code&#x60; grant. | (optional) defaults to undefined|
| **codeVerifier** | [**string**] | The PKCE code verifier (RFC 7636): the secret from which the client derived the &#x60;code_challenge&#x60; of the authorization request. Required for the &#x60;authorization_code&#x60; grant when the authorization request contained a code challenge. | (optional) defaults to undefined|
| **deviceCode** | [**string**] | The device code from the device authorization response. Required for the &#x60;urn:ietf:params:oauth:grant-type:device_code&#x60; grant. | (optional) defaults to undefined|
| **password** | [**string**] | The resource owner\\\&#39;s password. Required for the &#x60;password&#x60; grant. | (optional) defaults to undefined|
| **redirectUri** | [**string**] | The redirect URI of the authorization request. Required for the &#x60;authorization_code&#x60; grant when the authorization request contained it, and must then be identical. | (optional) defaults to undefined|
| **refreshToken** | [**string**] | The refresh token. Required for the &#x60;refresh_token&#x60; grant. | (optional) defaults to undefined|
| **resource** | **Array&lt;string&gt;** | A repeated RFC 8707 resource indicator. When resource indicators are enabled, each value must be an absolute URI without a fragment. The access token audience is narrowed to the exact authorized resource values. Invalid or unauthorized values return invalid_target. | (optional) defaults to undefined|
| **scope** | [**string**] | The space-delimited scopes the client requests, for the &#x60;client_credentials&#x60;, &#x60;urn:ietf:params:oauth:grant-type:jwt-bearer&#x60; and &#x60;password&#x60; grants. The other grants use the scopes that were granted before. With &#x60;client_credentials&#x60; and no &#x60;scope&#x60;, the client gets no scopes unless the server is configured to grant all allowed scopes by default. | (optional) defaults to undefined|
| **username** | [**string**] | The resource owner\\\&#39;s username. Required for the &#x60;password&#x60; grant. | (optional) defaults to undefined|


### Return type

**OAuth2TokenExchange**

### Authorization

[basic](../README.md#basic)

### HTTP request headers

 - **Content-Type**: application/x-www-form-urlencoded
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | The response of the OAuth 2.0 token endpoint. |  -  |
|**400** | The request is invalid, or the grant cannot be used. |  -  |
|**401** | Client authentication failed. |  -  |
|**403** | The end-user or the token webhook denied the request, or the authorization does not allow a refresh. |  -  |
|**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **patchOAuth2Client**
> OAuth2Client patchOAuth2Client(jsonPatch)

Patch an existing OAuth 2.0 Client using JSON Patch. Ory supports the operations `add`, `remove`, and `replace`; other operations fail with `400`. If you update `client_secret`, the secret will be updated and returned via the API. This is the only time you will be able to retrieve the client secret. Passing a new `client_secret` will clear all rotated secrets.  To perform a seamless client secret rotation, use the `rotateOAuth2ClientSecret` endpoint instead.  Updating a client with this endpoint invalidates its registration access token for OpenID Connect Dynamic Client Registration.

### Example

```typescript
import {
    OAuth2Api,
    Configuration
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new OAuth2Api(configuration);

let id: string; //The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to `-` and send the ID in the `client_id` query parameter. (default to undefined)
let jsonPatch: Array<JsonPatch>; //OAuth 2.0 Client JSON Patch Body
let clientId: string; //The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the `id` path parameter to `-` and send the client ID in this parameter. If you set `id` to another value, both must name the same client, or the request fails with `400`. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: `client_id=https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json` (optional) (default to undefined)

const { status, data } = await apiInstance.patchOAuth2Client(
    id,
    jsonPatch,
    clientId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **jsonPatch** | **Array<JsonPatch>**| OAuth 2.0 Client JSON Patch Body | |
| **id** | [**string**] | The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to &#x60;-&#x60; and send the ID in the &#x60;client_id&#x60; query parameter. | defaults to undefined|
| **clientId** | [**string**] | The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the &#x60;id&#x60; path parameter to &#x60;-&#x60; and send the client ID in this parameter. If you set &#x60;id&#x60; to another value, both must name the same client, or the request fails with &#x60;400&#x60;. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: &#x60;client_id&#x3D;https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json&#x60; | (optional) defaults to undefined|


### Return type

**OAuth2Client**

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OAuth 2.0 Client |  -  |
|**400** | The request is invalid. |  -  |
|**404** | The requested resource does not exist. |  -  |
|**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **performOAuth2DeviceVerificationFlow**
> performOAuth2DeviceVerificationFlow()

This is the device user verification endpoint. The user is redirected here when trying to log in using the device flow.  Without verifiers, the endpoint redirects to the device verification UI with a `device_challenge`. After each step of the flow (user code, login, consent), the UI\'s accept call returns a URL back to this endpoint with the matching verifier, until the device code is authorized. When the flow completes, the endpoint redirects to the device success page. Errors redirect the end-user to the error UI with `error` and `error_description` query parameters. The end-user\'s browser opens this endpoint, so don\'t call it through the Ory SDK.

### Example

```typescript
import {
    OAuth2Api,
    Configuration
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new OAuth2Api(configuration);

let userCode: string; //The user code that the device shows. The device verification UI receives it with the device challenge and can prefill its form with it. (optional) (default to undefined)
let clientId: string; //The ID of the OAuth 2.0 client. Ory adds it to the URL together with the verifiers. (optional) (default to undefined)
let deviceVerifier: string; //The device verifier. Ory adds it to the URL when the device verification UI accepts the user code. Do not set it yourself. (optional) (default to undefined)
let loginVerifier: string; //The login verifier. Ory adds it to the URL when the login UI accepts the login request. Do not set it yourself. (optional) (default to undefined)
let consentVerifier: string; //The consent verifier. Ory adds it to the URL when the consent UI accepts the consent request. Do not set it yourself. (optional) (default to undefined)

const { status, data } = await apiInstance.performOAuth2DeviceVerificationFlow(
    userCode,
    clientId,
    deviceVerifier,
    loginVerifier,
    consentVerifier
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **userCode** | [**string**] | The user code that the device shows. The device verification UI receives it with the device challenge and can prefill its form with it. | (optional) defaults to undefined|
| **clientId** | [**string**] | The ID of the OAuth 2.0 client. Ory adds it to the URL together with the verifiers. | (optional) defaults to undefined|
| **deviceVerifier** | [**string**] | The device verifier. Ory adds it to the URL when the device verification UI accepts the user code. Do not set it yourself. | (optional) defaults to undefined|
| **loginVerifier** | [**string**] | The login verifier. Ory adds it to the URL when the login UI accepts the login request. Do not set it yourself. | (optional) defaults to undefined|
| **consentVerifier** | [**string**] | The consent verifier. Ory adds it to the URL when the consent UI accepts the consent request. Do not set it yourself. | (optional) defaults to undefined|


### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**302** | A redirect to the device verification UI, the login or consent UI, the device success page, or the error UI. The &#x60;Location&#x60; header contains the URL. |  * Location - The URL to redirect the browser to. <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **rejectOAuth2ConsentRequest**
> OAuth2RedirectTo rejectOAuth2ConsentRequest()

After the end-user logged in, Ory redirects the browser to your consent UI with a `consent_challenge` query parameter. The consent UI uses the challenge to fetch the consent request, asks the end-user whether the OAuth 2.0 client that started the flow may access resources on their behalf, and then accepts or rejects the request.  A consent challenge is valid until `ttl.login_consent_request` (30 minutes by default) after the authorization request started. An expired challenge returns `401` with the error `request_unauthorized`, and an unknown challenge returns `404`.  This endpoint tells Ory that the end-user did not authorize the OAuth 2.0 client, with the reason in the request body. Send at least an empty JSON object. The response contains the URL to redirect the browser to; Ory then returns the error to the OAuth 2.0 client.  In Ory Network, the Ory Account Experience is the default consent UI.

### Example

```typescript
import {
    OAuth2Api,
    Configuration,
    RejectOAuth2Request
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new OAuth2Api(configuration);

let consentChallenge: string; //OAuth 2.0 Consent Request Challenge (default to undefined)
let rejectOAuth2Request: RejectOAuth2Request; // (optional)

const { status, data } = await apiInstance.rejectOAuth2ConsentRequest(
    consentChallenge,
    rejectOAuth2Request
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **rejectOAuth2Request** | **RejectOAuth2Request**|  | |
| **consentChallenge** | [**string**] | OAuth 2.0 Consent Request Challenge | defaults to undefined|


### Return type

**OAuth2RedirectTo**

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OAuth 2.0 Redirect Browser To |  -  |
|**400** | The request is invalid. |  -  |
|**401** | The request is not authenticated, or its credentials are invalid. |  -  |
|**404** | The requested resource does not exist. |  -  |
|**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **rejectOAuth2LoginRequest**
> OAuth2RedirectTo rejectOAuth2LoginRequest()

When an authorization code, hybrid, implicit, or device flow starts, Ory redirects the end-user\'s browser to your login UI with a `login_challenge` query parameter. The login UI uses the challenge to fetch the login request, authenticates the end-user, and then accepts or rejects the request.  A login challenge is valid until `ttl.login_consent_request` (30 minutes by default) after the authorization request started. An expired challenge returns `401` with the error `request_unauthorized`, and an unknown challenge returns `404`.  This endpoint tells Ory that the end-user did not authenticate, with the reason in the request body. Send at least an empty JSON object. The response contains the URL to redirect the browser to; Ory then returns the error to the OAuth 2.0 client.

### Example

```typescript
import {
    OAuth2Api,
    Configuration,
    RejectOAuth2Request
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new OAuth2Api(configuration);

let loginChallenge: string; //OAuth 2.0 Login Request Challenge (default to undefined)
let rejectOAuth2Request: RejectOAuth2Request; // (optional)

const { status, data } = await apiInstance.rejectOAuth2LoginRequest(
    loginChallenge,
    rejectOAuth2Request
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **rejectOAuth2Request** | **RejectOAuth2Request**|  | |
| **loginChallenge** | [**string**] | OAuth 2.0 Login Request Challenge | defaults to undefined|


### Return type

**OAuth2RedirectTo**

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OAuth 2.0 Redirect Browser To |  -  |
|**400** | The request is invalid. |  -  |
|**401** | The request is not authenticated, or its credentials are invalid. |  -  |
|**404** | The requested resource does not exist. |  -  |
|**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **rejectOAuth2LogoutRequest**
> rejectOAuth2LogoutRequest()

Tells Ory that the end-user did not confirm the logout. Ory doesn\'t change any session. No request body is required, and the response is empty: your logout UI decides where to send the end-user next.

### Example

```typescript
import {
    OAuth2Api,
    Configuration
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new OAuth2Api(configuration);

let logoutChallenge: string; //OAuth 2.0 Logout Request Challenge (default to undefined)

const { status, data } = await apiInstance.rejectOAuth2LogoutRequest(
    logoutChallenge
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **logoutChallenge** | [**string**] | OAuth 2.0 Logout Request Challenge | defaults to undefined|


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
|**204** | The request succeeded. The response has no body. |  -  |
|**401** | The request is not authenticated, or its credentials are invalid. |  -  |
|**404** | The requested resource does not exist. |  -  |
|**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **revokeOAuth2ConsentSessions**
> revokeOAuth2ConsentSessions()

This endpoint revokes consent sessions and everything issued under them: access tokens, refresh tokens, unused authorization codes, and pending device codes. The end-user must grant consent again on the next authorization request. Login sessions stay valid, and no logout notifications are sent.  Send one of these combinations of query parameters:  - `consent_request_id`, without `subject` and `client`, to revoke one consent session. - `subject` and `client` to revoke the consent sessions of a subject with one OAuth 2.0 Client. - `subject` and `all=true` to revoke all consent sessions of a subject.  Other combinations return `400`. The endpoint returns `204` even if nothing matched. When you revoke by `subject`, Ory also revokes tokens from grants that don\'t use consent: with `client`, the subject\'s tokens for that client, and with `all=true`, all of the subject\'s tokens.

### Example

```typescript
import {
    OAuth2Api,
    Configuration
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new OAuth2Api(configuration);

let subject: string; //The subject whose consent sessions should be deleted. (optional) (default to undefined)
let client: string; //If set, deletes only those consent sessions that have been granted to the specified OAuth 2.0 Client ID. (optional) (default to undefined)
let consentRequestId: string; //If set, revoke all token chains derived from this particular consent request ID. (optional) (default to undefined)
let all: boolean; //If set to `true` deletes all consent sessions by the Subject that have been granted. (optional) (default to undefined)

const { status, data } = await apiInstance.revokeOAuth2ConsentSessions(
    subject,
    client,
    consentRequestId,
    all
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **subject** | [**string**] | The subject whose consent sessions should be deleted. | (optional) defaults to undefined|
| **client** | [**string**] | If set, deletes only those consent sessions that have been granted to the specified OAuth 2.0 Client ID. | (optional) defaults to undefined|
| **consentRequestId** | [**string**] | If set, revoke all token chains derived from this particular consent request ID. | (optional) defaults to undefined|
| **all** | [**boolean**] | If set to &#x60;true&#x60; deletes all consent sessions by the Subject that have been granted. | (optional) defaults to undefined|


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
|**204** | The request succeeded. The response has no body. |  -  |
|**400** | The request is invalid. |  -  |
|**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **revokeOAuth2LoginSessions**
> revokeOAuth2LoginSessions()

This endpoint revokes login sessions, so the end-user must log in again on the next authorization request. It does not revoke any tokens.  Send `subject` to revoke all login sessions of that subject. No OpenID Connect front-channel or back-channel logout is performed in this case.  Alternatively, send `sid` to revoke one login session. If the session is remembered and not expired, Ory deletes it, sends OpenID Connect back-channel logout requests to the clients that took part in the session and have a `backchannel_logout_uri`, and ends the identity provider session that was set as `identity_provider_session_id` when the login request was accepted. Otherwise, the call does nothing. If you send both parameters, Ory uses `sid`.

### Example

```typescript
import {
    OAuth2Api,
    Configuration
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new OAuth2Api(configuration);

let subject: string; //The subject to revoke authentication sessions for. (optional) (default to undefined)
let sid: string; //The login session to revoke. (optional) (default to undefined)

const { status, data } = await apiInstance.revokeOAuth2LoginSessions(
    subject,
    sid
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **subject** | [**string**] | The subject to revoke authentication sessions for. | (optional) defaults to undefined|
| **sid** | [**string**] | The login session to revoke. | (optional) defaults to undefined|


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
|**204** | The request succeeded. The response has no body. |  -  |
|**400** | The request is invalid. |  -  |
|**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **revokeOAuth2Token**
> revokeOAuth2Token()

Revokes an access or refresh token. Revoking either token also revokes all other access and refresh tokens issued for the same authorization, including tokens issued by refreshing it. Only the client that the token was issued to can revoke it. The endpoint returns status 200 if the token is unknown, already revoked, or was issued to another client, as RFC 7009 requires. A JWT access token remains valid for resource servers that verify it without introspection until it expires.  If the endpoint returns status 503, the token may still be active. Retry the request later.  Use an OAuth 2.0 library for your programming language instead of the Ory SDK to call this endpoint. You can find libraries at https://oauth.net/code/.

### Example

```typescript
import {
    OAuth2Api,
    Configuration
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new OAuth2Api(configuration);

let token: string; //The access or refresh token to revoke. (default to undefined)
let clientAssertion: string; //A JWT signed with the client\\\'s private key, for clients that authenticate with `private_key_jwt` (RFC 7523). Its `iss` and `sub` claims are the client ID, its `jti` claim is a unique value that can be used only once, and its `exp` claim is in the future. Its `aud` claim is the issuer URL as the only value. If strict client assertion validation is turned off, `aud` can also contain the token endpoint URL. (optional) (default to undefined)
let clientAssertionType: string; //The type of `client_assertion`, for clients that authenticate with `private_key_jwt`. (optional) (default to undefined)
let clientId: string; //The ID of the OAuth 2.0 client. Required for public clients (`token_endpoint_auth_method` is `none`) and for clients that authenticate with `client_secret_post`. Clients that use `client_secret_basic` send it in the `Authorization` header instead. (optional) (default to undefined)
let clientSecret: string; //The client secret, for clients that authenticate with `client_secret_post`. (optional) (default to undefined)
let tokenTypeHint: string; //The type of the token, `access_token` or `refresh_token`. The server uses it to look up the token faster and still revokes a token of the other type. (optional) (default to undefined)

const { status, data } = await apiInstance.revokeOAuth2Token(
    token,
    clientAssertion,
    clientAssertionType,
    clientId,
    clientSecret,
    tokenTypeHint
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **token** | [**string**] | The access or refresh token to revoke. | defaults to undefined|
| **clientAssertion** | [**string**] | A JWT signed with the client\\\&#39;s private key, for clients that authenticate with &#x60;private_key_jwt&#x60; (RFC 7523). Its &#x60;iss&#x60; and &#x60;sub&#x60; claims are the client ID, its &#x60;jti&#x60; claim is a unique value that can be used only once, and its &#x60;exp&#x60; claim is in the future. Its &#x60;aud&#x60; claim is the issuer URL as the only value. If strict client assertion validation is turned off, &#x60;aud&#x60; can also contain the token endpoint URL. | (optional) defaults to undefined|
| **clientAssertionType** | [**string**] | The type of &#x60;client_assertion&#x60;, for clients that authenticate with &#x60;private_key_jwt&#x60;. | (optional) defaults to undefined|
| **clientId** | [**string**] | The ID of the OAuth 2.0 client. Required for public clients (&#x60;token_endpoint_auth_method&#x60; is &#x60;none&#x60;) and for clients that authenticate with &#x60;client_secret_post&#x60;. Clients that use &#x60;client_secret_basic&#x60; send it in the &#x60;Authorization&#x60; header instead. | (optional) defaults to undefined|
| **clientSecret** | [**string**] | The client secret, for clients that authenticate with &#x60;client_secret_post&#x60;. | (optional) defaults to undefined|
| **tokenTypeHint** | [**string**] | The type of the token, &#x60;access_token&#x60; or &#x60;refresh_token&#x60;. The server uses it to look up the token faster and still revokes a token of the other type. | (optional) defaults to undefined|


### Return type

void (empty response body)

### Authorization

[basic](../README.md#basic)

### HTTP request headers

 - **Content-Type**: application/x-www-form-urlencoded
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | The request succeeded. The response has no body. |  -  |
|**400** | The request is invalid. |  -  |
|**401** | The request is not authenticated, or its credentials are invalid. |  -  |
|**503** | The server is temporarily unable to handle the request. Retry it later. |  -  |
|**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **rotateOAuth2ClientSecret**
> OAuth2Client rotateOAuth2ClientSecret()

Rotates an OAuth 2.0 client\'s secrets. The old secret will remain valid for authentication, allowing for zero-downtime secret rotations. A new secret will be generated and returned in the response.  Up to five rotated secrets are retained. Use the `deleteRotatedOAuth2ClientSecrets` endpoint to remove old rotated secrets when they are no longer needed.  Supply `client_secret` in the request body to rotate to a specific value instead of a generated one. The request body is optional.  Only clients that use the `client_secret_basic` or `client_secret_post` authentication method can rotate their secret; for other clients, the request fails with `400`.

### Example

```typescript
import {
    OAuth2Api,
    Configuration,
    RotateOAuth2ClientSecretBody
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new OAuth2Api(configuration);

let id: string; //The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to `-` and send the ID in the `client_id` query parameter. (default to undefined)
let clientId: string; //The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the `id` path parameter to `-` and send the client ID in this parameter. If you set `id` to another value, both must name the same client, or the request fails with `400`. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: `client_id=https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json` (optional) (default to undefined)
let rotateOAuth2ClientSecretBody: RotateOAuth2ClientSecretBody; // (optional)

const { status, data } = await apiInstance.rotateOAuth2ClientSecret(
    id,
    clientId,
    rotateOAuth2ClientSecretBody
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **rotateOAuth2ClientSecretBody** | **RotateOAuth2ClientSecretBody**|  | |
| **id** | [**string**] | The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to &#x60;-&#x60; and send the ID in the &#x60;client_id&#x60; query parameter. | defaults to undefined|
| **clientId** | [**string**] | The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the &#x60;id&#x60; path parameter to &#x60;-&#x60; and send the client ID in this parameter. If you set &#x60;id&#x60; to another value, both must name the same client, or the request fails with &#x60;400&#x60;. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: &#x60;client_id&#x3D;https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json&#x60; | (optional) defaults to undefined|


### Return type

**OAuth2Client**

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OAuth 2.0 Client |  -  |
|**400** | The request is invalid. |  -  |
|**404** | The requested resource does not exist. |  -  |
|**409** | The request conflicts with an existing resource. |  -  |
|**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **setOAuth2Client**
> OAuth2Client setOAuth2Client(oAuth2Client)

Replaces an existing OAuth 2.0 Client with the payload you send. If you pass `client_secret` the secret is used, otherwise the existing secret is used. Rotated secrets will be cleared if you pass a new `client_secret`.  If set, the secret is echoed in the response. It is not possible to retrieve it later on.  To perform a seamless client secret rotation, use the `rotateOAuth2ClientSecret` endpoint instead.  Updating a client with this endpoint invalidates its registration access token for OpenID Connect Dynamic Client Registration.

### Example

```typescript
import {
    OAuth2Api,
    Configuration,
    OAuth2Client
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new OAuth2Api(configuration);

let id: string; //The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to `-` and send the ID in the `client_id` query parameter. (default to undefined)
let oAuth2Client: OAuth2Client; //OAuth 2.0 Client Request Body
let clientId: string; //The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the `id` path parameter to `-` and send the client ID in this parameter. If you set `id` to another value, both must name the same client, or the request fails with `400`. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: `client_id=https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json` (optional) (default to undefined)

const { status, data } = await apiInstance.setOAuth2Client(
    id,
    oAuth2Client,
    clientId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **oAuth2Client** | **OAuth2Client**| OAuth 2.0 Client Request Body | |
| **id** | [**string**] | The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to &#x60;-&#x60; and send the ID in the &#x60;client_id&#x60; query parameter. | defaults to undefined|
| **clientId** | [**string**] | The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the &#x60;id&#x60; path parameter to &#x60;-&#x60; and send the client ID in this parameter. If you set &#x60;id&#x60; to another value, both must name the same client, or the request fails with &#x60;400&#x60;. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: &#x60;client_id&#x3D;https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json&#x60; | (optional) defaults to undefined|


### Return type

**OAuth2Client**

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OAuth 2.0 Client |  -  |
|**400** | The request is invalid. |  -  |
|**404** | The requested resource does not exist. |  -  |
|**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **setOAuth2ClientLifespans**
> OAuth2Client setOAuth2ClientLifespans()

Replaces the token lifespans of an OAuth 2.0 client. Lifespans you omit or set to `null` use the server-wide lifespan. Other client fields don\'t change. Send at least an empty JSON object.

### Example

```typescript
import {
    OAuth2Api,
    Configuration,
    OAuth2ClientTokenLifespans
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new OAuth2Api(configuration);

let id: string; //The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to `-` and send the ID in the `client_id` query parameter. (default to undefined)
let clientId: string; //The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the `id` path parameter to `-` and send the client ID in this parameter. If you set `id` to another value, both must name the same client, or the request fails with `400`. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: `client_id=https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json` (optional) (default to undefined)
let oAuth2ClientTokenLifespans: OAuth2ClientTokenLifespans; // (optional)

const { status, data } = await apiInstance.setOAuth2ClientLifespans(
    id,
    clientId,
    oAuth2ClientTokenLifespans
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **oAuth2ClientTokenLifespans** | **OAuth2ClientTokenLifespans**|  | |
| **id** | [**string**] | The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to &#x60;-&#x60; and send the ID in the &#x60;client_id&#x60; query parameter. | defaults to undefined|
| **clientId** | [**string**] | The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the &#x60;id&#x60; path parameter to &#x60;-&#x60; and send the client ID in this parameter. If you set &#x60;id&#x60; to another value, both must name the same client, or the request fails with &#x60;400&#x60;. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: &#x60;client_id&#x3D;https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json&#x60; | (optional) defaults to undefined|


### Return type

**OAuth2Client**

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | OAuth 2.0 Client |  -  |
|**400** | The request is invalid. |  -  |
|**404** | The requested resource does not exist. |  -  |
|**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **trustOAuth2JwtGrantIssuer**
> TrustedOAuth2JwtGrantIssuer trustOAuth2JwtGrantIssuer()

Use this endpoint to trust a JWT issuer for the JSON Web Token (JWT) Profile for OAuth 2.0 Authorization Grants ([RFC 7523](https://datatracker.ietf.org/doc/html/rfc7523)). A client can then exchange a JWT assertion that this issuer signed for an access token, using the grant type `urn:ietf:params:oauth:grant-type:jwt-bearer`.  Set either `subject` or `allow_any_subject`, but not both. The public key in `jwk` must have a `kid`. Ory stores it in the JSON Web Key Set named after `issuer`. A trust relationship for the same `issuer`, `subject`, and key ID can exist only once; a second one fails with `409`.

### Example

```typescript
import {
    OAuth2Api,
    Configuration,
    TrustOAuth2JwtGrantIssuer
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new OAuth2Api(configuration);

let trustOAuth2JwtGrantIssuer: TrustOAuth2JwtGrantIssuer; // (optional)

const { status, data } = await apiInstance.trustOAuth2JwtGrantIssuer(
    trustOAuth2JwtGrantIssuer
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **trustOAuth2JwtGrantIssuer** | **TrustOAuth2JwtGrantIssuer**|  | |


### Return type

**TrustedOAuth2JwtGrantIssuer**

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**201** | OAuth2 JWT Bearer Grant Type Issuer Trust Relationship |  -  |
|**400** | The request is invalid. |  -  |
|**409** | The request conflicts with an existing resource. |  -  |
|**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

