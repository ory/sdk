# OAuth2Api

All URIs are relative to *https://playground.projects.oryapis.com*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**acceptOAuth2ConsentRequest**](OAuth2Api.md#acceptoauth2consentrequest) | **PUT** /admin/oauth2/auth/requests/consent/accept | Accept OAuth 2.0 Consent Request |
| [**acceptOAuth2LoginRequest**](OAuth2Api.md#acceptoauth2loginrequest) | **PUT** /admin/oauth2/auth/requests/login/accept | Accept OAuth 2.0 Login Request |
| [**acceptOAuth2LogoutRequest**](OAuth2Api.md#acceptoauth2logoutrequest) | **PUT** /admin/oauth2/auth/requests/logout/accept | Accept OAuth 2.0 Session Logout Request |
| [**acceptUserCodeRequest**](OAuth2Api.md#acceptusercoderequest) | **PUT** /admin/oauth2/auth/requests/device/accept | Accept OAuth 2.0 Device User Code Request |
| [**createOAuth2Client**](OAuth2Api.md#createoauth2client) | **POST** /admin/clients | Create OAuth 2.0 Client |
| [**deleteOAuth2Client**](OAuth2Api.md#deleteoauth2client) | **DELETE** /admin/clients/{id} | Delete OAuth 2.0 Client |
| [**deleteOAuth2Token**](OAuth2Api.md#deleteoauth2token) | **DELETE** /admin/oauth2/tokens | Delete All Access Tokens of an OAuth 2.0 Client |
| [**deleteRotatedOAuth2ClientSecrets**](OAuth2Api.md#deleterotatedoauth2clientsecrets) | **DELETE** /admin/clients/{id}/secrets/rotate | Delete Rotated OAuth 2.0 Client Secrets |
| [**deleteTrustedOAuth2JwtGrantIssuer**](OAuth2Api.md#deletetrustedoauth2jwtgrantissuer) | **DELETE** /admin/trust/grants/jwt-bearer/issuers/{id} | Delete Trusted OAuth2 JWT Bearer Grant Type Issuer |
| [**getOAuth2Client**](OAuth2Api.md#getoauth2client) | **GET** /admin/clients/{id} | Get an OAuth 2.0 Client |
| [**getOAuth2ConsentRequest**](OAuth2Api.md#getoauth2consentrequest) | **GET** /admin/oauth2/auth/requests/consent | Get OAuth 2.0 Consent Request |
| [**getOAuth2LoginRequest**](OAuth2Api.md#getoauth2loginrequest) | **GET** /admin/oauth2/auth/requests/login | Get OAuth 2.0 Login Request |
| [**getOAuth2LogoutRequest**](OAuth2Api.md#getoauth2logoutrequest) | **GET** /admin/oauth2/auth/requests/logout | Get OAuth 2.0 Session Logout Request |
| [**getTrustedOAuth2JwtGrantIssuer**](OAuth2Api.md#gettrustedoauth2jwtgrantissuer) | **GET** /admin/trust/grants/jwt-bearer/issuers/{id} | Get Trusted OAuth2 JWT Bearer Grant Type Issuer |
| [**introspectOAuth2Token**](OAuth2Api.md#introspectoauth2token) | **POST** /admin/oauth2/introspect | Introspect OAuth2 Access and Refresh Tokens |
| [**listOAuth2Clients**](OAuth2Api.md#listoauth2clients) | **GET** /admin/clients | List OAuth 2.0 Clients |
| [**listOAuth2ConsentSessions**](OAuth2Api.md#listoauth2consentsessions) | **GET** /admin/oauth2/auth/sessions/consent | List OAuth 2.0 Consent Sessions of a Subject |
| [**listTrustedOAuth2JwtGrantIssuers**](OAuth2Api.md#listtrustedoauth2jwtgrantissuers) | **GET** /admin/trust/grants/jwt-bearer/issuers | List Trusted OAuth2 JWT Bearer Grant Type Issuers |
| [**oAuth2Authorize**](OAuth2Api.md#oauth2authorize) | **GET** /oauth2/auth | OAuth 2.0 Authorize Endpoint |
| [**oAuth2DeviceFlow**](OAuth2Api.md#oauth2deviceflow) | **POST** /oauth2/device/auth | OAuth 2.0 Device Authorization Endpoint |
| [**oauth2TokenExchange**](OAuth2Api.md#oauth2tokenexchange) | **POST** /oauth2/token | The OAuth 2.0 Token Endpoint |
| [**patchOAuth2Client**](OAuth2Api.md#patchoauth2client) | **PATCH** /admin/clients/{id} | Patch OAuth 2.0 Client |
| [**performOAuth2DeviceVerificationFlow**](OAuth2Api.md#performoauth2deviceverificationflow) | **GET** /oauth2/device/verify | OAuth 2.0 Device Verification Endpoint |
| [**rejectOAuth2ConsentRequest**](OAuth2Api.md#rejectoauth2consentrequest) | **PUT** /admin/oauth2/auth/requests/consent/reject | Reject OAuth 2.0 Consent Request |
| [**rejectOAuth2LoginRequest**](OAuth2Api.md#rejectoauth2loginrequest) | **PUT** /admin/oauth2/auth/requests/login/reject | Reject OAuth 2.0 Login Request |
| [**rejectOAuth2LogoutRequest**](OAuth2Api.md#rejectoauth2logoutrequest) | **PUT** /admin/oauth2/auth/requests/logout/reject | Reject OAuth 2.0 Session Logout Request |
| [**revokeOAuth2ConsentSessions**](OAuth2Api.md#revokeoauth2consentsessions) | **DELETE** /admin/oauth2/auth/sessions/consent | Revoke OAuth 2.0 Consent Sessions of a Subject |
| [**revokeOAuth2LoginSessions**](OAuth2Api.md#revokeoauth2loginsessions) | **DELETE** /admin/oauth2/auth/sessions/login | Revoke OAuth 2.0 Login Sessions by Subject or Session ID |
| [**revokeOAuth2Token**](OAuth2Api.md#revokeoauth2token) | **POST** /oauth2/revoke | Revoke OAuth 2.0 Access or Refresh Token |
| [**rotateOAuth2ClientSecret**](OAuth2Api.md#rotateoauth2clientsecret) | **POST** /admin/clients/{id}/secrets/rotate | Rotate OAuth 2.0 Client Secret |
| [**setOAuth2Client**](OAuth2Api.md#setoauth2client) | **PUT** /admin/clients/{id} | Set OAuth 2.0 Client |
| [**setOAuth2ClientLifespans**](OAuth2Api.md#setoauth2clientlifespans) | **PUT** /admin/clients/{id}/lifespans | Set OAuth 2.0 Client Token Lifespans |
| [**trustOAuth2JwtGrantIssuer**](OAuth2Api.md#trustoauth2jwtgrantissuer) | **POST** /admin/trust/grants/jwt-bearer/issuers | Trust OAuth2 JWT Bearer Grant Type Issuer |



## acceptOAuth2ConsentRequest

> OAuth2RedirectTo acceptOAuth2ConsentRequest(consentChallenge, acceptOAuth2ConsentRequest)

Accept OAuth 2.0 Consent Request

After the end-user logged in, Ory redirects the browser to your consent UI with a &#x60;consent_challenge&#x60; query parameter. The consent UI uses the challenge to fetch the consent request, asks the end-user whether the OAuth 2.0 client that started the flow may access resources on their behalf, and then accepts or rejects the request.  A consent challenge is valid until &#x60;ttl.login_consent_request&#x60; (30 minutes by default) after the authorization request started. An expired challenge returns &#x60;401&#x60; with the error &#x60;request_unauthorized&#x60;, and an unknown challenge returns &#x60;404&#x60;.  This endpoint tells Ory that the end-user authorized the OAuth 2.0 client. The request body contains the granted scopes and audiences, session data for the tokens, and whether Ory should remember the consent for later requests. The response contains the URL to redirect the browser to.  In Ory Network, the Ory Account Experience is the default consent UI.

### Example

```ts
import {
  Configuration,
  OAuth2Api,
} from '@ory/client-fetch';
import type { AcceptOAuth2ConsentRequestRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: oryAccessToken
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new OAuth2Api(config);

  const body = {
    // string | OAuth 2.0 Consent Request Challenge
    consentChallenge: Yiou_TZPgW3E8p3aL7zNJWM3AOCGkqL5IOETK9cUYuLArlTFuXnrjCeud7Zo38p-,
    // AcceptOAuth2ConsentRequest (optional)
    acceptOAuth2ConsentRequest: ...,
  } satisfies AcceptOAuth2ConsentRequestRequest;

  try {
    const data = await api.acceptOAuth2ConsentRequest(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **consentChallenge** | `string` | OAuth 2.0 Consent Request Challenge | [Defaults to `undefined`] |
| **acceptOAuth2ConsentRequest** | [AcceptOAuth2ConsentRequest](AcceptOAuth2ConsentRequest.md) |  | [Optional] |

### Return type

[**OAuth2RedirectTo**](OAuth2RedirectTo.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OAuth 2.0 Redirect Browser To |  -  |
| **400** | The request is invalid. |  -  |
| **401** | The request is not authenticated, or its credentials are invalid. |  -  |
| **404** | The requested resource does not exist. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## acceptOAuth2LoginRequest

> OAuth2RedirectTo acceptOAuth2LoginRequest(loginChallenge, acceptOAuth2LoginRequest)

Accept OAuth 2.0 Login Request

When an authorization code, hybrid, implicit, or device flow starts, Ory redirects the end-user\&#39;s browser to your login UI with a &#x60;login_challenge&#x60; query parameter. The login UI uses the challenge to fetch the login request, authenticates the end-user, and then accepts or rejects the request.  A login challenge is valid until &#x60;ttl.login_consent_request&#x60; (30 minutes by default) after the authorization request started. An expired challenge returns &#x60;401&#x60; with the error &#x60;request_unauthorized&#x60;, and an unknown challenge returns &#x60;404&#x60;.  This endpoint tells Ory that the end-user authenticated. The request body contains the end-user\&#39;s ID (&#x60;subject&#x60;) and whether Ory should remember the login session in a browser cookie for later authorization requests. The response contains the URL to redirect the browser to.  Ory remembers only the subject and the authentication time with a login session. When &#x60;skip&#x60; is &#x60;true&#x60;, send &#x60;acr&#x60;, &#x60;amr&#x60;, &#x60;context&#x60;, and &#x60;force_subject_identifier&#x60; again; Ory doesn\&#39;t reuse the values of earlier logins.

### Example

```ts
import {
  Configuration,
  OAuth2Api,
} from '@ory/client-fetch';
import type { AcceptOAuth2LoginRequestRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: oryAccessToken
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new OAuth2Api(config);

  const body = {
    // string | OAuth 2.0 Login Request Challenge
    loginChallenge: GvF-I-LLmN7vHXkbvI29eI4gPsLSA2YC8ODmBOTJ9Wmqdw2moMTC_1DCPZWvdAl0,
    // AcceptOAuth2LoginRequest (optional)
    acceptOAuth2LoginRequest: ...,
  } satisfies AcceptOAuth2LoginRequestRequest;

  try {
    const data = await api.acceptOAuth2LoginRequest(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **loginChallenge** | `string` | OAuth 2.0 Login Request Challenge | [Defaults to `undefined`] |
| **acceptOAuth2LoginRequest** | [AcceptOAuth2LoginRequest](AcceptOAuth2LoginRequest.md) |  | [Optional] |

### Return type

[**OAuth2RedirectTo**](OAuth2RedirectTo.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OAuth 2.0 Redirect Browser To |  -  |
| **400** | The request is invalid. |  -  |
| **401** | The request is not authenticated, or its credentials are invalid. |  -  |
| **404** | The requested resource does not exist. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## acceptOAuth2LogoutRequest

> OAuth2RedirectTo acceptOAuth2LogoutRequest(logoutChallenge)

Accept OAuth 2.0 Session Logout Request

Confirms a logout request. The response contains a &#x60;redirect_to&#x60; URL; redirect the browser there. When the browser follows it, Ory ends the login session, notifies clients through OpenID Connect front-channel and back-channel logout, and redirects the browser to the client\&#39;s &#x60;post_logout_redirect_uri&#x60; or to the default post-logout URL. The logout challenge stays valid until &#x60;expires_at&#x60;.

### Example

```ts
import {
  Configuration,
  OAuth2Api,
} from '@ory/client-fetch';
import type { AcceptOAuth2LogoutRequestRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: oryAccessToken
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new OAuth2Api(config);

  const body = {
    // string | OAuth 2.0 Logout Request Challenge
    logoutChallenge: KHlGmYy1En25m1UTuYwwdtIRFq8gHXcdxGDDH79POY220qMiZekUi_IvwVzl8pzK,
  } satisfies AcceptOAuth2LogoutRequestRequest;

  try {
    const data = await api.acceptOAuth2LogoutRequest(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **logoutChallenge** | `string` | OAuth 2.0 Logout Request Challenge | [Defaults to `undefined`] |

### Return type

[**OAuth2RedirectTo**](OAuth2RedirectTo.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OAuth 2.0 Redirect Browser To |  -  |
| **401** | The request is not authenticated, or its credentials are invalid. |  -  |
| **404** | The requested resource does not exist. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## acceptUserCodeRequest

> OAuth2RedirectTo acceptUserCodeRequest(deviceChallenge, acceptDeviceUserCodeRequest)

Accept OAuth 2.0 Device User Code Request

Checks the user code that the end-user entered in your device verification UI. If it belongs to an active device authorization request, the response contains a &#x60;redirect_to&#x60; URL; redirect the browser there to continue with the login and consent flow for the client that started the device authorization. Ory marks the user code as used when that flow completes. An unknown or expired user code returns &#x60;400&#x60;.

### Example

```ts
import {
  Configuration,
  OAuth2Api,
} from '@ory/client-fetch';
import type { AcceptUserCodeRequestRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: oryAccessToken
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new OAuth2Api(config);

  const body = {
    // string | The `device_challenge` query parameter that Ory appended to the device verification URL.
    deviceChallenge: gGrgELxqz78zfdC8Lyp7DgJwWyHFvsNn7F19t2ASbZX7XZGlavSN4UHI-vqJUVQH,
    // AcceptDeviceUserCodeRequest (optional)
    acceptDeviceUserCodeRequest: ...,
  } satisfies AcceptUserCodeRequestRequest;

  try {
    const data = await api.acceptUserCodeRequest(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **deviceChallenge** | `string` | The &#x60;device_challenge&#x60; query parameter that Ory appended to the device verification URL. | [Defaults to `undefined`] |
| **acceptDeviceUserCodeRequest** | [AcceptDeviceUserCodeRequest](AcceptDeviceUserCodeRequest.md) |  | [Optional] |

### Return type

[**OAuth2RedirectTo**](OAuth2RedirectTo.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OAuth 2.0 Redirect Browser To |  -  |
| **400** | The request is invalid. |  -  |
| **401** | The request is not authenticated, or its credentials are invalid. |  -  |
| **404** | The requested resource does not exist. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## createOAuth2Client

> OAuth2Client createOAuth2Client(oAuth2Client)

Create OAuth 2.0 Client

Create a new OAuth 2.0 client. If you pass &#x60;client_secret&#x60; the secret is used, otherwise a random secret is generated. The secret is echoed in the response. It is not possible to retrieve it later on.  The response also contains a registration access token for the OpenID Connect Dynamic Client Registration endpoints. If a client with the same ID exists, or was deleted a short time ago, the request fails with &#x60;409&#x60;.

### Example

```ts
import {
  Configuration,
  OAuth2Api,
} from '@ory/client-fetch';
import type { CreateOAuth2ClientRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: oryAccessToken
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new OAuth2Api(config);

  const body = {
    // OAuth2Client | OAuth 2.0 Client Request Body
    oAuth2Client: ...,
  } satisfies CreateOAuth2ClientRequest;

  try {
    const data = await api.createOAuth2Client(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **oAuth2Client** | [OAuth2Client](OAuth2Client.md) | OAuth 2.0 Client Request Body | |

### Return type

[**OAuth2Client**](OAuth2Client.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | OAuth 2.0 Client |  -  |
| **400** | The request is invalid. |  -  |
| **409** | The request conflicts with an existing resource. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## deleteOAuth2Client

> deleteOAuth2Client(id, clientId)

Delete OAuth 2.0 Client

Deletes an OAuth 2.0 client and the data that belongs to it, such as its tokens and consent sessions. Deleting a client that does not exist fails with &#x60;404&#x60;. The client ID stays reserved for a short time after the deletion; creating a client with that ID during this time fails with &#x60;409&#x60;.

### Example

```ts
import {
  Configuration,
  OAuth2Api,
} from '@ory/client-fetch';
import type { DeleteOAuth2ClientRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: oryAccessToken
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new OAuth2Api(config);

  const body = {
    // string | The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to `-` and send the ID in the `client_id` query parameter.
    id: f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c,
    // string | The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the `id` path parameter to `-` and send the client ID in this parameter. If you set `id` to another value, both must name the same client, or the request fails with `400`. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: `client_id=https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json` (optional)
    clientId: https://app.example.com/oauth2/client-metadata.json,
  } satisfies DeleteOAuth2ClientRequest;

  try {
    const data = await api.deleteOAuth2Client(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `string` | The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to &#x60;-&#x60; and send the ID in the &#x60;client_id&#x60; query parameter. | [Defaults to `undefined`] |
| **clientId** | `string` | The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the &#x60;id&#x60; path parameter to &#x60;-&#x60; and send the client ID in this parameter. If you set &#x60;id&#x60; to another value, both must name the same client, or the request fails with &#x60;400&#x60;. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: &#x60;client_id&#x3D;https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json&#x60; | [Optional] [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | The request succeeded. The response has no body. |  -  |
| **400** | The request is invalid. |  -  |
| **404** | The requested resource does not exist. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## deleteOAuth2Token

> deleteOAuth2Token(clientId)

Delete All Access Tokens of an OAuth 2.0 Client

Deletes all access tokens issued to the OAuth 2.0 client. Refresh tokens are not deleted, so the client can still use them to get new access tokens. To revoke a client\&#39;s tokens completely, revoke its refresh tokens or its consent sessions. JWT access tokens remain valid for resource servers that verify them without introspection until they expire. The endpoint returns status 204 even if the client has no access tokens.

### Example

```ts
import {
  Configuration,
  OAuth2Api,
} from '@ory/client-fetch';
import type { DeleteOAuth2TokenRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: oryAccessToken
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new OAuth2Api(config);

  const body = {
    // string | OAuth 2.0 Client ID
    clientId: f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c,
  } satisfies DeleteOAuth2TokenRequest;

  try {
    const data = await api.deleteOAuth2Token(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **clientId** | `string` | OAuth 2.0 Client ID | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | The request succeeded. The response has no body. |  -  |
| **400** | The request is invalid. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## deleteRotatedOAuth2ClientSecrets

> OAuth2Client deleteRotatedOAuth2ClientSecrets(id, clientId)

Delete Rotated OAuth 2.0 Client Secrets

Removes all rotated secrets from an OAuth 2.0 client. This should be called after all services have been updated to use the new secret and the old secrets are no longer needed.  Only clients that use the &#x60;client_secret_basic&#x60; or &#x60;client_secret_post&#x60; authentication method have rotated secrets; for other clients, the request fails with &#x60;400&#x60;.

### Example

```ts
import {
  Configuration,
  OAuth2Api,
} from '@ory/client-fetch';
import type { DeleteRotatedOAuth2ClientSecretsRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: oryAccessToken
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new OAuth2Api(config);

  const body = {
    // string | The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to `-` and send the ID in the `client_id` query parameter.
    id: f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c,
    // string | The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the `id` path parameter to `-` and send the client ID in this parameter. If you set `id` to another value, both must name the same client, or the request fails with `400`. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: `client_id=https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json` (optional)
    clientId: https://app.example.com/oauth2/client-metadata.json,
  } satisfies DeleteRotatedOAuth2ClientSecretsRequest;

  try {
    const data = await api.deleteRotatedOAuth2ClientSecrets(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `string` | The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to &#x60;-&#x60; and send the ID in the &#x60;client_id&#x60; query parameter. | [Defaults to `undefined`] |
| **clientId** | `string` | The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the &#x60;id&#x60; path parameter to &#x60;-&#x60; and send the client ID in this parameter. If you set &#x60;id&#x60; to another value, both must name the same client, or the request fails with &#x60;400&#x60;. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: &#x60;client_id&#x3D;https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json&#x60; | [Optional] [Defaults to `undefined`] |

### Return type

[**OAuth2Client**](OAuth2Client.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OAuth 2.0 Client |  -  |
| **400** | The request is invalid. |  -  |
| **404** | The requested resource does not exist. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## deleteTrustedOAuth2JwtGrantIssuer

> deleteTrustedOAuth2JwtGrantIssuer(id)

Delete Trusted OAuth2 JWT Bearer Grant Type Issuer

Use this endpoint to delete a trust relationship of the JWT bearer grant. The ID is the one returned when you created the trust relationship.

### Example

```ts
import {
  Configuration,
  OAuth2Api,
} from '@ory/client-fetch';
import type { DeleteTrustedOAuth2JwtGrantIssuerRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: oryAccessToken
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new OAuth2Api(config);

  const body = {
    // string | The ID of the trust relationship.
    id: c7e2a9d4-5b1f-4e8a-a3c6-9d0b2f4e6a81,
  } satisfies DeleteTrustedOAuth2JwtGrantIssuerRequest;

  try {
    const data = await api.deleteTrustedOAuth2JwtGrantIssuer(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `string` | The ID of the trust relationship. | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | The request succeeded. The response has no body. |  -  |
| **400** | The request is invalid. |  -  |
| **404** | The requested resource does not exist. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getOAuth2Client

> OAuth2Client getOAuth2Client(id, clientId)

Get an OAuth 2.0 Client

Get an OAuth 2.0 client by its ID. This endpoint never returns the client secret.

### Example

```ts
import {
  Configuration,
  OAuth2Api,
} from '@ory/client-fetch';
import type { GetOAuth2ClientRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: oryAccessToken
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new OAuth2Api(config);

  const body = {
    // string | The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to `-` and send the ID in the `client_id` query parameter.
    id: f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c,
    // string | The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the `id` path parameter to `-` and send the client ID in this parameter. If you set `id` to another value, both must name the same client, or the request fails with `400`. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: `client_id=https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json` (optional)
    clientId: https://app.example.com/oauth2/client-metadata.json,
  } satisfies GetOAuth2ClientRequest;

  try {
    const data = await api.getOAuth2Client(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `string` | The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to &#x60;-&#x60; and send the ID in the &#x60;client_id&#x60; query parameter. | [Defaults to `undefined`] |
| **clientId** | `string` | The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the &#x60;id&#x60; path parameter to &#x60;-&#x60; and send the client ID in this parameter. If you set &#x60;id&#x60; to another value, both must name the same client, or the request fails with &#x60;400&#x60;. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: &#x60;client_id&#x3D;https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json&#x60; | [Optional] [Defaults to `undefined`] |

### Return type

[**OAuth2Client**](OAuth2Client.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OAuth 2.0 Client |  -  |
| **400** | The request is invalid. |  -  |
| **404** | The requested resource does not exist. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getOAuth2ConsentRequest

> OAuth2ConsentRequest getOAuth2ConsentRequest(consentChallenge)

Get OAuth 2.0 Consent Request

After the end-user logged in, Ory redirects the browser to your consent UI with a &#x60;consent_challenge&#x60; query parameter. The consent UI uses the challenge to fetch the consent request, asks the end-user whether the OAuth 2.0 client that started the flow may access resources on their behalf, and then accepts or rejects the request.  A consent challenge is valid until &#x60;ttl.login_consent_request&#x60; (30 minutes by default) after the authorization request started. An expired challenge returns &#x60;401&#x60; with the error &#x60;request_unauthorized&#x60;, and an unknown challenge returns &#x60;404&#x60;.  In Ory Network, the Ory Account Experience is the default consent UI.

### Example

```ts
import {
  Configuration,
  OAuth2Api,
} from '@ory/client-fetch';
import type { GetOAuth2ConsentRequestRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: oryAccessToken
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new OAuth2Api(config);

  const body = {
    // string | OAuth 2.0 Consent Request Challenge
    consentChallenge: Yiou_TZPgW3E8p3aL7zNJWM3AOCGkqL5IOETK9cUYuLArlTFuXnrjCeud7Zo38p-,
  } satisfies GetOAuth2ConsentRequestRequest;

  try {
    const data = await api.getOAuth2ConsentRequest(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **consentChallenge** | `string` | OAuth 2.0 Consent Request Challenge | [Defaults to `undefined`] |

### Return type

[**OAuth2ConsentRequest**](OAuth2ConsentRequest.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Contains information on an ongoing consent request. |  -  |
| **400** | The request is invalid. |  -  |
| **401** | The request is not authenticated, or its credentials are invalid. |  -  |
| **404** | The requested resource does not exist. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getOAuth2LoginRequest

> OAuth2LoginRequest getOAuth2LoginRequest(loginChallenge)

Get OAuth 2.0 Login Request

When an authorization code, hybrid, implicit, or device flow starts, Ory redirects the end-user\&#39;s browser to your login UI with a &#x60;login_challenge&#x60; query parameter. The login UI uses the challenge to fetch the login request, authenticates the end-user, and then accepts or rejects the request.  A login challenge is valid until &#x60;ttl.login_consent_request&#x60; (30 minutes by default) after the authorization request started. An expired challenge returns &#x60;401&#x60; with the error &#x60;request_unauthorized&#x60;, and an unknown challenge returns &#x60;404&#x60;.  In Ory Network, the Ory Account Experience is the default login UI.

### Example

```ts
import {
  Configuration,
  OAuth2Api,
} from '@ory/client-fetch';
import type { GetOAuth2LoginRequestRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: oryAccessToken
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new OAuth2Api(config);

  const body = {
    // string | OAuth 2.0 Login Request Challenge
    loginChallenge: GvF-I-LLmN7vHXkbvI29eI4gPsLSA2YC8ODmBOTJ9Wmqdw2moMTC_1DCPZWvdAl0,
  } satisfies GetOAuth2LoginRequestRequest;

  try {
    const data = await api.getOAuth2LoginRequest(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **loginChallenge** | `string` | OAuth 2.0 Login Request Challenge | [Defaults to `undefined`] |

### Return type

[**OAuth2LoginRequest**](OAuth2LoginRequest.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Contains information on an ongoing login request. |  -  |
| **400** | The request is invalid. |  -  |
| **401** | The request is not authenticated, or its credentials are invalid. |  -  |
| **404** | The requested resource does not exist. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getOAuth2LogoutRequest

> OAuth2LogoutRequest getOAuth2LogoutRequest(logoutChallenge)

Get OAuth 2.0 Session Logout Request

Returns the logout request identified by the &#x60;logout_challenge&#x60; query parameter that Ory appended to the URL of your logout UI. Use it to show the end-user which session ends and which client asked for it.

### Example

```ts
import {
  Configuration,
  OAuth2Api,
} from '@ory/client-fetch';
import type { GetOAuth2LogoutRequestRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: oryAccessToken
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new OAuth2Api(config);

  const body = {
    // string | OAuth 2.0 Logout Request Challenge
    logoutChallenge: KHlGmYy1En25m1UTuYwwdtIRFq8gHXcdxGDDH79POY220qMiZekUi_IvwVzl8pzK,
  } satisfies GetOAuth2LogoutRequestRequest;

  try {
    const data = await api.getOAuth2LogoutRequest(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **logoutChallenge** | `string` | OAuth 2.0 Logout Request Challenge | [Defaults to `undefined`] |

### Return type

[**OAuth2LogoutRequest**](OAuth2LogoutRequest.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Contains information about an ongoing logout request. |  -  |
| **401** | The request is not authenticated, or its credentials are invalid. |  -  |
| **404** | The requested resource does not exist. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getTrustedOAuth2JwtGrantIssuer

> TrustedOAuth2JwtGrantIssuer getTrustedOAuth2JwtGrantIssuer(id)

Get Trusted OAuth2 JWT Bearer Grant Type Issuer

Use this endpoint to get a trust relationship of the JWT bearer grant. The ID is the one returned when you created the trust relationship.

### Example

```ts
import {
  Configuration,
  OAuth2Api,
} from '@ory/client-fetch';
import type { GetTrustedOAuth2JwtGrantIssuerRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: oryAccessToken
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new OAuth2Api(config);

  const body = {
    // string | The ID of the trust relationship.
    id: c7e2a9d4-5b1f-4e8a-a3c6-9d0b2f4e6a81,
  } satisfies GetTrustedOAuth2JwtGrantIssuerRequest;

  try {
    const data = await api.getTrustedOAuth2JwtGrantIssuer(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `string` | The ID of the trust relationship. | [Defaults to `undefined`] |

### Return type

[**TrustedOAuth2JwtGrantIssuer**](TrustedOAuth2JwtGrantIssuer.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OAuth2 JWT Bearer Grant Type Issuer Trust Relationship |  -  |
| **400** | The request is invalid. |  -  |
| **404** | The requested resource does not exist. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## introspectOAuth2Token

> IntrospectedOAuth2Token introspectOAuth2Token(token, scope, tokenTypeHint)

Introspect OAuth2 Access and Refresh Tokens

Checks whether an access or refresh token is active, that is, neither expired nor revoked, and returns its metadata. An inactive or unknown token returns status 200 with &#x60;{\&quot;active\&quot;: false}&#x60;. You can add data to the &#x60;ext&#x60; field by setting &#x60;session.access_token&#x60; when you accept the consent request.

### Example

```ts
import {
  Configuration,
  OAuth2Api,
} from '@ory/client-fetch';
import type { IntrospectOAuth2TokenRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: oryAccessToken
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new OAuth2Api(config);

  const body = {
    // string | The string value of the token. For access tokens, this is the \\\"access_token\\\" value returned from the token endpoint defined in OAuth 2.0. For refresh tokens, this is the \\\"refresh_token\\\" value returned.
    token: token_example,
    // string | Space-delimited scopes that the token must have. If the token lacks any of them, `active` is `false`. (optional)
    scope: scope_example,
    // string | The type of the token, `access_token` or `refresh_token`. The server uses it to look up the token faster and still introspects a token of the other type. (optional)
    tokenTypeHint: tokenTypeHint_example,
  } satisfies IntrospectOAuth2TokenRequest;

  try {
    const data = await api.introspectOAuth2Token(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **token** | `string` | The string value of the token. For access tokens, this is the \\\&quot;access_token\\\&quot; value returned from the token endpoint defined in OAuth 2.0. For refresh tokens, this is the \\\&quot;refresh_token\\\&quot; value returned. | [Defaults to `undefined`] |
| **scope** | `string` | Space-delimited scopes that the token must have. If the token lacks any of them, &#x60;active&#x60; is &#x60;false&#x60;. | [Optional] [Defaults to `undefined`] |
| **tokenTypeHint** | `string` | The type of the token, &#x60;access_token&#x60; or &#x60;refresh_token&#x60;. The server uses it to look up the token faster and still introspects a token of the other type. | [Optional] [Defaults to `undefined`] |

### Return type

[**IntrospectedOAuth2Token**](IntrospectedOAuth2Token.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: `application/x-www-form-urlencoded`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The session data of an access or refresh token as specified by [IETF RFC 7662](https://tools.ietf.org/html/rfc7662). |  -  |
| **400** | The request is invalid. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listOAuth2Clients

> Array&lt;OAuth2Client&gt; listOAuth2Clients(pageSize, pageToken, clientName, owner)

List OAuth 2.0 Clients

Lists the OAuth 2.0 clients, ordered by client ID. The response never includes client secrets.  The list is paginated: it returns up to &#x60;page_size&#x60; clients, 100 by default and at most 500. Follow the &#x60;next&#x60; link in the &#x60;Link&#x60; response header to get the next page.

### Example

```ts
import {
  Configuration,
  OAuth2Api,
} from '@ory/client-fetch';
import type { ListOAuth2ClientsRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: oryAccessToken
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new OAuth2Api(config);

  const body = {
    // number | The number of items per page. Values above the maximum are reduced to the maximum. For details on pagination, see the [pagination documentation](https://www.ory.com/docs/ecosystem/api-design#pagination). (optional)
    pageSize: 789,
    // string | The `page_token` of the `next` link in the `Link` header of the previous page. Omit it to get the first page. (optional)
    pageToken: pageToken_example,
    // string | Only return clients whose `client_name` is exactly this value.  URL-encoded in the query: `client_name=Example%20App` (optional)
    clientName: Example App,
    // string | Only return clients whose `owner` is exactly this value. (optional)
    owner: example-org,
  } satisfies ListOAuth2ClientsRequest;

  try {
    const data = await api.listOAuth2Clients(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **pageSize** | `number` | The number of items per page. Values above the maximum are reduced to the maximum. For details on pagination, see the [pagination documentation](https://www.ory.com/docs/ecosystem/api-design#pagination). | [Optional] [Defaults to `100`] |
| **pageToken** | `string` | The &#x60;page_token&#x60; of the &#x60;next&#x60; link in the &#x60;Link&#x60; header of the previous page. Omit it to get the first page. | [Optional] [Defaults to `undefined`] |
| **clientName** | `string` | Only return clients whose &#x60;client_name&#x60; is exactly this value.  URL-encoded in the query: &#x60;client_name&#x3D;Example%20App&#x60; | [Optional] [Defaults to `undefined`] |
| **owner** | `string` | Only return clients whose &#x60;owner&#x60; is exactly this value. | [Optional] [Defaults to `undefined`] |

### Return type

[**Array&lt;OAuth2Client&gt;**](OAuth2Client.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Paginated OAuth2 Client List Response |  * link - Links to the first page and, except on the last page, to the next page. For example, for the client list:  &lt;/admin/clients?page_size&#x3D;50&amp;page_token&#x3D;...&gt;; rel&#x3D;\&quot;first\&quot;,&lt;/admin/clients?page_size&#x3D;50&amp;page_token&#x3D;...&gt;; rel&#x3D;\&quot;next\&quot;  To get the next page, request the &#x60;next&#x60; link or pass its &#x60;page_token&#x60;. <br>  |
| **400** | The request is invalid. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listOAuth2ConsentSessions

> Array&lt;OAuth2ConsentSession&gt; listOAuth2ConsentSessions(subject, pageSize, pageToken, loginSessionId)

List OAuth 2.0 Consent Sessions of a Subject

This endpoint lists the consent sessions that a subject granted, with the client and the granted scopes and audiences. The list includes consent sessions granted without &#x60;remember&#x60;. It excludes authorizations in which consent was skipped, consent sessions whose &#x60;remember_for&#x60; has elapsed, and consent sessions of deleted clients. If the subject is unknown or has not granted any consent yet, the endpoint returns an empty JSON array.  The results are paginated: follow the &#x60;next&#x60; link in the &#x60;Link&#x60; header until it is absent. A page can contain fewer items than &#x60;page_size&#x60;.

### Example

```ts
import {
  Configuration,
  OAuth2Api,
} from '@ory/client-fetch';
import type { ListOAuth2ConsentSessionsRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: oryAccessToken
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new OAuth2Api(config);

  const body = {
    // string | The subject to list the consent sessions for.
    subject: d7ef54b1-ec15-46e6-bccb-524b82c035e6,
    // number | The number of items per page. Values above the maximum are reduced to the maximum. For details on pagination, see the [pagination documentation](https://www.ory.com/docs/ecosystem/api-design#pagination). (optional)
    pageSize: 789,
    // string | The `page_token` of the `next` link in the `Link` header of the previous page. Omit it to get the first page. (optional)
    pageToken: pageToken_example,
    // string | The login session id to list the consent sessions for. (optional)
    loginSessionId: 3f1b5d7e-9a2c-4b6d-8e0f-1a3c5e7b9d2f,
  } satisfies ListOAuth2ConsentSessionsRequest;

  try {
    const data = await api.listOAuth2ConsentSessions(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **subject** | `string` | The subject to list the consent sessions for. | [Defaults to `undefined`] |
| **pageSize** | `number` | The number of items per page. Values above the maximum are reduced to the maximum. For details on pagination, see the [pagination documentation](https://www.ory.com/docs/ecosystem/api-design#pagination). | [Optional] [Defaults to `100`] |
| **pageToken** | `string` | The &#x60;page_token&#x60; of the &#x60;next&#x60; link in the &#x60;Link&#x60; header of the previous page. Omit it to get the first page. | [Optional] [Defaults to `undefined`] |
| **loginSessionId** | `string` | The login session id to list the consent sessions for. | [Optional] [Defaults to `undefined`] |

### Return type

[**Array&lt;OAuth2ConsentSession&gt;**](OAuth2ConsentSession.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Paginated OAuth 2.0 Consent Session List Response |  * link - Links to the first page and, except on the last page, to the next page. For example, for the client list:  &lt;/admin/clients?page_size&#x3D;50&amp;page_token&#x3D;...&gt;; rel&#x3D;\&quot;first\&quot;,&lt;/admin/clients?page_size&#x3D;50&amp;page_token&#x3D;...&gt;; rel&#x3D;\&quot;next\&quot;  To get the next page, request the &#x60;next&#x60; link or pass its &#x60;page_token&#x60;. <br>  |
| **400** | The request is invalid. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listTrustedOAuth2JwtGrantIssuers

> Array&lt;TrustedOAuth2JwtGrantIssuer&gt; listTrustedOAuth2JwtGrantIssuers(pageSize, pageToken, issuer)

List Trusted OAuth2 JWT Bearer Grant Type Issuers

Use this endpoint to list the trust relationships of the JWT bearer grant, including expired ones, which stay until you delete them. The list is paginated: follow the &#x60;next&#x60; link in the &#x60;Link&#x60; response header to get the next page.

### Example

```ts
import {
  Configuration,
  OAuth2Api,
} from '@ory/client-fetch';
import type { ListTrustedOAuth2JwtGrantIssuersRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: oryAccessToken
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new OAuth2Api(config);

  const body = {
    // number | The number of items per page. Values above the maximum are reduced to the maximum. For details on pagination, see the [pagination documentation](https://www.ory.com/docs/ecosystem/api-design#pagination). (optional)
    pageSize: 789,
    // string | The `page_token` of the `next` link in the `Link` header of the previous page. Omit it to get the first page. (optional)
    pageToken: pageToken_example,
    // string | If set, only trust relationships with this issuer are returned.  URL-encoded in the query: `issuer=https%3A%2F%2Fjwt-idp.example.com` (optional)
    issuer: https://jwt-idp.example.com,
  } satisfies ListTrustedOAuth2JwtGrantIssuersRequest;

  try {
    const data = await api.listTrustedOAuth2JwtGrantIssuers(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **pageSize** | `number` | The number of items per page. Values above the maximum are reduced to the maximum. For details on pagination, see the [pagination documentation](https://www.ory.com/docs/ecosystem/api-design#pagination). | [Optional] [Defaults to `100`] |
| **pageToken** | `string` | The &#x60;page_token&#x60; of the &#x60;next&#x60; link in the &#x60;Link&#x60; header of the previous page. Omit it to get the first page. | [Optional] [Defaults to `undefined`] |
| **issuer** | `string` | If set, only trust relationships with this issuer are returned.  URL-encoded in the query: &#x60;issuer&#x3D;https%3A%2F%2Fjwt-idp.example.com&#x60; | [Optional] [Defaults to `undefined`] |

### Return type

[**Array&lt;TrustedOAuth2JwtGrantIssuer&gt;**](TrustedOAuth2JwtGrantIssuer.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Paginated Trust Relationship List Response |  * link - Links to the first page and, except on the last page, to the next page. For example, for the client list:  &lt;/admin/clients?page_size&#x3D;50&amp;page_token&#x3D;...&gt;; rel&#x3D;\&quot;first\&quot;,&lt;/admin/clients?page_size&#x3D;50&amp;page_token&#x3D;...&gt;; rel&#x3D;\&quot;next\&quot;  To get the next page, request the &#x60;next&#x60; link or pass its &#x60;page_token&#x60;. <br>  |
| **400** | The request is invalid. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## oAuth2Authorize

> string oAuth2Authorize(resource, responseType, clientId, redirectUri, scope, state, nonce, codeChallenge, codeChallengeMethod, responseMode, audience, prompt, maxAge, idTokenHint, loginHint, acrValues, uiLocales, display, request, requestUri, identitySchema)

OAuth 2.0 Authorize Endpoint

Use an OAuth 2.0 and OpenID Connect library for your programming language instead of the Ory SDK to call this endpoint. You can find libraries at https://oauth.net/code/. The SDK includes this endpoint only for technical reasons.  Errors are returned to the client\&#39;s &#x60;redirect_uri&#x60; as &#x60;error&#x60; and &#x60;error_description&#x60; parameters. If the request has no valid redirect URI, the end-user is redirected to the error UI instead. The endpoint also accepts the parameters as a form-encoded POST request.

### Example

```ts
import {
  Configuration,
  OAuth2Api,
} from '@ory/client-fetch';
import type { OAuth2AuthorizeRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const api = new OAuth2Api();

  const body = {
    // Array<string> | An RFC 8707 resource indicator, repeated for several resources. When resource indicators are enabled (`feature_flags.resource_indicators_enabled`), each value must be an absolute URI without a fragment that exactly matches an entry in the client\'s `audience` list; otherwise, the request fails with `invalid_target`. The consent request lists the requested resources. When resource indicators are disabled, the parameter is ignored.  URL-encoded in the query: `resource=https%3A%2F%2Fapi.example.com` (optional)
    resource: ["https://api.example.com"],
    // string | The response type determines the flow. Required. `code` starts the authorization code flow. The values `id_token`, `token`, and their space-delimited combinations with `code` start the implicit and hybrid flows, which require the client to have the `implicit` grant type. (optional)
    responseType: code,
    // string | The ID of the OAuth 2.0 client. Required. (optional)
    clientId: f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c,
    // string | The URL to send the authorization response to. It must exactly match one of the client\'s `redirect_uris`. Required for OpenID Connect requests and for clients with more than one redirect URI. A loopback redirect URI (`http://127.0.0.1` or `http://[::1]`) matches any port.  URL-encoded in the query: `redirect_uri=https%3A%2F%2Fapp.example.com%2Foauth2%2Fcallback` (optional)
    redirectUri: https://app.example.com/oauth2/callback,
    // string | The space-delimited scopes the client requests. Each scope must be allowed for the client. `openid` makes the request an OpenID Connect request, and `offline_access` or `offline` requests a refresh token.  URL-encoded in the query: `scope=openid%20offline_access` (optional)
    scope: openid offline_access,
    // string | An opaque value that the authorization response returns unchanged, to protect against cross-site request forgery. Required. It must be at least 8 characters long. (optional)
    state: af0ifjsldkj,
    // string | A value that the ID token returns unchanged, to protect against replay attacks. Required for the implicit and hybrid flows that return an ID token. It must be at least 8 characters long. (optional)
    nonce: n-0S6_WzA2Mj,
    // string | The PKCE code challenge (RFC 7636), derived from the `code_verifier` that the client sends to the token endpoint. With `S256`, it is the SHA-256 hash of the verifier, base64url-encoded without padding. With `plain`, it is the verifier itself. Required when the server or the client enforces PKCE. (optional)
    codeChallenge: mDapWxPQskVIZyQvWwTeLPJ040lc5ffVvyNOCDaFKfU,
    // string | The PKCE code challenge method. Use `S256`. `plain` works only if the server allows it, as `code_challenge_methods_supported` in the discovery document shows. (optional)
    codeChallengeMethod: S256,
    // string | How the authorization response is returned to the redirect URI: `query`, `fragment`, or `form_post`. The default is `query` for `response_type=code` and `fragment` for all other response types. (optional)
    responseMode: query,
    // string | The audiences the client requests for the access token, space-delimited or as a repeated parameter. Each audience must match an entry in the client\'s `audience` list. A URL also matches an entry with the same scheme and host whose path is a prefix of its path.  URL-encoded in the query: `audience=https%3A%2F%2Fapi.example.com` (optional)
    audience: https://api.example.com,
    // string | Space-delimited values that control the login and consent screens: `none` fails instead of showing a screen, `login` and `select_account` show the login screen even if the end-user is logged in, `consent` shows the consent screen even if the end-user consented before, and `registration` shows the registration screen instead of the login screen if a registration URL is configured. (optional)
    prompt: login,
    // number | The maximum time in seconds since the end-user last authenticated. If it is older, the end-user must log in again. (optional)
    maxAge: 3600,
    // string | A previously issued ID token of the end-user. If the end-user is logged in as another subject, the request fails with `login_required`. (optional)
    idTokenHint: eyJhbGciOiJSUzI1NiIsImtpZCI6ImIyYjZj…,
    // string | A hint about the end-user\'s login identifier, such as an email address. The login UI receives it in the login request\'s `oidc_context`.  URL-encoded in the query: `login_hint=jane.doe%40example.com` (optional)
    loginHint: jane.doe@example.com,
    // string | Space-delimited Authentication Context Class Reference values that the client requests, in order of preference. The login UI receives them in the login request\'s `oidc_context`. (optional)
    acrValues: aal2,
    // string | The end-user\'s preferred languages for the login and consent screens, as space-delimited BCP 47 language tags in order of preference. The login UI receives them in the login request\'s `oidc_context`.  URL-encoded in the query: `ui_locales=de-DE%20en` (optional)
    uiLocales: de-DE en,
    // string | How the login and consent screens are displayed: `page`, `popup`, `touch`, or `wap`. The login UI receives it in the login request\'s `oidc_context`. (optional)
    display: page,
    // string | A request object (OpenID Connect Core 1.0, Section 6): a JWT whose claims are authorization request parameters. Its claims override the query parameters of the same name. It is used only if `scope` in the query contains `openid`, and the client must have `jwks` or `jwks_uri` set. It must be signed with the client\'s key using RS256, RS384, RS512, PS256, PS384, PS512, ES256, ES384, ES512, ML-DSA-44, ML-DSA-65, or ML-DSA-87, or the algorithm in the client\'s `request_object_signing_alg`. A build with the FIPS 140-3 Go Cryptographic Module v1.0.0 does not support ML-DSA. `none` is accepted for unsigned request objects. (optional)
    request: eyJhbGciOiJSUzI1NiIsImtpZCI6ImMxZTNh…,
    // string | The URL of a request object, which Ory fetches. It must be one of the client\'s `request_uris`, and it is used only if `scope` contains `openid`.  URL-encoded in the query: `request_uri=https%3A%2F%2Fapp.example.com%2Foauth2%2Frequest.jwt` (optional)
    requestUri: https://app.example.com/oauth2/request.jwt,
    // string | The ID of the identity schema to use on the login or registration screen. It is passed to the login UI. (optional)
    identitySchema: customer,
  } satisfies OAuth2AuthorizeRequest;

  try {
    const data = await api.oAuth2Authorize(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **resource** | `Array<string>` | An RFC 8707 resource indicator, repeated for several resources. When resource indicators are enabled (&#x60;feature_flags.resource_indicators_enabled&#x60;), each value must be an absolute URI without a fragment that exactly matches an entry in the client\&#39;s &#x60;audience&#x60; list; otherwise, the request fails with &#x60;invalid_target&#x60;. The consent request lists the requested resources. When resource indicators are disabled, the parameter is ignored.  URL-encoded in the query: &#x60;resource&#x3D;https%3A%2F%2Fapi.example.com&#x60; | [Optional] |
| **responseType** | `string` | The response type determines the flow. Required. &#x60;code&#x60; starts the authorization code flow. The values &#x60;id_token&#x60;, &#x60;token&#x60;, and their space-delimited combinations with &#x60;code&#x60; start the implicit and hybrid flows, which require the client to have the &#x60;implicit&#x60; grant type. | [Optional] [Defaults to `undefined`] |
| **clientId** | `string` | The ID of the OAuth 2.0 client. Required. | [Optional] [Defaults to `undefined`] |
| **redirectUri** | `string` | The URL to send the authorization response to. It must exactly match one of the client\&#39;s &#x60;redirect_uris&#x60;. Required for OpenID Connect requests and for clients with more than one redirect URI. A loopback redirect URI (&#x60;http://127.0.0.1&#x60; or &#x60;http://[::1]&#x60;) matches any port.  URL-encoded in the query: &#x60;redirect_uri&#x3D;https%3A%2F%2Fapp.example.com%2Foauth2%2Fcallback&#x60; | [Optional] [Defaults to `undefined`] |
| **scope** | `string` | The space-delimited scopes the client requests. Each scope must be allowed for the client. &#x60;openid&#x60; makes the request an OpenID Connect request, and &#x60;offline_access&#x60; or &#x60;offline&#x60; requests a refresh token.  URL-encoded in the query: &#x60;scope&#x3D;openid%20offline_access&#x60; | [Optional] [Defaults to `undefined`] |
| **state** | `string` | An opaque value that the authorization response returns unchanged, to protect against cross-site request forgery. Required. It must be at least 8 characters long. | [Optional] [Defaults to `undefined`] |
| **nonce** | `string` | A value that the ID token returns unchanged, to protect against replay attacks. Required for the implicit and hybrid flows that return an ID token. It must be at least 8 characters long. | [Optional] [Defaults to `undefined`] |
| **codeChallenge** | `string` | The PKCE code challenge (RFC 7636), derived from the &#x60;code_verifier&#x60; that the client sends to the token endpoint. With &#x60;S256&#x60;, it is the SHA-256 hash of the verifier, base64url-encoded without padding. With &#x60;plain&#x60;, it is the verifier itself. Required when the server or the client enforces PKCE. | [Optional] [Defaults to `undefined`] |
| **codeChallengeMethod** | `string` | The PKCE code challenge method. Use &#x60;S256&#x60;. &#x60;plain&#x60; works only if the server allows it, as &#x60;code_challenge_methods_supported&#x60; in the discovery document shows. | [Optional] [Defaults to `undefined`] |
| **responseMode** | `string` | How the authorization response is returned to the redirect URI: &#x60;query&#x60;, &#x60;fragment&#x60;, or &#x60;form_post&#x60;. The default is &#x60;query&#x60; for &#x60;response_type&#x3D;code&#x60; and &#x60;fragment&#x60; for all other response types. | [Optional] [Defaults to `undefined`] |
| **audience** | `string` | The audiences the client requests for the access token, space-delimited or as a repeated parameter. Each audience must match an entry in the client\&#39;s &#x60;audience&#x60; list. A URL also matches an entry with the same scheme and host whose path is a prefix of its path.  URL-encoded in the query: &#x60;audience&#x3D;https%3A%2F%2Fapi.example.com&#x60; | [Optional] [Defaults to `undefined`] |
| **prompt** | `string` | Space-delimited values that control the login and consent screens: &#x60;none&#x60; fails instead of showing a screen, &#x60;login&#x60; and &#x60;select_account&#x60; show the login screen even if the end-user is logged in, &#x60;consent&#x60; shows the consent screen even if the end-user consented before, and &#x60;registration&#x60; shows the registration screen instead of the login screen if a registration URL is configured. | [Optional] [Defaults to `undefined`] |
| **maxAge** | `number` | The maximum time in seconds since the end-user last authenticated. If it is older, the end-user must log in again. | [Optional] [Defaults to `undefined`] |
| **idTokenHint** | `string` | A previously issued ID token of the end-user. If the end-user is logged in as another subject, the request fails with &#x60;login_required&#x60;. | [Optional] [Defaults to `undefined`] |
| **loginHint** | `string` | A hint about the end-user\&#39;s login identifier, such as an email address. The login UI receives it in the login request\&#39;s &#x60;oidc_context&#x60;.  URL-encoded in the query: &#x60;login_hint&#x3D;jane.doe%40example.com&#x60; | [Optional] [Defaults to `undefined`] |
| **acrValues** | `string` | Space-delimited Authentication Context Class Reference values that the client requests, in order of preference. The login UI receives them in the login request\&#39;s &#x60;oidc_context&#x60;. | [Optional] [Defaults to `undefined`] |
| **uiLocales** | `string` | The end-user\&#39;s preferred languages for the login and consent screens, as space-delimited BCP 47 language tags in order of preference. The login UI receives them in the login request\&#39;s &#x60;oidc_context&#x60;.  URL-encoded in the query: &#x60;ui_locales&#x3D;de-DE%20en&#x60; | [Optional] [Defaults to `undefined`] |
| **display** | `string` | How the login and consent screens are displayed: &#x60;page&#x60;, &#x60;popup&#x60;, &#x60;touch&#x60;, or &#x60;wap&#x60;. The login UI receives it in the login request\&#39;s &#x60;oidc_context&#x60;. | [Optional] [Defaults to `undefined`] |
| **request** | `string` | A request object (OpenID Connect Core 1.0, Section 6): a JWT whose claims are authorization request parameters. Its claims override the query parameters of the same name. It is used only if &#x60;scope&#x60; in the query contains &#x60;openid&#x60;, and the client must have &#x60;jwks&#x60; or &#x60;jwks_uri&#x60; set. It must be signed with the client\&#39;s key using RS256, RS384, RS512, PS256, PS384, PS512, ES256, ES384, ES512, ML-DSA-44, ML-DSA-65, or ML-DSA-87, or the algorithm in the client\&#39;s &#x60;request_object_signing_alg&#x60;. A build with the FIPS 140-3 Go Cryptographic Module v1.0.0 does not support ML-DSA. &#x60;none&#x60; is accepted for unsigned request objects. | [Optional] [Defaults to `undefined`] |
| **requestUri** | `string` | The URL of a request object, which Ory fetches. It must be one of the client\&#39;s &#x60;request_uris&#x60;, and it is used only if &#x60;scope&#x60; contains &#x60;openid&#x60;.  URL-encoded in the query: &#x60;request_uri&#x3D;https%3A%2F%2Fapp.example.com%2Foauth2%2Frequest.jwt&#x60; | [Optional] [Defaults to `undefined`] |
| **identitySchema** | `string` | The ID of the identity schema to use on the login or registration screen. It is passed to the login UI. | [Optional] [Defaults to `undefined`] |

### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `text/html`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The authorization response as an HTML page that posts the result to the client\&#39;s redirect URI. Hydra sends it for &#x60;response_mode&#x3D;form_post&#x60;, for both successful and failed authorization requests. |  -  |
| **302** | A redirect to the login, registration, consent, or error UI. The &#x60;Location&#x60; header contains the URL. |  * Location - The URL of the login, registration, consent, or error UI, with a &#x60;login_challenge&#x60;, &#x60;consent_challenge&#x60;, or &#x60;error&#x60; query parameter. <br>  |
| **303** | A redirect to the client\&#39;s redirect URI with the authorization response or the error, for &#x60;response_mode&#x3D;query&#x60; or &#x60;response_mode&#x3D;fragment&#x60;. The &#x60;Location&#x60; header contains the URL. |  * Location - The client\&#39;s redirect URI with the authorization response or the error in the query or the fragment. <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## oAuth2DeviceFlow

> DeviceAuthorization oAuth2DeviceFlow(clientId, audience, clientAssertion, clientAssertionType, clientSecret, resource, scope)

OAuth 2.0 Device Authorization Endpoint

Starts the OAuth 2.0 device authorization grant (RFC 8628). The response contains a device code for the device and a user code for the end-user to enter at &#x60;verification_uri&#x60;. The device then polls the token endpoint with the &#x60;urn:ietf:params:oauth:grant-type:device_code&#x60; grant, at most once per &#x60;interval&#x60; seconds. Until the end-user has finished, the token endpoint returns &#x60;authorization_pending&#x60;. Use an OAuth 2.0 library instead of the Ory SDK to call this endpoint.

### Example

```ts
import {
  Configuration,
  OAuth2Api,
} from '@ory/client-fetch';
import type { OAuth2DeviceFlowRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const config = new Configuration({ 
    // To configure HTTP basic authorization: basic
    username: "YOUR USERNAME",
    password: "YOUR PASSWORD",
  });
  const api = new OAuth2Api(config);

  const body = {
    // string | The ID of the OAuth 2.0 client. Required for every client authentication method, including HTTP Basic, and it must match the authenticated client. The client must be allowed to use the `urn:ietf:params:oauth:grant-type:device_code` grant type.
    clientId: clientId_example,
    // string | The audiences the client requests for the access token, space-delimited or as a repeated parameter. Each audience must match an entry in the client\\\'s `audience` list. A URL also matches an entry with the same scheme and host whose path is a prefix of its path. (optional)
    audience: audience_example,
    // string | A JWT signed with the client\\\'s private key, for clients that authenticate with `private_key_jwt` (RFC 7523). Its `iss` and `sub` claims are the client ID, its `jti` claim is a unique value that can be used only once, and its `exp` claim is in the future. Its `aud` claim is the issuer URL as the only value. If strict client assertion validation is turned off, `aud` can also contain the token endpoint URL. (optional)
    clientAssertion: clientAssertion_example,
    // string | The type of `client_assertion`, for clients that authenticate with `private_key_jwt`. (optional)
    clientAssertionType: clientAssertionType_example,
    // string | The client secret, for clients that authenticate with `client_secret_post`. (optional)
    clientSecret: clientSecret_example,
    // Array<string> | A repeated RFC 8707 resource indicator. When resource indicators are enabled, each value must be an absolute URI without a fragment that is listed in the client\\\'s audience. (optional)
    resource: ...,
    // string | The space-delimited scopes the client requests. Each scope must be allowed for the client. (optional)
    scope: scope_example,
  } satisfies OAuth2DeviceFlowRequest;

  try {
    const data = await api.oAuth2DeviceFlow(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **clientId** | `string` | The ID of the OAuth 2.0 client. Required for every client authentication method, including HTTP Basic, and it must match the authenticated client. The client must be allowed to use the &#x60;urn:ietf:params:oauth:grant-type:device_code&#x60; grant type. | [Defaults to `undefined`] |
| **audience** | `string` | The audiences the client requests for the access token, space-delimited or as a repeated parameter. Each audience must match an entry in the client\\\&#39;s &#x60;audience&#x60; list. A URL also matches an entry with the same scheme and host whose path is a prefix of its path. | [Optional] [Defaults to `undefined`] |
| **clientAssertion** | `string` | A JWT signed with the client\\\&#39;s private key, for clients that authenticate with &#x60;private_key_jwt&#x60; (RFC 7523). Its &#x60;iss&#x60; and &#x60;sub&#x60; claims are the client ID, its &#x60;jti&#x60; claim is a unique value that can be used only once, and its &#x60;exp&#x60; claim is in the future. Its &#x60;aud&#x60; claim is the issuer URL as the only value. If strict client assertion validation is turned off, &#x60;aud&#x60; can also contain the token endpoint URL. | [Optional] [Defaults to `undefined`] |
| **clientAssertionType** | `string` | The type of &#x60;client_assertion&#x60;, for clients that authenticate with &#x60;private_key_jwt&#x60;. | [Optional] [Defaults to `undefined`] |
| **clientSecret** | `string` | The client secret, for clients that authenticate with &#x60;client_secret_post&#x60;. | [Optional] [Defaults to `undefined`] |
| **resource** | `Array<string>` | A repeated RFC 8707 resource indicator. When resource indicators are enabled, each value must be an absolute URI without a fragment that is listed in the client\\\&#39;s audience. | [Optional] |
| **scope** | `string` | The space-delimited scopes the client requests. Each scope must be allowed for the client. | [Optional] [Defaults to `undefined`] |

### Return type

[**DeviceAuthorization**](DeviceAuthorization.md)

### Authorization

[basic](../README.md#basic)

### HTTP request headers

- **Content-Type**: `application/x-www-form-urlencoded`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OAuth2 Device Flow |  -  |
| **400** | The request is invalid. |  -  |
| **401** | The request is not authenticated, or its credentials are invalid. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## oauth2TokenExchange

> OAuth2TokenExchange oauth2TokenExchange(grantType, dPoP, assertion, audience, clientAssertion, clientAssertionType, clientId, clientSecret, code, codeVerifier, deviceCode, password, redirectUri, refreshToken, resource, scope, username)

The OAuth 2.0 Token Endpoint

Use an OAuth 2.0 and OpenID Connect library for your programming language instead of the Ory SDK to call this endpoint. You can find libraries at https://oauth.net/code/. The SDK includes this endpoint only for technical reasons.  The endpoint returns these errors:  &#x60;error&#x60; | Status | Cause | --- | --- | --- | &#x60;invalid_request&#x60; | 400 | A parameter is missing, invalid, or repeated, or &#x60;grant_type&#x60; is unknown. | &#x60;invalid_client&#x60; | 401 | Client authentication failed: the client is unknown, sent wrong credentials, or used an authentication method it is not registered for. | &#x60;invalid_grant&#x60; | 400 | The authorization code, refresh token, device code, or assertion is invalid, expired, revoked, already used, or was issued to another client, or &#x60;redirect_uri&#x60; does not match the authorization request. | &#x60;unauthorized_client&#x60; | 400 | The client is not registered for the grant type. | &#x60;invalid_scope&#x60; | 400 | The client is not allowed to request a scope in &#x60;scope&#x60;. | &#x60;invalid_target&#x60; | 400 | The client is not allowed to request a &#x60;resource&#x60;. | &#x60;authorization_pending&#x60; | 400 | The end-user has not finished the device authorization yet. Poll again after the polling interval. | &#x60;access_denied&#x60; | 403 | The end-user denied the device authorization, or the token webhook denied the request. | &#x60;scope_not_granted&#x60; | 403 | The &#x60;refresh_token&#x60; grant needs an authorization that includes the &#x60;offline_access&#x60; or &#x60;offline&#x60; scope. | &#x60;expired_token&#x60; | 400 | The device code expired. Start a new device authorization. | &#x60;server_error&#x60; | 500 | Ory could not handle the request. |

### Example

```ts
import {
  Configuration,
  OAuth2Api,
} from '@ory/client-fetch';
import type { Oauth2TokenExchangeRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const config = new Configuration({ 
    // To configure HTTP basic authorization: basic
    username: "YOUR USERNAME",
    password: "YOUR PASSWORD",
  });
  const api = new OAuth2Api(config);

  const body = {
    // string | The grant type: `authorization_code`, `refresh_token`, `client_credentials`, `urn:ietf:params:oauth:grant-type:jwt-bearer`, `urn:ietf:params:oauth:grant-type:device_code`, or `password` where the resource owner password credentials grant is available. The client must be allowed to use the grant type.
    grantType: grantType_example,
    // string | A DPoP proof JWT (RFC 9449) that binds the issued tokens to the client\'s key. When DPoP is enabled and the proof is valid, the response\'s `token_type` is `DPoP`. (optional)
    dPoP: eyJ0eXAiOiJkcG9wK2p3dCIsImFsZyI6IkVT…,
    // string | A JWT that a trusted issuer signed (RFC 7523). Required for the `urn:ietf:params:oauth:grant-type:jwt-bearer` grant. (optional)
    assertion: assertion_example,
    // string | The audiences the client requests for the access token, space-delimited or as a repeated parameter, for the `client_credentials`, `urn:ietf:params:oauth:grant-type:jwt-bearer` and `password` grants. Each audience must match an entry in the client\\\'s `audience` list. A URL also matches an entry with the same scheme and host whose path is a prefix of its path. Tokens from the `password` grant get all of the client\\\'s audiences unless `resource` is set. (optional)
    audience: audience_example,
    // string | A JWT signed with the client\\\'s private key, for clients that authenticate with `private_key_jwt` (RFC 7523). Its `iss` and `sub` claims are the client ID, its `jti` claim is a unique value that can be used only once, and its `exp` claim is in the future. Its `aud` claim is the issuer URL as the only value. If strict client assertion validation is turned off, `aud` can also contain the token endpoint URL. (optional)
    clientAssertion: clientAssertion_example,
    // string | The type of `client_assertion`, for clients that authenticate with `private_key_jwt`. (optional)
    clientAssertionType: clientAssertionType_example,
    // string | The ID of the OAuth 2.0 client. Required for public clients (`token_endpoint_auth_method` is `none`) and for clients that authenticate with `client_secret_post`. Clients that use `client_secret_basic` send it in the `Authorization` header instead. (optional)
    clientId: clientId_example,
    // string | The client secret, for clients that authenticate with `client_secret_post`. (optional)
    clientSecret: clientSecret_example,
    // string | The authorization code from the authorization response. Required for the `authorization_code` grant. (optional)
    code: code_example,
    // string | The PKCE code verifier (RFC 7636): the secret from which the client derived the `code_challenge` of the authorization request. Required for the `authorization_code` grant when the authorization request contained a code challenge. (optional)
    codeVerifier: codeVerifier_example,
    // string | The device code from the device authorization response. Required for the `urn:ietf:params:oauth:grant-type:device_code` grant. (optional)
    deviceCode: deviceCode_example,
    // string | The resource owner\\\'s password. Required for the `password` grant. (optional)
    password: password_example,
    // string | The redirect URI of the authorization request. Required for the `authorization_code` grant when the authorization request contained it, and must then be identical. (optional)
    redirectUri: redirectUri_example,
    // string | The refresh token. Required for the `refresh_token` grant. (optional)
    refreshToken: refreshToken_example,
    // Array<string> | A repeated RFC 8707 resource indicator. When resource indicators are enabled, each value must be an absolute URI without a fragment. The access token audience is narrowed to the exact authorized resource values. Invalid or unauthorized values return invalid_target. (optional)
    resource: ...,
    // string | The space-delimited scopes the client requests, for the `client_credentials`, `urn:ietf:params:oauth:grant-type:jwt-bearer` and `password` grants. The other grants use the scopes that were granted before. With `client_credentials` and no `scope`, the client gets no scopes unless the server is configured to grant all allowed scopes by default. (optional)
    scope: scope_example,
    // string | The resource owner\\\'s username. Required for the `password` grant. (optional)
    username: username_example,
  } satisfies Oauth2TokenExchangeRequest;

  try {
    const data = await api.oauth2TokenExchange(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **grantType** | `string` | The grant type: &#x60;authorization_code&#x60;, &#x60;refresh_token&#x60;, &#x60;client_credentials&#x60;, &#x60;urn:ietf:params:oauth:grant-type:jwt-bearer&#x60;, &#x60;urn:ietf:params:oauth:grant-type:device_code&#x60;, or &#x60;password&#x60; where the resource owner password credentials grant is available. The client must be allowed to use the grant type. | [Defaults to `undefined`] |
| **dPoP** | `string` | A DPoP proof JWT (RFC 9449) that binds the issued tokens to the client\&#39;s key. When DPoP is enabled and the proof is valid, the response\&#39;s &#x60;token_type&#x60; is &#x60;DPoP&#x60;. | [Optional] [Defaults to `undefined`] |
| **assertion** | `string` | A JWT that a trusted issuer signed (RFC 7523). Required for the &#x60;urn:ietf:params:oauth:grant-type:jwt-bearer&#x60; grant. | [Optional] [Defaults to `undefined`] |
| **audience** | `string` | The audiences the client requests for the access token, space-delimited or as a repeated parameter, for the &#x60;client_credentials&#x60;, &#x60;urn:ietf:params:oauth:grant-type:jwt-bearer&#x60; and &#x60;password&#x60; grants. Each audience must match an entry in the client\\\&#39;s &#x60;audience&#x60; list. A URL also matches an entry with the same scheme and host whose path is a prefix of its path. Tokens from the &#x60;password&#x60; grant get all of the client\\\&#39;s audiences unless &#x60;resource&#x60; is set. | [Optional] [Defaults to `undefined`] |
| **clientAssertion** | `string` | A JWT signed with the client\\\&#39;s private key, for clients that authenticate with &#x60;private_key_jwt&#x60; (RFC 7523). Its &#x60;iss&#x60; and &#x60;sub&#x60; claims are the client ID, its &#x60;jti&#x60; claim is a unique value that can be used only once, and its &#x60;exp&#x60; claim is in the future. Its &#x60;aud&#x60; claim is the issuer URL as the only value. If strict client assertion validation is turned off, &#x60;aud&#x60; can also contain the token endpoint URL. | [Optional] [Defaults to `undefined`] |
| **clientAssertionType** | `string` | The type of &#x60;client_assertion&#x60;, for clients that authenticate with &#x60;private_key_jwt&#x60;. | [Optional] [Defaults to `undefined`] |
| **clientId** | `string` | The ID of the OAuth 2.0 client. Required for public clients (&#x60;token_endpoint_auth_method&#x60; is &#x60;none&#x60;) and for clients that authenticate with &#x60;client_secret_post&#x60;. Clients that use &#x60;client_secret_basic&#x60; send it in the &#x60;Authorization&#x60; header instead. | [Optional] [Defaults to `undefined`] |
| **clientSecret** | `string` | The client secret, for clients that authenticate with &#x60;client_secret_post&#x60;. | [Optional] [Defaults to `undefined`] |
| **code** | `string` | The authorization code from the authorization response. Required for the &#x60;authorization_code&#x60; grant. | [Optional] [Defaults to `undefined`] |
| **codeVerifier** | `string` | The PKCE code verifier (RFC 7636): the secret from which the client derived the &#x60;code_challenge&#x60; of the authorization request. Required for the &#x60;authorization_code&#x60; grant when the authorization request contained a code challenge. | [Optional] [Defaults to `undefined`] |
| **deviceCode** | `string` | The device code from the device authorization response. Required for the &#x60;urn:ietf:params:oauth:grant-type:device_code&#x60; grant. | [Optional] [Defaults to `undefined`] |
| **password** | `string` | The resource owner\\\&#39;s password. Required for the &#x60;password&#x60; grant. | [Optional] [Defaults to `undefined`] |
| **redirectUri** | `string` | The redirect URI of the authorization request. Required for the &#x60;authorization_code&#x60; grant when the authorization request contained it, and must then be identical. | [Optional] [Defaults to `undefined`] |
| **refreshToken** | `string` | The refresh token. Required for the &#x60;refresh_token&#x60; grant. | [Optional] [Defaults to `undefined`] |
| **resource** | `Array<string>` | A repeated RFC 8707 resource indicator. When resource indicators are enabled, each value must be an absolute URI without a fragment. The access token audience is narrowed to the exact authorized resource values. Invalid or unauthorized values return invalid_target. | [Optional] |
| **scope** | `string` | The space-delimited scopes the client requests, for the &#x60;client_credentials&#x60;, &#x60;urn:ietf:params:oauth:grant-type:jwt-bearer&#x60; and &#x60;password&#x60; grants. The other grants use the scopes that were granted before. With &#x60;client_credentials&#x60; and no &#x60;scope&#x60;, the client gets no scopes unless the server is configured to grant all allowed scopes by default. | [Optional] [Defaults to `undefined`] |
| **username** | `string` | The resource owner\\\&#39;s username. Required for the &#x60;password&#x60; grant. | [Optional] [Defaults to `undefined`] |

### Return type

[**OAuth2TokenExchange**](OAuth2TokenExchange.md)

### Authorization

[basic](../README.md#basic)

### HTTP request headers

- **Content-Type**: `application/x-www-form-urlencoded`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The response of the OAuth 2.0 token endpoint. |  -  |
| **400** | The request is invalid, or the grant cannot be used. |  -  |
| **401** | Client authentication failed. |  -  |
| **403** | The end-user or the token webhook denied the request, or the authorization does not allow a refresh. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## patchOAuth2Client

> OAuth2Client patchOAuth2Client(id, jsonPatch, clientId)

Patch OAuth 2.0 Client

Patch an existing OAuth 2.0 Client using JSON Patch. Ory supports the operations &#x60;add&#x60;, &#x60;remove&#x60;, and &#x60;replace&#x60;; other operations fail with &#x60;400&#x60;. If you update &#x60;client_secret&#x60;, the secret will be updated and returned via the API. This is the only time you will be able to retrieve the client secret. Passing a new &#x60;client_secret&#x60; will clear all rotated secrets.  To perform a seamless client secret rotation, use the &#x60;rotateOAuth2ClientSecret&#x60; endpoint instead.  Updating a client with this endpoint invalidates its registration access token for OpenID Connect Dynamic Client Registration.

### Example

```ts
import {
  Configuration,
  OAuth2Api,
} from '@ory/client-fetch';
import type { PatchOAuth2ClientRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: oryAccessToken
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new OAuth2Api(config);

  const body = {
    // string | The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to `-` and send the ID in the `client_id` query parameter.
    id: f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c,
    // Array<JsonPatch> | OAuth 2.0 Client JSON Patch Body
    jsonPatch: ...,
    // string | The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the `id` path parameter to `-` and send the client ID in this parameter. If you set `id` to another value, both must name the same client, or the request fails with `400`. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: `client_id=https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json` (optional)
    clientId: https://app.example.com/oauth2/client-metadata.json,
  } satisfies PatchOAuth2ClientRequest;

  try {
    const data = await api.patchOAuth2Client(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `string` | The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to &#x60;-&#x60; and send the ID in the &#x60;client_id&#x60; query parameter. | [Defaults to `undefined`] |
| **jsonPatch** | `Array<JsonPatch>` | OAuth 2.0 Client JSON Patch Body | |
| **clientId** | `string` | The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the &#x60;id&#x60; path parameter to &#x60;-&#x60; and send the client ID in this parameter. If you set &#x60;id&#x60; to another value, both must name the same client, or the request fails with &#x60;400&#x60;. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: &#x60;client_id&#x3D;https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json&#x60; | [Optional] [Defaults to `undefined`] |

### Return type

[**OAuth2Client**](OAuth2Client.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OAuth 2.0 Client |  -  |
| **400** | The request is invalid. |  -  |
| **404** | The requested resource does not exist. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## performOAuth2DeviceVerificationFlow

> performOAuth2DeviceVerificationFlow(userCode, clientId, deviceVerifier, loginVerifier, consentVerifier)

OAuth 2.0 Device Verification Endpoint

This is the device user verification endpoint. The user is redirected here when trying to log in using the device flow.  Without verifiers, the endpoint redirects to the device verification UI with a &#x60;device_challenge&#x60;. After each step of the flow (user code, login, consent), the UI\&#39;s accept call returns a URL back to this endpoint with the matching verifier, until the device code is authorized. When the flow completes, the endpoint redirects to the device success page. Errors redirect the end-user to the error UI with &#x60;error&#x60; and &#x60;error_description&#x60; query parameters. The end-user\&#39;s browser opens this endpoint, so don\&#39;t call it through the Ory SDK.

### Example

```ts
import {
  Configuration,
  OAuth2Api,
} from '@ory/client-fetch';
import type { PerformOAuth2DeviceVerificationFlowRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const api = new OAuth2Api();

  const body = {
    // string | The user code that the device shows. The device verification UI receives it with the device challenge and can prefill its form with it. (optional)
    userCode: kT7pGx3M,
    // string | The ID of the OAuth 2.0 client. Ory adds it to the URL together with the verifiers. (optional)
    clientId: f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c,
    // string | The device verifier. Ory adds it to the URL when the device verification UI accepts the user code. Do not set it yourself. (optional)
    deviceVerifier: TZqU1_a2ESdf_lPxnfBsm6JgD-ZuJIquRSTALjpX3d8Hu9RX9i8Go7PH_4ruexsH,
    // string | The login verifier. Ory adds it to the URL when the login UI accepts the login request. Do not set it yourself. (optional)
    loginVerifier: cgHj8xdOHXgeSc6atcg-5MPJ6tT2zalHKXX5sfXVcB5JLVmjVPDfekohIdzG8tIc,
    // string | The consent verifier. Ory adds it to the URL when the consent UI accepts the consent request. Do not set it yourself. (optional)
    consentVerifier: em2O8vQESLEXFJYfzqpMcFdQ0kebeCKh4K-S65oXAjDMfJQMRKZvLXhBwJTdjphD,
  } satisfies PerformOAuth2DeviceVerificationFlowRequest;

  try {
    const data = await api.performOAuth2DeviceVerificationFlow(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **userCode** | `string` | The user code that the device shows. The device verification UI receives it with the device challenge and can prefill its form with it. | [Optional] [Defaults to `undefined`] |
| **clientId** | `string` | The ID of the OAuth 2.0 client. Ory adds it to the URL together with the verifiers. | [Optional] [Defaults to `undefined`] |
| **deviceVerifier** | `string` | The device verifier. Ory adds it to the URL when the device verification UI accepts the user code. Do not set it yourself. | [Optional] [Defaults to `undefined`] |
| **loginVerifier** | `string` | The login verifier. Ory adds it to the URL when the login UI accepts the login request. Do not set it yourself. | [Optional] [Defaults to `undefined`] |
| **consentVerifier** | `string` | The consent verifier. Ory adds it to the URL when the consent UI accepts the consent request. Do not set it yourself. | [Optional] [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **302** | A redirect to the device verification UI, the login or consent UI, the device success page, or the error UI. The &#x60;Location&#x60; header contains the URL. |  * Location - The URL to redirect the browser to. <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## rejectOAuth2ConsentRequest

> OAuth2RedirectTo rejectOAuth2ConsentRequest(consentChallenge, rejectOAuth2Request)

Reject OAuth 2.0 Consent Request

After the end-user logged in, Ory redirects the browser to your consent UI with a &#x60;consent_challenge&#x60; query parameter. The consent UI uses the challenge to fetch the consent request, asks the end-user whether the OAuth 2.0 client that started the flow may access resources on their behalf, and then accepts or rejects the request.  A consent challenge is valid until &#x60;ttl.login_consent_request&#x60; (30 minutes by default) after the authorization request started. An expired challenge returns &#x60;401&#x60; with the error &#x60;request_unauthorized&#x60;, and an unknown challenge returns &#x60;404&#x60;.  This endpoint tells Ory that the end-user did not authorize the OAuth 2.0 client, with the reason in the request body. Send at least an empty JSON object. The response contains the URL to redirect the browser to; Ory then returns the error to the OAuth 2.0 client.  In Ory Network, the Ory Account Experience is the default consent UI.

### Example

```ts
import {
  Configuration,
  OAuth2Api,
} from '@ory/client-fetch';
import type { RejectOAuth2ConsentRequestRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: oryAccessToken
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new OAuth2Api(config);

  const body = {
    // string | OAuth 2.0 Consent Request Challenge
    consentChallenge: Yiou_TZPgW3E8p3aL7zNJWM3AOCGkqL5IOETK9cUYuLArlTFuXnrjCeud7Zo38p-,
    // RejectOAuth2Request (optional)
    rejectOAuth2Request: ...,
  } satisfies RejectOAuth2ConsentRequestRequest;

  try {
    const data = await api.rejectOAuth2ConsentRequest(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **consentChallenge** | `string` | OAuth 2.0 Consent Request Challenge | [Defaults to `undefined`] |
| **rejectOAuth2Request** | [RejectOAuth2Request](RejectOAuth2Request.md) |  | [Optional] |

### Return type

[**OAuth2RedirectTo**](OAuth2RedirectTo.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OAuth 2.0 Redirect Browser To |  -  |
| **400** | The request is invalid. |  -  |
| **401** | The request is not authenticated, or its credentials are invalid. |  -  |
| **404** | The requested resource does not exist. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## rejectOAuth2LoginRequest

> OAuth2RedirectTo rejectOAuth2LoginRequest(loginChallenge, rejectOAuth2Request)

Reject OAuth 2.0 Login Request

When an authorization code, hybrid, implicit, or device flow starts, Ory redirects the end-user\&#39;s browser to your login UI with a &#x60;login_challenge&#x60; query parameter. The login UI uses the challenge to fetch the login request, authenticates the end-user, and then accepts or rejects the request.  A login challenge is valid until &#x60;ttl.login_consent_request&#x60; (30 minutes by default) after the authorization request started. An expired challenge returns &#x60;401&#x60; with the error &#x60;request_unauthorized&#x60;, and an unknown challenge returns &#x60;404&#x60;.  This endpoint tells Ory that the end-user did not authenticate, with the reason in the request body. Send at least an empty JSON object. The response contains the URL to redirect the browser to; Ory then returns the error to the OAuth 2.0 client.

### Example

```ts
import {
  Configuration,
  OAuth2Api,
} from '@ory/client-fetch';
import type { RejectOAuth2LoginRequestRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: oryAccessToken
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new OAuth2Api(config);

  const body = {
    // string | OAuth 2.0 Login Request Challenge
    loginChallenge: GvF-I-LLmN7vHXkbvI29eI4gPsLSA2YC8ODmBOTJ9Wmqdw2moMTC_1DCPZWvdAl0,
    // RejectOAuth2Request (optional)
    rejectOAuth2Request: ...,
  } satisfies RejectOAuth2LoginRequestRequest;

  try {
    const data = await api.rejectOAuth2LoginRequest(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **loginChallenge** | `string` | OAuth 2.0 Login Request Challenge | [Defaults to `undefined`] |
| **rejectOAuth2Request** | [RejectOAuth2Request](RejectOAuth2Request.md) |  | [Optional] |

### Return type

[**OAuth2RedirectTo**](OAuth2RedirectTo.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OAuth 2.0 Redirect Browser To |  -  |
| **400** | The request is invalid. |  -  |
| **401** | The request is not authenticated, or its credentials are invalid. |  -  |
| **404** | The requested resource does not exist. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## rejectOAuth2LogoutRequest

> rejectOAuth2LogoutRequest(logoutChallenge)

Reject OAuth 2.0 Session Logout Request

Tells Ory that the end-user did not confirm the logout. Ory doesn\&#39;t change any session. No request body is required, and the response is empty: your logout UI decides where to send the end-user next.

### Example

```ts
import {
  Configuration,
  OAuth2Api,
} from '@ory/client-fetch';
import type { RejectOAuth2LogoutRequestRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: oryAccessToken
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new OAuth2Api(config);

  const body = {
    // string | OAuth 2.0 Logout Request Challenge
    logoutChallenge: KHlGmYy1En25m1UTuYwwdtIRFq8gHXcdxGDDH79POY220qMiZekUi_IvwVzl8pzK,
  } satisfies RejectOAuth2LogoutRequestRequest;

  try {
    const data = await api.rejectOAuth2LogoutRequest(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **logoutChallenge** | `string` | OAuth 2.0 Logout Request Challenge | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | The request succeeded. The response has no body. |  -  |
| **401** | The request is not authenticated, or its credentials are invalid. |  -  |
| **404** | The requested resource does not exist. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## revokeOAuth2ConsentSessions

> revokeOAuth2ConsentSessions(subject, client, consentRequestId, all)

Revoke OAuth 2.0 Consent Sessions of a Subject

This endpoint revokes consent sessions and everything issued under them: access tokens, refresh tokens, unused authorization codes, and pending device codes. The end-user must grant consent again on the next authorization request. Login sessions stay valid, and no logout notifications are sent.  Send one of these combinations of query parameters:  - &#x60;consent_request_id&#x60;, without &#x60;subject&#x60; and &#x60;client&#x60;, to revoke one consent session. - &#x60;subject&#x60; and &#x60;client&#x60; to revoke the consent sessions of a subject with one OAuth 2.0 Client. - &#x60;subject&#x60; and &#x60;all&#x3D;true&#x60; to revoke all consent sessions of a subject.  Other combinations return &#x60;400&#x60;. The endpoint returns &#x60;204&#x60; even if nothing matched. When you revoke by &#x60;subject&#x60;, Ory also revokes tokens from grants that don\&#39;t use consent: with &#x60;client&#x60;, the subject\&#39;s tokens for that client, and with &#x60;all&#x3D;true&#x60;, all of the subject\&#39;s tokens.

### Example

```ts
import {
  Configuration,
  OAuth2Api,
} from '@ory/client-fetch';
import type { RevokeOAuth2ConsentSessionsRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: oryAccessToken
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new OAuth2Api(config);

  const body = {
    // string | The subject whose consent sessions should be deleted. (optional)
    subject: d7ef54b1-ec15-46e6-bccb-524b82c035e6,
    // string | If set, deletes only those consent sessions that have been granted to the specified OAuth 2.0 Client ID. (optional)
    client: f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c,
    // string | If set, revoke all token chains derived from this particular consent request ID. (optional)
    consentRequestId: 7c1e5a3f9b2d4c6e8a0f1b3d5e7c9a2b,
    // boolean | If set to `true` deletes all consent sessions by the Subject that have been granted. (optional)
    all: true,
  } satisfies RevokeOAuth2ConsentSessionsRequest;

  try {
    const data = await api.revokeOAuth2ConsentSessions(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **subject** | `string` | The subject whose consent sessions should be deleted. | [Optional] [Defaults to `undefined`] |
| **client** | `string` | If set, deletes only those consent sessions that have been granted to the specified OAuth 2.0 Client ID. | [Optional] [Defaults to `undefined`] |
| **consentRequestId** | `string` | If set, revoke all token chains derived from this particular consent request ID. | [Optional] [Defaults to `undefined`] |
| **all** | `boolean` | If set to &#x60;true&#x60; deletes all consent sessions by the Subject that have been granted. | [Optional] [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | The request succeeded. The response has no body. |  -  |
| **400** | The request is invalid. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## revokeOAuth2LoginSessions

> revokeOAuth2LoginSessions(subject, sid)

Revoke OAuth 2.0 Login Sessions by Subject or Session ID

This endpoint revokes login sessions, so the end-user must log in again on the next authorization request. It does not revoke any tokens.  Send &#x60;subject&#x60; to revoke all login sessions of that subject. No OpenID Connect front-channel or back-channel logout is performed in this case.  Alternatively, send &#x60;sid&#x60; to revoke one login session. If the session is remembered and not expired, Ory deletes it, sends OpenID Connect back-channel logout requests to the clients that took part in the session and have a &#x60;backchannel_logout_uri&#x60;, and ends the identity provider session that was set as &#x60;identity_provider_session_id&#x60; when the login request was accepted. Otherwise, the call does nothing. If you send both parameters, Ory uses &#x60;sid&#x60;.

### Example

```ts
import {
  Configuration,
  OAuth2Api,
} from '@ory/client-fetch';
import type { RevokeOAuth2LoginSessionsRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: oryAccessToken
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new OAuth2Api(config);

  const body = {
    // string | The subject to revoke authentication sessions for. (optional)
    subject: d7ef54b1-ec15-46e6-bccb-524b82c035e6,
    // string | The login session to revoke. (optional)
    sid: 3f1b5d7e-9a2c-4b6d-8e0f-1a3c5e7b9d2f,
  } satisfies RevokeOAuth2LoginSessionsRequest;

  try {
    const data = await api.revokeOAuth2LoginSessions(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **subject** | `string` | The subject to revoke authentication sessions for. | [Optional] [Defaults to `undefined`] |
| **sid** | `string` | The login session to revoke. | [Optional] [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | The request succeeded. The response has no body. |  -  |
| **400** | The request is invalid. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## revokeOAuth2Token

> revokeOAuth2Token(token, clientAssertion, clientAssertionType, clientId, clientSecret, tokenTypeHint)

Revoke OAuth 2.0 Access or Refresh Token

Revokes an access or refresh token. Revoking either token also revokes all other access and refresh tokens issued for the same authorization, including tokens issued by refreshing it. Only the client that the token was issued to can revoke it. The endpoint returns status 200 if the token is unknown, already revoked, or was issued to another client, as RFC 7009 requires. A JWT access token remains valid for resource servers that verify it without introspection until it expires.  If the endpoint returns status 503, the token may still be active. Retry the request later.  Use an OAuth 2.0 library for your programming language instead of the Ory SDK to call this endpoint. You can find libraries at https://oauth.net/code/.

### Example

```ts
import {
  Configuration,
  OAuth2Api,
} from '@ory/client-fetch';
import type { RevokeOAuth2TokenRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const config = new Configuration({ 
    // To configure HTTP basic authorization: basic
    username: "YOUR USERNAME",
    password: "YOUR PASSWORD",
  });
  const api = new OAuth2Api(config);

  const body = {
    // string | The access or refresh token to revoke.
    token: token_example,
    // string | A JWT signed with the client\\\'s private key, for clients that authenticate with `private_key_jwt` (RFC 7523). Its `iss` and `sub` claims are the client ID, its `jti` claim is a unique value that can be used only once, and its `exp` claim is in the future. Its `aud` claim is the issuer URL as the only value. If strict client assertion validation is turned off, `aud` can also contain the token endpoint URL. (optional)
    clientAssertion: clientAssertion_example,
    // string | The type of `client_assertion`, for clients that authenticate with `private_key_jwt`. (optional)
    clientAssertionType: clientAssertionType_example,
    // string | The ID of the OAuth 2.0 client. Required for public clients (`token_endpoint_auth_method` is `none`) and for clients that authenticate with `client_secret_post`. Clients that use `client_secret_basic` send it in the `Authorization` header instead. (optional)
    clientId: clientId_example,
    // string | The client secret, for clients that authenticate with `client_secret_post`. (optional)
    clientSecret: clientSecret_example,
    // string | The type of the token, `access_token` or `refresh_token`. The server uses it to look up the token faster and still revokes a token of the other type. (optional)
    tokenTypeHint: tokenTypeHint_example,
  } satisfies RevokeOAuth2TokenRequest;

  try {
    const data = await api.revokeOAuth2Token(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **token** | `string` | The access or refresh token to revoke. | [Defaults to `undefined`] |
| **clientAssertion** | `string` | A JWT signed with the client\\\&#39;s private key, for clients that authenticate with &#x60;private_key_jwt&#x60; (RFC 7523). Its &#x60;iss&#x60; and &#x60;sub&#x60; claims are the client ID, its &#x60;jti&#x60; claim is a unique value that can be used only once, and its &#x60;exp&#x60; claim is in the future. Its &#x60;aud&#x60; claim is the issuer URL as the only value. If strict client assertion validation is turned off, &#x60;aud&#x60; can also contain the token endpoint URL. | [Optional] [Defaults to `undefined`] |
| **clientAssertionType** | `string` | The type of &#x60;client_assertion&#x60;, for clients that authenticate with &#x60;private_key_jwt&#x60;. | [Optional] [Defaults to `undefined`] |
| **clientId** | `string` | The ID of the OAuth 2.0 client. Required for public clients (&#x60;token_endpoint_auth_method&#x60; is &#x60;none&#x60;) and for clients that authenticate with &#x60;client_secret_post&#x60;. Clients that use &#x60;client_secret_basic&#x60; send it in the &#x60;Authorization&#x60; header instead. | [Optional] [Defaults to `undefined`] |
| **clientSecret** | `string` | The client secret, for clients that authenticate with &#x60;client_secret_post&#x60;. | [Optional] [Defaults to `undefined`] |
| **tokenTypeHint** | `string` | The type of the token, &#x60;access_token&#x60; or &#x60;refresh_token&#x60;. The server uses it to look up the token faster and still revokes a token of the other type. | [Optional] [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

[basic](../README.md#basic)

### HTTP request headers

- **Content-Type**: `application/x-www-form-urlencoded`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The request succeeded. The response has no body. |  -  |
| **400** | The request is invalid. |  -  |
| **401** | The request is not authenticated, or its credentials are invalid. |  -  |
| **503** | The server is temporarily unable to handle the request. Retry it later. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## rotateOAuth2ClientSecret

> OAuth2Client rotateOAuth2ClientSecret(id, clientId, rotateOAuth2ClientSecretBody)

Rotate OAuth 2.0 Client Secret

Rotates an OAuth 2.0 client\&#39;s secrets. The old secret will remain valid for authentication, allowing for zero-downtime secret rotations. A new secret will be generated and returned in the response.  Up to five rotated secrets are retained. Use the &#x60;deleteRotatedOAuth2ClientSecrets&#x60; endpoint to remove old rotated secrets when they are no longer needed.  Supply &#x60;client_secret&#x60; in the request body to rotate to a specific value instead of a generated one. The request body is optional.  Only clients that use the &#x60;client_secret_basic&#x60; or &#x60;client_secret_post&#x60; authentication method can rotate their secret; for other clients, the request fails with &#x60;400&#x60;.

### Example

```ts
import {
  Configuration,
  OAuth2Api,
} from '@ory/client-fetch';
import type { RotateOAuth2ClientSecretRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: oryAccessToken
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new OAuth2Api(config);

  const body = {
    // string | The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to `-` and send the ID in the `client_id` query parameter.
    id: f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c,
    // string | The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the `id` path parameter to `-` and send the client ID in this parameter. If you set `id` to another value, both must name the same client, or the request fails with `400`. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: `client_id=https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json` (optional)
    clientId: https://app.example.com/oauth2/client-metadata.json,
    // RotateOAuth2ClientSecretBody (optional)
    rotateOAuth2ClientSecretBody: ...,
  } satisfies RotateOAuth2ClientSecretRequest;

  try {
    const data = await api.rotateOAuth2ClientSecret(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `string` | The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to &#x60;-&#x60; and send the ID in the &#x60;client_id&#x60; query parameter. | [Defaults to `undefined`] |
| **clientId** | `string` | The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the &#x60;id&#x60; path parameter to &#x60;-&#x60; and send the client ID in this parameter. If you set &#x60;id&#x60; to another value, both must name the same client, or the request fails with &#x60;400&#x60;. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: &#x60;client_id&#x3D;https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json&#x60; | [Optional] [Defaults to `undefined`] |
| **rotateOAuth2ClientSecretBody** | [RotateOAuth2ClientSecretBody](RotateOAuth2ClientSecretBody.md) |  | [Optional] |

### Return type

[**OAuth2Client**](OAuth2Client.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OAuth 2.0 Client |  -  |
| **400** | The request is invalid. |  -  |
| **404** | The requested resource does not exist. |  -  |
| **409** | The request conflicts with an existing resource. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## setOAuth2Client

> OAuth2Client setOAuth2Client(id, oAuth2Client, clientId)

Set OAuth 2.0 Client

Replaces an existing OAuth 2.0 Client with the payload you send. If you pass &#x60;client_secret&#x60; the secret is used, otherwise the existing secret is used. Rotated secrets will be cleared if you pass a new &#x60;client_secret&#x60;.  If set, the secret is echoed in the response. It is not possible to retrieve it later on.  To perform a seamless client secret rotation, use the &#x60;rotateOAuth2ClientSecret&#x60; endpoint instead.  Updating a client with this endpoint invalidates its registration access token for OpenID Connect Dynamic Client Registration.

### Example

```ts
import {
  Configuration,
  OAuth2Api,
} from '@ory/client-fetch';
import type { SetOAuth2ClientRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: oryAccessToken
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new OAuth2Api(config);

  const body = {
    // string | The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to `-` and send the ID in the `client_id` query parameter.
    id: f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c,
    // OAuth2Client | OAuth 2.0 Client Request Body
    oAuth2Client: ...,
    // string | The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the `id` path parameter to `-` and send the client ID in this parameter. If you set `id` to another value, both must name the same client, or the request fails with `400`. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: `client_id=https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json` (optional)
    clientId: https://app.example.com/oauth2/client-metadata.json,
  } satisfies SetOAuth2ClientRequest;

  try {
    const data = await api.setOAuth2Client(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `string` | The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to &#x60;-&#x60; and send the ID in the &#x60;client_id&#x60; query parameter. | [Defaults to `undefined`] |
| **oAuth2Client** | [OAuth2Client](OAuth2Client.md) | OAuth 2.0 Client Request Body | |
| **clientId** | `string` | The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the &#x60;id&#x60; path parameter to &#x60;-&#x60; and send the client ID in this parameter. If you set &#x60;id&#x60; to another value, both must name the same client, or the request fails with &#x60;400&#x60;. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: &#x60;client_id&#x3D;https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json&#x60; | [Optional] [Defaults to `undefined`] |

### Return type

[**OAuth2Client**](OAuth2Client.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OAuth 2.0 Client |  -  |
| **400** | The request is invalid. |  -  |
| **404** | The requested resource does not exist. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## setOAuth2ClientLifespans

> OAuth2Client setOAuth2ClientLifespans(id, clientId, oAuth2ClientTokenLifespans)

Set OAuth 2.0 Client Token Lifespans

Replaces the token lifespans of an OAuth 2.0 client. Lifespans you omit or set to &#x60;null&#x60; use the server-wide lifespan. Other client fields don\&#39;t change. Send at least an empty JSON object.

### Example

```ts
import {
  Configuration,
  OAuth2Api,
} from '@ory/client-fetch';
import type { SetOAuth2ClientLifespansRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: oryAccessToken
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new OAuth2Api(config);

  const body = {
    // string | The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to `-` and send the ID in the `client_id` query parameter.
    id: f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c,
    // string | The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the `id` path parameter to `-` and send the client ID in this parameter. If you set `id` to another value, both must name the same client, or the request fails with `400`. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: `client_id=https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json` (optional)
    clientId: https://app.example.com/oauth2/client-metadata.json,
    // OAuth2ClientTokenLifespans (optional)
    oAuth2ClientTokenLifespans: ...,
  } satisfies SetOAuth2ClientLifespansRequest;

  try {
    const data = await api.setOAuth2ClientLifespans(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `string` | The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to &#x60;-&#x60; and send the ID in the &#x60;client_id&#x60; query parameter. | [Defaults to `undefined`] |
| **clientId** | `string` | The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the &#x60;id&#x60; path parameter to &#x60;-&#x60; and send the client ID in this parameter. If you set &#x60;id&#x60; to another value, both must name the same client, or the request fails with &#x60;400&#x60;. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: &#x60;client_id&#x3D;https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json&#x60; | [Optional] [Defaults to `undefined`] |
| **oAuth2ClientTokenLifespans** | [OAuth2ClientTokenLifespans](OAuth2ClientTokenLifespans.md) |  | [Optional] |

### Return type

[**OAuth2Client**](OAuth2Client.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OAuth 2.0 Client |  -  |
| **400** | The request is invalid. |  -  |
| **404** | The requested resource does not exist. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## trustOAuth2JwtGrantIssuer

> TrustedOAuth2JwtGrantIssuer trustOAuth2JwtGrantIssuer(trustOAuth2JwtGrantIssuer)

Trust OAuth2 JWT Bearer Grant Type Issuer

Use this endpoint to trust a JWT issuer for the JSON Web Token (JWT) Profile for OAuth 2.0 Authorization Grants ([RFC 7523](https://datatracker.ietf.org/doc/html/rfc7523)). A client can then exchange a JWT assertion that this issuer signed for an access token, using the grant type &#x60;urn:ietf:params:oauth:grant-type:jwt-bearer&#x60;.  Set either &#x60;subject&#x60; or &#x60;allow_any_subject&#x60;, but not both. The public key in &#x60;jwk&#x60; must have a &#x60;kid&#x60;. Ory stores it in the JSON Web Key Set named after &#x60;issuer&#x60;. A trust relationship for the same &#x60;issuer&#x60;, &#x60;subject&#x60;, and key ID can exist only once; a second one fails with &#x60;409&#x60;.

### Example

```ts
import {
  Configuration,
  OAuth2Api,
} from '@ory/client-fetch';
import type { TrustOAuth2JwtGrantIssuerRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: oryAccessToken
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new OAuth2Api(config);

  const body = {
    // TrustOAuth2JwtGrantIssuer (optional)
    trustOAuth2JwtGrantIssuer: ...,
  } satisfies TrustOAuth2JwtGrantIssuerRequest;

  try {
    const data = await api.trustOAuth2JwtGrantIssuer(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **trustOAuth2JwtGrantIssuer** | [TrustOAuth2JwtGrantIssuer](TrustOAuth2JwtGrantIssuer.md) |  | [Optional] |

### Return type

[**TrustedOAuth2JwtGrantIssuer**](TrustedOAuth2JwtGrantIssuer.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | OAuth2 JWT Bearer Grant Type Issuer Trust Relationship |  -  |
| **400** | The request is invalid. |  -  |
| **409** | The request conflicts with an existing resource. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

