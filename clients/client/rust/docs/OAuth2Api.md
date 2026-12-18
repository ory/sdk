# \OAuth2Api

All URIs are relative to *https://playground.projects.oryapis.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**accept_o_auth2_consent_request**](OAuth2Api.md#accept_o_auth2_consent_request) | **PUT** /admin/oauth2/auth/requests/consent/accept | Accept OAuth 2.0 Consent Request
[**accept_o_auth2_login_request**](OAuth2Api.md#accept_o_auth2_login_request) | **PUT** /admin/oauth2/auth/requests/login/accept | Accept OAuth 2.0 Login Request
[**accept_o_auth2_logout_request**](OAuth2Api.md#accept_o_auth2_logout_request) | **PUT** /admin/oauth2/auth/requests/logout/accept | Accept OAuth 2.0 Session Logout Request
[**accept_user_code_request**](OAuth2Api.md#accept_user_code_request) | **PUT** /admin/oauth2/auth/requests/device/accept | Accept OAuth 2.0 Device User Code Request
[**create_o_auth2_client**](OAuth2Api.md#create_o_auth2_client) | **POST** /admin/clients | Create OAuth 2.0 Client
[**delete_o_auth2_client**](OAuth2Api.md#delete_o_auth2_client) | **DELETE** /admin/clients/{id} | Delete OAuth 2.0 Client
[**delete_o_auth2_token**](OAuth2Api.md#delete_o_auth2_token) | **DELETE** /admin/oauth2/tokens | Delete All Access Tokens of an OAuth 2.0 Client
[**delete_rotated_o_auth2_client_secrets**](OAuth2Api.md#delete_rotated_o_auth2_client_secrets) | **DELETE** /admin/clients/{id}/secrets/rotate | Delete Rotated OAuth 2.0 Client Secrets
[**delete_trusted_o_auth2_jwt_grant_issuer**](OAuth2Api.md#delete_trusted_o_auth2_jwt_grant_issuer) | **DELETE** /admin/trust/grants/jwt-bearer/issuers/{id} | Delete Trusted OAuth2 JWT Bearer Grant Type Issuer
[**get_o_auth2_client**](OAuth2Api.md#get_o_auth2_client) | **GET** /admin/clients/{id} | Get an OAuth 2.0 Client
[**get_o_auth2_consent_request**](OAuth2Api.md#get_o_auth2_consent_request) | **GET** /admin/oauth2/auth/requests/consent | Get OAuth 2.0 Consent Request
[**get_o_auth2_login_request**](OAuth2Api.md#get_o_auth2_login_request) | **GET** /admin/oauth2/auth/requests/login | Get OAuth 2.0 Login Request
[**get_o_auth2_logout_request**](OAuth2Api.md#get_o_auth2_logout_request) | **GET** /admin/oauth2/auth/requests/logout | Get OAuth 2.0 Session Logout Request
[**get_trusted_o_auth2_jwt_grant_issuer**](OAuth2Api.md#get_trusted_o_auth2_jwt_grant_issuer) | **GET** /admin/trust/grants/jwt-bearer/issuers/{id} | Get Trusted OAuth2 JWT Bearer Grant Type Issuer
[**introspect_o_auth2_token**](OAuth2Api.md#introspect_o_auth2_token) | **POST** /admin/oauth2/introspect | Introspect OAuth2 Access and Refresh Tokens
[**list_o_auth2_clients**](OAuth2Api.md#list_o_auth2_clients) | **GET** /admin/clients | List OAuth 2.0 Clients
[**list_o_auth2_consent_sessions**](OAuth2Api.md#list_o_auth2_consent_sessions) | **GET** /admin/oauth2/auth/sessions/consent | List OAuth 2.0 Consent Sessions of a Subject
[**list_trusted_o_auth2_jwt_grant_issuers**](OAuth2Api.md#list_trusted_o_auth2_jwt_grant_issuers) | **GET** /admin/trust/grants/jwt-bearer/issuers | List Trusted OAuth2 JWT Bearer Grant Type Issuers
[**o_auth2_authorize**](OAuth2Api.md#o_auth2_authorize) | **GET** /oauth2/auth | OAuth 2.0 Authorize Endpoint
[**o_auth2_device_flow**](OAuth2Api.md#o_auth2_device_flow) | **POST** /oauth2/device/auth | OAuth 2.0 Device Authorization Endpoint
[**oauth2_token_exchange**](OAuth2Api.md#oauth2_token_exchange) | **POST** /oauth2/token | The OAuth 2.0 Token Endpoint
[**patch_o_auth2_client**](OAuth2Api.md#patch_o_auth2_client) | **PATCH** /admin/clients/{id} | Patch OAuth 2.0 Client
[**perform_o_auth2_device_verification_flow**](OAuth2Api.md#perform_o_auth2_device_verification_flow) | **GET** /oauth2/device/verify | OAuth 2.0 Device Verification Endpoint
[**reject_o_auth2_consent_request**](OAuth2Api.md#reject_o_auth2_consent_request) | **PUT** /admin/oauth2/auth/requests/consent/reject | Reject OAuth 2.0 Consent Request
[**reject_o_auth2_login_request**](OAuth2Api.md#reject_o_auth2_login_request) | **PUT** /admin/oauth2/auth/requests/login/reject | Reject OAuth 2.0 Login Request
[**reject_o_auth2_logout_request**](OAuth2Api.md#reject_o_auth2_logout_request) | **PUT** /admin/oauth2/auth/requests/logout/reject | Reject OAuth 2.0 Session Logout Request
[**revoke_o_auth2_consent_sessions**](OAuth2Api.md#revoke_o_auth2_consent_sessions) | **DELETE** /admin/oauth2/auth/sessions/consent | Revoke OAuth 2.0 Consent Sessions of a Subject
[**revoke_o_auth2_login_sessions**](OAuth2Api.md#revoke_o_auth2_login_sessions) | **DELETE** /admin/oauth2/auth/sessions/login | Revoke OAuth 2.0 Login Sessions by Subject or Session ID
[**revoke_o_auth2_token**](OAuth2Api.md#revoke_o_auth2_token) | **POST** /oauth2/revoke | Revoke OAuth 2.0 Access or Refresh Token
[**rotate_o_auth2_client_secret**](OAuth2Api.md#rotate_o_auth2_client_secret) | **POST** /admin/clients/{id}/secrets/rotate | Rotate OAuth 2.0 Client Secret
[**set_o_auth2_client**](OAuth2Api.md#set_o_auth2_client) | **PUT** /admin/clients/{id} | Set OAuth 2.0 Client
[**set_o_auth2_client_lifespans**](OAuth2Api.md#set_o_auth2_client_lifespans) | **PUT** /admin/clients/{id}/lifespans | Set OAuth 2.0 Client Token Lifespans
[**trust_o_auth2_jwt_grant_issuer**](OAuth2Api.md#trust_o_auth2_jwt_grant_issuer) | **POST** /admin/trust/grants/jwt-bearer/issuers | Trust OAuth2 JWT Bearer Grant Type Issuer



## accept_o_auth2_consent_request

> models::OAuth2RedirectTo accept_o_auth2_consent_request(consent_challenge, accept_o_auth2_consent_request)
Accept OAuth 2.0 Consent Request

After the end-user logged in, Ory redirects the browser to your consent UI with a `consent_challenge` query parameter. The consent UI uses the challenge to fetch the consent request, asks the end-user whether the OAuth 2.0 client that started the flow may access resources on their behalf, and then accepts or rejects the request.  A consent challenge is valid until `ttl.login_consent_request` (30 minutes by default) after the authorization request started. An expired challenge returns `401` with the error `request_unauthorized`, and an unknown challenge returns `404`.  This endpoint tells Ory that the end-user authorized the OAuth 2.0 client. The request body contains the granted scopes and audiences, session data for the tokens, and whether Ory should remember the consent for later requests. The response contains the URL to redirect the browser to.  In Ory Network, the Ory Account Experience is the default consent UI.

### Example

```rust
use ory_client::apis::configuration::Configuration;
use ory_client::apis::o_auth2_api;

#[tokio::main]
async fn main() {
    let mut configuration = Configuration::new();
    configuration.bearer_access_token = Some("ory_pat_...".to_owned());
    let consent_challenge = "Yiou_TZPgW3E8p3aL7zNJWM3AOCGkqL5IOETK9cUYuLArlTFuXnrjCeud7Zo38p-"; // String | OAuth 2.0 Consent Request Challenge
    let accept_o_auth2_consent_request = Some(Default::default()); // AcceptOAuth2ConsentRequest (optional)
    match o_auth2_api::accept_o_auth2_consent_request(&configuration, consent_challenge, accept_o_auth2_consent_request).await {
        Ok(response) => println!("OAuth2Api::accept_o_auth2_consent_request: {:?}", response),
        Err(error) => eprintln!("Error calling OAuth2Api::accept_o_auth2_consent_request: {:?}", error),
    }
}
```

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**consent_challenge** | **String** | OAuth 2.0 Consent Request Challenge | [required] |
**accept_o_auth2_consent_request** | Option<[**AcceptOAuth2ConsentRequest**](AcceptOAuth2ConsentRequest.md)> |  |  |

### Return type

[**models::OAuth2RedirectTo**](oAuth2RedirectTo.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## accept_o_auth2_login_request

> models::OAuth2RedirectTo accept_o_auth2_login_request(login_challenge, accept_o_auth2_login_request)
Accept OAuth 2.0 Login Request

When an authorization code, hybrid, implicit, or device flow starts, Ory redirects the end-user's browser to your login UI with a `login_challenge` query parameter. The login UI uses the challenge to fetch the login request, authenticates the end-user, and then accepts or rejects the request.  A login challenge is valid until `ttl.login_consent_request` (30 minutes by default) after the authorization request started. An expired challenge returns `401` with the error `request_unauthorized`, and an unknown challenge returns `404`.  This endpoint tells Ory that the end-user authenticated. The request body contains the end-user's ID (`subject`) and whether Ory should remember the login session in a browser cookie for later authorization requests. The response contains the URL to redirect the browser to.  Ory remembers only the subject and the authentication time with a login session. When `skip` is `true`, send `acr`, `amr`, `context`, and `force_subject_identifier` again; Ory doesn't reuse the values of earlier logins.

### Example

```rust
use ory_client::apis::configuration::Configuration;
use ory_client::apis::o_auth2_api;

#[tokio::main]
async fn main() {
    let mut configuration = Configuration::new();
    configuration.bearer_access_token = Some("ory_pat_...".to_owned());
    let login_challenge = "GvF-I-LLmN7vHXkbvI29eI4gPsLSA2YC8ODmBOTJ9Wmqdw2moMTC_1DCPZWvdAl0"; // String | OAuth 2.0 Login Request Challenge
    let accept_o_auth2_login_request = Some(Default::default()); // AcceptOAuth2LoginRequest (optional)
    match o_auth2_api::accept_o_auth2_login_request(&configuration, login_challenge, accept_o_auth2_login_request).await {
        Ok(response) => println!("OAuth2Api::accept_o_auth2_login_request: {:?}", response),
        Err(error) => eprintln!("Error calling OAuth2Api::accept_o_auth2_login_request: {:?}", error),
    }
}
```

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**login_challenge** | **String** | OAuth 2.0 Login Request Challenge | [required] |
**accept_o_auth2_login_request** | Option<[**AcceptOAuth2LoginRequest**](AcceptOAuth2LoginRequest.md)> |  |  |

### Return type

[**models::OAuth2RedirectTo**](oAuth2RedirectTo.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## accept_o_auth2_logout_request

> models::OAuth2RedirectTo accept_o_auth2_logout_request(logout_challenge)
Accept OAuth 2.0 Session Logout Request

Confirms a logout request. The response contains a `redirect_to` URL; redirect the browser there. When the browser follows it, Ory ends the login session, notifies clients through OpenID Connect front-channel and back-channel logout, and redirects the browser to the client's `post_logout_redirect_uri` or to the default post-logout URL. The logout challenge stays valid until `expires_at`.

### Example

```rust
use ory_client::apis::configuration::Configuration;
use ory_client::apis::o_auth2_api;

#[tokio::main]
async fn main() {
    let mut configuration = Configuration::new();
    configuration.bearer_access_token = Some("ory_pat_...".to_owned());
    let logout_challenge = "KHlGmYy1En25m1UTuYwwdtIRFq8gHXcdxGDDH79POY220qMiZekUi_IvwVzl8pzK"; // String | OAuth 2.0 Logout Request Challenge
    match o_auth2_api::accept_o_auth2_logout_request(&configuration, logout_challenge).await {
        Ok(response) => println!("OAuth2Api::accept_o_auth2_logout_request: {:?}", response),
        Err(error) => eprintln!("Error calling OAuth2Api::accept_o_auth2_logout_request: {:?}", error),
    }
}
```

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**logout_challenge** | **String** | OAuth 2.0 Logout Request Challenge | [required] |

### Return type

[**models::OAuth2RedirectTo**](oAuth2RedirectTo.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## accept_user_code_request

> models::OAuth2RedirectTo accept_user_code_request(device_challenge, accept_device_user_code_request)
Accept OAuth 2.0 Device User Code Request

Checks the user code that the end-user entered in your device verification UI. If it belongs to an active device authorization request, the response contains a `redirect_to` URL; redirect the browser there to continue with the login and consent flow for the client that started the device authorization. Ory marks the user code as used when that flow completes. An unknown or expired user code returns `400`.

### Example

```rust
use ory_client::apis::configuration::Configuration;
use ory_client::apis::o_auth2_api;

#[tokio::main]
async fn main() {
    let mut configuration = Configuration::new();
    configuration.bearer_access_token = Some("ory_pat_...".to_owned());
    let device_challenge = "gGrgELxqz78zfdC8Lyp7DgJwWyHFvsNn7F19t2ASbZX7XZGlavSN4UHI-vqJUVQH"; // String | The `device_challenge` query parameter that Ory appended to the device verification URL.
    let accept_device_user_code_request = Some(Default::default()); // AcceptDeviceUserCodeRequest (optional)
    match o_auth2_api::accept_user_code_request(&configuration, device_challenge, accept_device_user_code_request).await {
        Ok(response) => println!("OAuth2Api::accept_user_code_request: {:?}", response),
        Err(error) => eprintln!("Error calling OAuth2Api::accept_user_code_request: {:?}", error),
    }
}
```

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**device_challenge** | **String** | The `device_challenge` query parameter that Ory appended to the device verification URL. | [required] |
**accept_device_user_code_request** | Option<[**AcceptDeviceUserCodeRequest**](AcceptDeviceUserCodeRequest.md)> |  |  |

### Return type

[**models::OAuth2RedirectTo**](oAuth2RedirectTo.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_o_auth2_client

> models::OAuth2Client create_o_auth2_client(o_auth2_client)
Create OAuth 2.0 Client

Create a new OAuth 2.0 client. If you pass `client_secret` the secret is used, otherwise a random secret is generated. The secret is echoed in the response. It is not possible to retrieve it later on.  The response also contains a registration access token for the OpenID Connect Dynamic Client Registration endpoints. If a client with the same ID exists, or was deleted a short time ago, the request fails with `409`.

### Example

```rust
use ory_client::apis::configuration::Configuration;
use ory_client::apis::o_auth2_api;

#[tokio::main]
async fn main() {
    let mut configuration = Configuration::new();
    configuration.bearer_access_token = Some("ory_pat_...".to_owned());
    let o_auth2_client = Default::default(); // OAuth2Client | OAuth 2.0 Client Request Body
    match o_auth2_api::create_o_auth2_client(&configuration, o_auth2_client).await {
        Ok(response) => println!("OAuth2Api::create_o_auth2_client: {:?}", response),
        Err(error) => eprintln!("Error calling OAuth2Api::create_o_auth2_client: {:?}", error),
    }
}
```

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**o_auth2_client** | [**OAuth2Client**](OAuth2Client.md) | OAuth 2.0 Client Request Body | [required] |

### Return type

[**models::OAuth2Client**](oAuth2Client.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_o_auth2_client

> delete_o_auth2_client(id, client_id)
Delete OAuth 2.0 Client

Deletes an OAuth 2.0 client and the data that belongs to it, such as its tokens and consent sessions. Deleting a client that does not exist fails with `404`. The client ID stays reserved for a short time after the deletion; creating a client with that ID during this time fails with `409`.

### Example

```rust
use ory_client::apis::configuration::Configuration;
use ory_client::apis::o_auth2_api;

#[tokio::main]
async fn main() {
    let mut configuration = Configuration::new();
    configuration.bearer_access_token = Some("ory_pat_...".to_owned());
    let id = "f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c"; // String | The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to `-` and send the ID in the `client_id` query parameter.
    let client_id = None; // String | The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the `id` path parameter to `-` and send the client ID in this parameter. If you set `id` to another value, both must name the same client, or the request fails with `400`. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: `client_id=https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json` (optional)
    match o_auth2_api::delete_o_auth2_client(&configuration, id, client_id).await {
        Ok(_) => println!("OAuth2Api::delete_o_auth2_client"),
        Err(error) => eprintln!("Error calling OAuth2Api::delete_o_auth2_client: {:?}", error),
    }
}
```

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to `-` and send the ID in the `client_id` query parameter. | [required] |
**client_id** | Option<**String**> | The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the `id` path parameter to `-` and send the client ID in this parameter. If you set `id` to another value, both must name the same client, or the request fails with `400`. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: `client_id=https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json` |  |

### Return type

 (empty response body)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_o_auth2_token

> delete_o_auth2_token(client_id)
Delete All Access Tokens of an OAuth 2.0 Client

Deletes all access tokens issued to the OAuth 2.0 client. Refresh tokens are not deleted, so the client can still use them to get new access tokens. To revoke a client's tokens completely, revoke its refresh tokens or its consent sessions. JWT access tokens remain valid for resource servers that verify them without introspection until they expire. The endpoint returns status 204 even if the client has no access tokens.

### Example

```rust
use ory_client::apis::configuration::Configuration;
use ory_client::apis::o_auth2_api;

#[tokio::main]
async fn main() {
    let mut configuration = Configuration::new();
    configuration.bearer_access_token = Some("ory_pat_...".to_owned());
    let client_id = "f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c"; // String | OAuth 2.0 Client ID
    match o_auth2_api::delete_o_auth2_token(&configuration, client_id).await {
        Ok(_) => println!("OAuth2Api::delete_o_auth2_token"),
        Err(error) => eprintln!("Error calling OAuth2Api::delete_o_auth2_token: {:?}", error),
    }
}
```

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**client_id** | **String** | OAuth 2.0 Client ID | [required] |

### Return type

 (empty response body)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_rotated_o_auth2_client_secrets

> models::OAuth2Client delete_rotated_o_auth2_client_secrets(id, client_id)
Delete Rotated OAuth 2.0 Client Secrets

Removes all rotated secrets from an OAuth 2.0 client. This should be called after all services have been updated to use the new secret and the old secrets are no longer needed.  Only clients that use the `client_secret_basic` or `client_secret_post` authentication method have rotated secrets; for other clients, the request fails with `400`.

### Example

```rust
use ory_client::apis::configuration::Configuration;
use ory_client::apis::o_auth2_api;

#[tokio::main]
async fn main() {
    let mut configuration = Configuration::new();
    configuration.bearer_access_token = Some("ory_pat_...".to_owned());
    let id = "f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c"; // String | The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to `-` and send the ID in the `client_id` query parameter.
    let client_id = None; // String | The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the `id` path parameter to `-` and send the client ID in this parameter. If you set `id` to another value, both must name the same client, or the request fails with `400`. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: `client_id=https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json` (optional)
    match o_auth2_api::delete_rotated_o_auth2_client_secrets(&configuration, id, client_id).await {
        Ok(response) => println!("OAuth2Api::delete_rotated_o_auth2_client_secrets: {:?}", response),
        Err(error) => eprintln!("Error calling OAuth2Api::delete_rotated_o_auth2_client_secrets: {:?}", error),
    }
}
```

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to `-` and send the ID in the `client_id` query parameter. | [required] |
**client_id** | Option<**String**> | The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the `id` path parameter to `-` and send the client ID in this parameter. If you set `id` to another value, both must name the same client, or the request fails with `400`. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: `client_id=https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json` |  |

### Return type

[**models::OAuth2Client**](oAuth2Client.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_trusted_o_auth2_jwt_grant_issuer

> delete_trusted_o_auth2_jwt_grant_issuer(id)
Delete Trusted OAuth2 JWT Bearer Grant Type Issuer

Use this endpoint to delete a trust relationship of the JWT bearer grant. The ID is the one returned when you created the trust relationship.

### Example

```rust
use ory_client::apis::configuration::Configuration;
use ory_client::apis::o_auth2_api;

#[tokio::main]
async fn main() {
    let mut configuration = Configuration::new();
    configuration.bearer_access_token = Some("ory_pat_...".to_owned());
    let id = "c7e2a9d4-5b1f-4e8a-a3c6-9d0b2f4e6a81"; // String | The ID of the trust relationship.
    match o_auth2_api::delete_trusted_o_auth2_jwt_grant_issuer(&configuration, id).await {
        Ok(_) => println!("OAuth2Api::delete_trusted_o_auth2_jwt_grant_issuer"),
        Err(error) => eprintln!("Error calling OAuth2Api::delete_trusted_o_auth2_jwt_grant_issuer: {:?}", error),
    }
}
```

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | The ID of the trust relationship. | [required] |

### Return type

 (empty response body)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_o_auth2_client

> models::OAuth2Client get_o_auth2_client(id, client_id)
Get an OAuth 2.0 Client

Get an OAuth 2.0 client by its ID. This endpoint never returns the client secret.

### Example

```rust
use ory_client::apis::configuration::Configuration;
use ory_client::apis::o_auth2_api;

#[tokio::main]
async fn main() {
    let mut configuration = Configuration::new();
    configuration.bearer_access_token = Some("ory_pat_...".to_owned());
    let id = "f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c"; // String | The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to `-` and send the ID in the `client_id` query parameter.
    let client_id = None; // String | The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the `id` path parameter to `-` and send the client ID in this parameter. If you set `id` to another value, both must name the same client, or the request fails with `400`. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: `client_id=https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json` (optional)
    match o_auth2_api::get_o_auth2_client(&configuration, id, client_id).await {
        Ok(response) => println!("OAuth2Api::get_o_auth2_client: {:?}", response),
        Err(error) => eprintln!("Error calling OAuth2Api::get_o_auth2_client: {:?}", error),
    }
}
```

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to `-` and send the ID in the `client_id` query parameter. | [required] |
**client_id** | Option<**String**> | The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the `id` path parameter to `-` and send the client ID in this parameter. If you set `id` to another value, both must name the same client, or the request fails with `400`. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: `client_id=https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json` |  |

### Return type

[**models::OAuth2Client**](oAuth2Client.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_o_auth2_consent_request

> models::OAuth2ConsentRequest get_o_auth2_consent_request(consent_challenge)
Get OAuth 2.0 Consent Request

After the end-user logged in, Ory redirects the browser to your consent UI with a `consent_challenge` query parameter. The consent UI uses the challenge to fetch the consent request, asks the end-user whether the OAuth 2.0 client that started the flow may access resources on their behalf, and then accepts or rejects the request.  A consent challenge is valid until `ttl.login_consent_request` (30 minutes by default) after the authorization request started. An expired challenge returns `401` with the error `request_unauthorized`, and an unknown challenge returns `404`.  In Ory Network, the Ory Account Experience is the default consent UI.

### Example

```rust
use ory_client::apis::configuration::Configuration;
use ory_client::apis::o_auth2_api;

#[tokio::main]
async fn main() {
    let mut configuration = Configuration::new();
    configuration.bearer_access_token = Some("ory_pat_...".to_owned());
    let consent_challenge = "Yiou_TZPgW3E8p3aL7zNJWM3AOCGkqL5IOETK9cUYuLArlTFuXnrjCeud7Zo38p-"; // String | OAuth 2.0 Consent Request Challenge
    match o_auth2_api::get_o_auth2_consent_request(&configuration, consent_challenge).await {
        Ok(response) => println!("OAuth2Api::get_o_auth2_consent_request: {:?}", response),
        Err(error) => eprintln!("Error calling OAuth2Api::get_o_auth2_consent_request: {:?}", error),
    }
}
```

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**consent_challenge** | **String** | OAuth 2.0 Consent Request Challenge | [required] |

### Return type

[**models::OAuth2ConsentRequest**](oAuth2ConsentRequest.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_o_auth2_login_request

> models::OAuth2LoginRequest get_o_auth2_login_request(login_challenge)
Get OAuth 2.0 Login Request

When an authorization code, hybrid, implicit, or device flow starts, Ory redirects the end-user's browser to your login UI with a `login_challenge` query parameter. The login UI uses the challenge to fetch the login request, authenticates the end-user, and then accepts or rejects the request.  A login challenge is valid until `ttl.login_consent_request` (30 minutes by default) after the authorization request started. An expired challenge returns `401` with the error `request_unauthorized`, and an unknown challenge returns `404`.  In Ory Network, the Ory Account Experience is the default login UI.

### Example

```rust
use ory_client::apis::configuration::Configuration;
use ory_client::apis::o_auth2_api;

#[tokio::main]
async fn main() {
    let mut configuration = Configuration::new();
    configuration.bearer_access_token = Some("ory_pat_...".to_owned());
    let login_challenge = "GvF-I-LLmN7vHXkbvI29eI4gPsLSA2YC8ODmBOTJ9Wmqdw2moMTC_1DCPZWvdAl0"; // String | OAuth 2.0 Login Request Challenge
    match o_auth2_api::get_o_auth2_login_request(&configuration, login_challenge).await {
        Ok(response) => println!("OAuth2Api::get_o_auth2_login_request: {:?}", response),
        Err(error) => eprintln!("Error calling OAuth2Api::get_o_auth2_login_request: {:?}", error),
    }
}
```

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**login_challenge** | **String** | OAuth 2.0 Login Request Challenge | [required] |

### Return type

[**models::OAuth2LoginRequest**](oAuth2LoginRequest.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_o_auth2_logout_request

> models::OAuth2LogoutRequest get_o_auth2_logout_request(logout_challenge)
Get OAuth 2.0 Session Logout Request

Returns the logout request identified by the `logout_challenge` query parameter that Ory appended to the URL of your logout UI. Use it to show the end-user which session ends and which client asked for it.

### Example

```rust
use ory_client::apis::configuration::Configuration;
use ory_client::apis::o_auth2_api;

#[tokio::main]
async fn main() {
    let mut configuration = Configuration::new();
    configuration.bearer_access_token = Some("ory_pat_...".to_owned());
    let logout_challenge = "KHlGmYy1En25m1UTuYwwdtIRFq8gHXcdxGDDH79POY220qMiZekUi_IvwVzl8pzK"; // String | OAuth 2.0 Logout Request Challenge
    match o_auth2_api::get_o_auth2_logout_request(&configuration, logout_challenge).await {
        Ok(response) => println!("OAuth2Api::get_o_auth2_logout_request: {:?}", response),
        Err(error) => eprintln!("Error calling OAuth2Api::get_o_auth2_logout_request: {:?}", error),
    }
}
```

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**logout_challenge** | **String** | OAuth 2.0 Logout Request Challenge | [required] |

### Return type

[**models::OAuth2LogoutRequest**](oAuth2LogoutRequest.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_trusted_o_auth2_jwt_grant_issuer

> models::TrustedOAuth2JwtGrantIssuer get_trusted_o_auth2_jwt_grant_issuer(id)
Get Trusted OAuth2 JWT Bearer Grant Type Issuer

Use this endpoint to get a trust relationship of the JWT bearer grant. The ID is the one returned when you created the trust relationship.

### Example

```rust
use ory_client::apis::configuration::Configuration;
use ory_client::apis::o_auth2_api;

#[tokio::main]
async fn main() {
    let mut configuration = Configuration::new();
    configuration.bearer_access_token = Some("ory_pat_...".to_owned());
    let id = "c7e2a9d4-5b1f-4e8a-a3c6-9d0b2f4e6a81"; // String | The ID of the trust relationship.
    match o_auth2_api::get_trusted_o_auth2_jwt_grant_issuer(&configuration, id).await {
        Ok(response) => println!("OAuth2Api::get_trusted_o_auth2_jwt_grant_issuer: {:?}", response),
        Err(error) => eprintln!("Error calling OAuth2Api::get_trusted_o_auth2_jwt_grant_issuer: {:?}", error),
    }
}
```

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | The ID of the trust relationship. | [required] |

### Return type

[**models::TrustedOAuth2JwtGrantIssuer**](trustedOAuth2JwtGrantIssuer.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## introspect_o_auth2_token

> models::IntrospectedOAuth2Token introspect_o_auth2_token(token, scope, token_type_hint)
Introspect OAuth2 Access and Refresh Tokens

Checks whether an access or refresh token is active, that is, neither expired nor revoked, and returns its metadata. An inactive or unknown token returns status 200 with `{\"active\": false}`. You can add data to the `ext` field by setting `session.access_token` when you accept the consent request.

### Example

```rust
use ory_client::apis::configuration::Configuration;
use ory_client::apis::o_auth2_api;

#[tokio::main]
async fn main() {
    let mut configuration = Configuration::new();
    configuration.bearer_access_token = Some("ory_pat_...".to_owned());
    let token = "token_example"; // String | The string value of the token. For access tokens, this is the \\\"access_token\\\" value returned from the token endpoint defined in OAuth 2.0. For refresh tokens, this is the \\\"refresh_token\\\" value returned.
    let scope = None; // String | Space-delimited scopes that the token must have. If the token lacks any of them, `active` is `false`. (optional)
    let token_type_hint = None; // String | The type of the token, `access_token` or `refresh_token`. The server uses it to look up the token faster and still introspects a token of the other type. (optional)
    match o_auth2_api::introspect_o_auth2_token(&configuration, token, scope, token_type_hint).await {
        Ok(response) => println!("OAuth2Api::introspect_o_auth2_token: {:?}", response),
        Err(error) => eprintln!("Error calling OAuth2Api::introspect_o_auth2_token: {:?}", error),
    }
}
```

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**token** | **String** | The string value of the token. For access tokens, this is the \\\"access_token\\\" value returned from the token endpoint defined in OAuth 2.0. For refresh tokens, this is the \\\"refresh_token\\\" value returned. | [required] |
**scope** | Option<**String**> | Space-delimited scopes that the token must have. If the token lacks any of them, `active` is `false`. |  |
**token_type_hint** | Option<**String**> | The type of the token, `access_token` or `refresh_token`. The server uses it to look up the token faster and still introspects a token of the other type. |  |

### Return type

[**models::IntrospectedOAuth2Token**](introspectedOAuth2Token.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: application/x-www-form-urlencoded
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_o_auth2_clients

> Vec<models::OAuth2Client> list_o_auth2_clients(page_size, page_token, client_name, owner)
List OAuth 2.0 Clients

Lists the OAuth 2.0 clients, ordered by client ID. The response never includes client secrets.  The list is paginated: it returns up to `page_size` clients, 100 by default and at most 500. Follow the `next` link in the `Link` response header to get the next page.

### Example

```rust
use ory_client::apis::configuration::Configuration;
use ory_client::apis::o_auth2_api;

#[tokio::main]
async fn main() {
    let mut configuration = Configuration::new();
    configuration.bearer_access_token = Some("ory_pat_...".to_owned());
    let page_size = None; // i64 | The number of items per page. Values above the maximum are reduced to the maximum. For details on pagination, see the [pagination documentation](https://www.ory.com/docs/ecosystem/api-design#pagination). (optional)
    let page_token = None; // String | The `page_token` of the `next` link in the `Link` header of the previous page. Omit it to get the first page. (optional)
    let client_name = None; // String | Only return clients whose `client_name` is exactly this value.  URL-encoded in the query: `client_name=Example%20App` (optional)
    let owner = None; // String | Only return clients whose `owner` is exactly this value. (optional)
    match o_auth2_api::list_o_auth2_clients(&configuration, page_size, page_token, client_name, owner).await {
        Ok(response) => println!("OAuth2Api::list_o_auth2_clients: {:?}", response),
        Err(error) => eprintln!("Error calling OAuth2Api::list_o_auth2_clients: {:?}", error),
    }
}
```

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**page_size** | Option<**i64**> | The number of items per page. Values above the maximum are reduced to the maximum. For details on pagination, see the [pagination documentation](https://www.ory.com/docs/ecosystem/api-design#pagination). |  |[default to 100]
**page_token** | Option<**String**> | The `page_token` of the `next` link in the `Link` header of the previous page. Omit it to get the first page. |  |
**client_name** | Option<**String**> | Only return clients whose `client_name` is exactly this value.  URL-encoded in the query: `client_name=Example%20App` |  |
**owner** | Option<**String**> | Only return clients whose `owner` is exactly this value. |  |

### Return type

[**Vec<models::OAuth2Client>**](oAuth2Client.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_o_auth2_consent_sessions

> Vec<models::OAuth2ConsentSession> list_o_auth2_consent_sessions(subject, page_size, page_token, login_session_id)
List OAuth 2.0 Consent Sessions of a Subject

This endpoint lists the consent sessions that a subject granted, with the client and the granted scopes and audiences. The list includes consent sessions granted without `remember`. It excludes authorizations in which consent was skipped, consent sessions whose `remember_for` has elapsed, and consent sessions of deleted clients. If the subject is unknown or has not granted any consent yet, the endpoint returns an empty JSON array.  The results are paginated: follow the `next` link in the `Link` header until it is absent. A page can contain fewer items than `page_size`.

### Example

```rust
use ory_client::apis::configuration::Configuration;
use ory_client::apis::o_auth2_api;

#[tokio::main]
async fn main() {
    let mut configuration = Configuration::new();
    configuration.bearer_access_token = Some("ory_pat_...".to_owned());
    let subject = "d7ef54b1-ec15-46e6-bccb-524b82c035e6"; // String | The subject to list the consent sessions for.
    let page_size = None; // i64 | The number of items per page. Values above the maximum are reduced to the maximum. For details on pagination, see the [pagination documentation](https://www.ory.com/docs/ecosystem/api-design#pagination). (optional)
    let page_token = None; // String | The `page_token` of the `next` link in the `Link` header of the previous page. Omit it to get the first page. (optional)
    let login_session_id = None; // String | The login session id to list the consent sessions for. (optional)
    match o_auth2_api::list_o_auth2_consent_sessions(&configuration, subject, page_size, page_token, login_session_id).await {
        Ok(response) => println!("OAuth2Api::list_o_auth2_consent_sessions: {:?}", response),
        Err(error) => eprintln!("Error calling OAuth2Api::list_o_auth2_consent_sessions: {:?}", error),
    }
}
```

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**subject** | **String** | The subject to list the consent sessions for. | [required] |
**page_size** | Option<**i64**> | The number of items per page. Values above the maximum are reduced to the maximum. For details on pagination, see the [pagination documentation](https://www.ory.com/docs/ecosystem/api-design#pagination). |  |[default to 100]
**page_token** | Option<**String**> | The `page_token` of the `next` link in the `Link` header of the previous page. Omit it to get the first page. |  |
**login_session_id** | Option<**String**> | The login session id to list the consent sessions for. |  |

### Return type

[**Vec<models::OAuth2ConsentSession>**](oAuth2ConsentSession.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_trusted_o_auth2_jwt_grant_issuers

> Vec<models::TrustedOAuth2JwtGrantIssuer> list_trusted_o_auth2_jwt_grant_issuers(page_size, page_token, issuer)
List Trusted OAuth2 JWT Bearer Grant Type Issuers

Use this endpoint to list the trust relationships of the JWT bearer grant, including expired ones, which stay until you delete them. The list is paginated: follow the `next` link in the `Link` response header to get the next page.

### Example

```rust
use ory_client::apis::configuration::Configuration;
use ory_client::apis::o_auth2_api;

#[tokio::main]
async fn main() {
    let mut configuration = Configuration::new();
    configuration.bearer_access_token = Some("ory_pat_...".to_owned());
    let page_size = None; // i64 | The number of items per page. Values above the maximum are reduced to the maximum. For details on pagination, see the [pagination documentation](https://www.ory.com/docs/ecosystem/api-design#pagination). (optional)
    let page_token = None; // String | The `page_token` of the `next` link in the `Link` header of the previous page. Omit it to get the first page. (optional)
    let issuer = None; // String | If set, only trust relationships with this issuer are returned.  URL-encoded in the query: `issuer=https%3A%2F%2Fjwt-idp.example.com` (optional)
    match o_auth2_api::list_trusted_o_auth2_jwt_grant_issuers(&configuration, page_size, page_token, issuer).await {
        Ok(response) => println!("OAuth2Api::list_trusted_o_auth2_jwt_grant_issuers: {:?}", response),
        Err(error) => eprintln!("Error calling OAuth2Api::list_trusted_o_auth2_jwt_grant_issuers: {:?}", error),
    }
}
```

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**page_size** | Option<**i64**> | The number of items per page. Values above the maximum are reduced to the maximum. For details on pagination, see the [pagination documentation](https://www.ory.com/docs/ecosystem/api-design#pagination). |  |[default to 100]
**page_token** | Option<**String**> | The `page_token` of the `next` link in the `Link` header of the previous page. Omit it to get the first page. |  |
**issuer** | Option<**String**> | If set, only trust relationships with this issuer are returned.  URL-encoded in the query: `issuer=https%3A%2F%2Fjwt-idp.example.com` |  |

### Return type

[**Vec<models::TrustedOAuth2JwtGrantIssuer>**](trustedOAuth2JwtGrantIssuer.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## o_auth2_authorize

> String o_auth2_authorize(resource, response_type, client_id, redirect_uri, scope, state, nonce, code_challenge, code_challenge_method, response_mode, audience, prompt, max_age, id_token_hint, login_hint, acr_values, ui_locales, display, request, request_uri, identity_schema)
OAuth 2.0 Authorize Endpoint

Use an OAuth 2.0 and OpenID Connect library for your programming language instead of the Ory SDK to call this endpoint. You can find libraries at https://oauth.net/code/. The SDK includes this endpoint only for technical reasons.  Errors are returned to the client's `redirect_uri` as `error` and `error_description` parameters. If the request has no valid redirect URI, the end-user is redirected to the error UI instead. The endpoint also accepts the parameters as a form-encoded POST request.

### Example

```rust
use ory_client::apis::configuration::Configuration;
use ory_client::apis::o_auth2_api;

#[tokio::main]
async fn main() {
    let mut configuration = Configuration::new();
    let resource = None; // Vec<String> | An RFC 8707 resource indicator, repeated for several resources. When resource indicators are enabled (`feature_flags.resource_indicators_enabled`), each value must be an absolute URI without a fragment that exactly matches an entry in the client's `audience` list; otherwise, the request fails with `invalid_target`. The consent request lists the requested resources. When resource indicators are disabled, the parameter is ignored.  URL-encoded in the query: `resource=https%3A%2F%2Fapi.example.com` (optional)
    let response_type = None; // String | The response type determines the flow. Required. `code` starts the authorization code flow. The values `id_token`, `token`, and their space-delimited combinations with `code` start the implicit and hybrid flows, which require the client to have the `implicit` grant type. (optional)
    let client_id = None; // String | The ID of the OAuth 2.0 client. Required. (optional)
    let redirect_uri = None; // String | The URL to send the authorization response to. It must exactly match one of the client's `redirect_uris`. Required for OpenID Connect requests and for clients with more than one redirect URI. A loopback redirect URI (`http://127.0.0.1` or `http://[::1]`) matches any port.  URL-encoded in the query: `redirect_uri=https%3A%2F%2Fapp.example.com%2Foauth2%2Fcallback` (optional)
    let scope = None; // String | The space-delimited scopes the client requests. Each scope must be allowed for the client. `openid` makes the request an OpenID Connect request, and `offline_access` or `offline` requests a refresh token.  URL-encoded in the query: `scope=openid%20offline_access` (optional)
    let state = None; // String | An opaque value that the authorization response returns unchanged, to protect against cross-site request forgery. Required. It must be at least 8 characters long. (optional)
    let nonce = None; // String | A value that the ID token returns unchanged, to protect against replay attacks. Required for the implicit and hybrid flows that return an ID token. It must be at least 8 characters long. (optional)
    let code_challenge = None; // String | The PKCE code challenge (RFC 7636), derived from the `code_verifier` that the client sends to the token endpoint. With `S256`, it is the SHA-256 hash of the verifier, base64url-encoded without padding. With `plain`, it is the verifier itself. Required when the server or the client enforces PKCE. (optional)
    let code_challenge_method = None; // String | The PKCE code challenge method. Use `S256`. `plain` works only if the server allows it, as `code_challenge_methods_supported` in the discovery document shows. (optional)
    let response_mode = None; // String | How the authorization response is returned to the redirect URI: `query`, `fragment`, or `form_post`. The default is `query` for `response_type=code` and `fragment` for all other response types. (optional)
    let audience = None; // String | The audiences the client requests for the access token, space-delimited or as a repeated parameter. Each audience must match an entry in the client's `audience` list. A URL also matches an entry with the same scheme and host whose path is a prefix of its path.  URL-encoded in the query: `audience=https%3A%2F%2Fapi.example.com` (optional)
    let prompt = None; // String | Space-delimited values that control the login and consent screens: `none` fails instead of showing a screen, `login` and `select_account` show the login screen even if the end-user is logged in, `consent` shows the consent screen even if the end-user consented before, and `registration` shows the registration screen instead of the login screen if a registration URL is configured. (optional)
    let max_age = None; // i64 | The maximum time in seconds since the end-user last authenticated. If it is older, the end-user must log in again. (optional)
    let id_token_hint = None; // String | A previously issued ID token of the end-user. If the end-user is logged in as another subject, the request fails with `login_required`. (optional)
    let login_hint = None; // String | A hint about the end-user's login identifier, such as an email address. The login UI receives it in the login request's `oidc_context`.  URL-encoded in the query: `login_hint=jane.doe%40example.com` (optional)
    let acr_values = None; // String | Space-delimited Authentication Context Class Reference values that the client requests, in order of preference. The login UI receives them in the login request's `oidc_context`. (optional)
    let ui_locales = None; // String | The end-user's preferred languages for the login and consent screens, as space-delimited BCP 47 language tags in order of preference. The login UI receives them in the login request's `oidc_context`.  URL-encoded in the query: `ui_locales=de-DE%20en` (optional)
    let display = None; // String | How the login and consent screens are displayed: `page`, `popup`, `touch`, or `wap`. The login UI receives it in the login request's `oidc_context`. (optional)
    let request = None; // String | A request object (OpenID Connect Core 1.0, Section 6): a JWT whose claims are authorization request parameters. Its claims override the query parameters of the same name. It is used only if `scope` in the query contains `openid`, and the client must have `jwks` or `jwks_uri` set. It must be signed with the client's key using RS256, RS384, RS512, PS256, PS384, PS512, ES256, ES384, ES512, ML-DSA-44, ML-DSA-65, or ML-DSA-87, or the algorithm in the client's `request_object_signing_alg`. A build with the FIPS 140-3 Go Cryptographic Module v1.0.0 does not support ML-DSA. `none` is accepted for unsigned request objects. (optional)
    let request_uri = None; // String | The URL of a request object, which Ory fetches. It must be one of the client's `request_uris`, and it is used only if `scope` contains `openid`.  URL-encoded in the query: `request_uri=https%3A%2F%2Fapp.example.com%2Foauth2%2Frequest.jwt` (optional)
    let identity_schema = None; // String | The ID of the identity schema to use on the login or registration screen. It is passed to the login UI. (optional)
    match o_auth2_api::o_auth2_authorize(&configuration, resource, response_type, client_id, redirect_uri, scope, state, nonce, code_challenge, code_challenge_method, response_mode, audience, prompt, max_age, id_token_hint, login_hint, acr_values, ui_locales, display, request, request_uri, identity_schema).await {
        Ok(response) => println!("OAuth2Api::o_auth2_authorize: {:?}", response),
        Err(error) => eprintln!("Error calling OAuth2Api::o_auth2_authorize: {:?}", error),
    }
}
```

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**resource** | Option<[**Vec<String>**](String.md)> | An RFC 8707 resource indicator, repeated for several resources. When resource indicators are enabled (`feature_flags.resource_indicators_enabled`), each value must be an absolute URI without a fragment that exactly matches an entry in the client's `audience` list; otherwise, the request fails with `invalid_target`. The consent request lists the requested resources. When resource indicators are disabled, the parameter is ignored.  URL-encoded in the query: `resource=https%3A%2F%2Fapi.example.com` |  |
**response_type** | Option<**String**> | The response type determines the flow. Required. `code` starts the authorization code flow. The values `id_token`, `token`, and their space-delimited combinations with `code` start the implicit and hybrid flows, which require the client to have the `implicit` grant type. |  |
**client_id** | Option<**String**> | The ID of the OAuth 2.0 client. Required. |  |
**redirect_uri** | Option<**String**> | The URL to send the authorization response to. It must exactly match one of the client's `redirect_uris`. Required for OpenID Connect requests and for clients with more than one redirect URI. A loopback redirect URI (`http://127.0.0.1` or `http://[::1]`) matches any port.  URL-encoded in the query: `redirect_uri=https%3A%2F%2Fapp.example.com%2Foauth2%2Fcallback` |  |
**scope** | Option<**String**> | The space-delimited scopes the client requests. Each scope must be allowed for the client. `openid` makes the request an OpenID Connect request, and `offline_access` or `offline` requests a refresh token.  URL-encoded in the query: `scope=openid%20offline_access` |  |
**state** | Option<**String**> | An opaque value that the authorization response returns unchanged, to protect against cross-site request forgery. Required. It must be at least 8 characters long. |  |
**nonce** | Option<**String**> | A value that the ID token returns unchanged, to protect against replay attacks. Required for the implicit and hybrid flows that return an ID token. It must be at least 8 characters long. |  |
**code_challenge** | Option<**String**> | The PKCE code challenge (RFC 7636), derived from the `code_verifier` that the client sends to the token endpoint. With `S256`, it is the SHA-256 hash of the verifier, base64url-encoded without padding. With `plain`, it is the verifier itself. Required when the server or the client enforces PKCE. |  |
**code_challenge_method** | Option<**String**> | The PKCE code challenge method. Use `S256`. `plain` works only if the server allows it, as `code_challenge_methods_supported` in the discovery document shows. |  |
**response_mode** | Option<**String**> | How the authorization response is returned to the redirect URI: `query`, `fragment`, or `form_post`. The default is `query` for `response_type=code` and `fragment` for all other response types. |  |
**audience** | Option<**String**> | The audiences the client requests for the access token, space-delimited or as a repeated parameter. Each audience must match an entry in the client's `audience` list. A URL also matches an entry with the same scheme and host whose path is a prefix of its path.  URL-encoded in the query: `audience=https%3A%2F%2Fapi.example.com` |  |
**prompt** | Option<**String**> | Space-delimited values that control the login and consent screens: `none` fails instead of showing a screen, `login` and `select_account` show the login screen even if the end-user is logged in, `consent` shows the consent screen even if the end-user consented before, and `registration` shows the registration screen instead of the login screen if a registration URL is configured. |  |
**max_age** | Option<**i64**> | The maximum time in seconds since the end-user last authenticated. If it is older, the end-user must log in again. |  |
**id_token_hint** | Option<**String**> | A previously issued ID token of the end-user. If the end-user is logged in as another subject, the request fails with `login_required`. |  |
**login_hint** | Option<**String**> | A hint about the end-user's login identifier, such as an email address. The login UI receives it in the login request's `oidc_context`.  URL-encoded in the query: `login_hint=jane.doe%40example.com` |  |
**acr_values** | Option<**String**> | Space-delimited Authentication Context Class Reference values that the client requests, in order of preference. The login UI receives them in the login request's `oidc_context`. |  |
**ui_locales** | Option<**String**> | The end-user's preferred languages for the login and consent screens, as space-delimited BCP 47 language tags in order of preference. The login UI receives them in the login request's `oidc_context`.  URL-encoded in the query: `ui_locales=de-DE%20en` |  |
**display** | Option<**String**> | How the login and consent screens are displayed: `page`, `popup`, `touch`, or `wap`. The login UI receives it in the login request's `oidc_context`. |  |
**request** | Option<**String**> | A request object (OpenID Connect Core 1.0, Section 6): a JWT whose claims are authorization request parameters. Its claims override the query parameters of the same name. It is used only if `scope` in the query contains `openid`, and the client must have `jwks` or `jwks_uri` set. It must be signed with the client's key using RS256, RS384, RS512, PS256, PS384, PS512, ES256, ES384, ES512, ML-DSA-44, ML-DSA-65, or ML-DSA-87, or the algorithm in the client's `request_object_signing_alg`. A build with the FIPS 140-3 Go Cryptographic Module v1.0.0 does not support ML-DSA. `none` is accepted for unsigned request objects. |  |
**request_uri** | Option<**String**> | The URL of a request object, which Ory fetches. It must be one of the client's `request_uris`, and it is used only if `scope` contains `openid`.  URL-encoded in the query: `request_uri=https%3A%2F%2Fapp.example.com%2Foauth2%2Frequest.jwt` |  |
**identity_schema** | Option<**String**> | The ID of the identity schema to use on the login or registration screen. It is passed to the login UI. |  |

### Return type

**String**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/html

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## o_auth2_device_flow

> models::DeviceAuthorization o_auth2_device_flow(client_id, audience, client_assertion, client_assertion_type, client_secret, resource, scope)
OAuth 2.0 Device Authorization Endpoint

Starts the OAuth 2.0 device authorization grant (RFC 8628). The response contains a device code for the device and a user code for the end-user to enter at `verification_uri`. The device then polls the token endpoint with the `urn:ietf:params:oauth:grant-type:device_code` grant, at most once per `interval` seconds. Until the end-user has finished, the token endpoint returns `authorization_pending`. Use an OAuth 2.0 library instead of the Ory SDK to call this endpoint.

### Example

```rust
use ory_client::apis::configuration::Configuration;
use ory_client::apis::o_auth2_api;

#[tokio::main]
async fn main() {
    let mut configuration = Configuration::new();
    configuration.bearer_access_token = Some("ory_pat_...".to_owned());
    let client_id = "client_id_example"; // String | The ID of the OAuth 2.0 client. Required for every client authentication method, including HTTP Basic, and it must match the authenticated client. The client must be allowed to use the `urn:ietf:params:oauth:grant-type:device_code` grant type.
    let audience = None; // String | The audiences the client requests for the access token, space-delimited or as a repeated parameter. Each audience must match an entry in the client's `audience` list. A URL also matches an entry with the same scheme and host whose path is a prefix of its path. (optional)
    let client_assertion = None; // String | A JWT signed with the client's private key, for clients that authenticate with `private_key_jwt` (RFC 7523). Its `iss` and `sub` claims are the client ID, its `jti` claim is a unique value that can be used only once, and its `exp` claim is in the future. Its `aud` claim is the issuer URL as the only value. If strict client assertion validation is turned off, `aud` can also contain the token endpoint URL. (optional)
    let client_assertion_type = None; // String | The type of `client_assertion`, for clients that authenticate with `private_key_jwt`. (optional)
    let client_secret = None; // String | The client secret, for clients that authenticate with `client_secret_post`. (optional)
    let resource = None; // Vec<String> | A repeated RFC 8707 resource indicator. When resource indicators are enabled, each value must be an absolute URI without a fragment that is listed in the client's audience. (optional)
    let scope = None; // String | The space-delimited scopes the client requests. Each scope must be allowed for the client. (optional)
    match o_auth2_api::o_auth2_device_flow(&configuration, client_id, audience, client_assertion, client_assertion_type, client_secret, resource, scope).await {
        Ok(response) => println!("OAuth2Api::o_auth2_device_flow: {:?}", response),
        Err(error) => eprintln!("Error calling OAuth2Api::o_auth2_device_flow: {:?}", error),
    }
}
```

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**client_id** | **String** | The ID of the OAuth 2.0 client. Required for every client authentication method, including HTTP Basic, and it must match the authenticated client. The client must be allowed to use the `urn:ietf:params:oauth:grant-type:device_code` grant type. | [required] |
**audience** | Option<**String**> | The audiences the client requests for the access token, space-delimited or as a repeated parameter. Each audience must match an entry in the client's `audience` list. A URL also matches an entry with the same scheme and host whose path is a prefix of its path. |  |
**client_assertion** | Option<**String**> | A JWT signed with the client's private key, for clients that authenticate with `private_key_jwt` (RFC 7523). Its `iss` and `sub` claims are the client ID, its `jti` claim is a unique value that can be used only once, and its `exp` claim is in the future. Its `aud` claim is the issuer URL as the only value. If strict client assertion validation is turned off, `aud` can also contain the token endpoint URL. |  |
**client_assertion_type** | Option<**String**> | The type of `client_assertion`, for clients that authenticate with `private_key_jwt`. |  |
**client_secret** | Option<**String**> | The client secret, for clients that authenticate with `client_secret_post`. |  |
**resource** | Option<[**Vec<String>**](String.md)> | A repeated RFC 8707 resource indicator. When resource indicators are enabled, each value must be an absolute URI without a fragment that is listed in the client's audience. |  |
**scope** | Option<**String**> | The space-delimited scopes the client requests. Each scope must be allowed for the client. |  |

### Return type

[**models::DeviceAuthorization**](deviceAuthorization.md)

### Authorization

[basic](../README.md#basic)

### HTTP request headers

- **Content-Type**: application/x-www-form-urlencoded
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## oauth2_token_exchange

> models::OAuth2TokenExchange oauth2_token_exchange(grant_type, dpo_p, assertion, audience, client_assertion, client_assertion_type, client_id, client_secret, code, code_verifier, device_code, password, redirect_uri, refresh_token, resource, scope, username)
The OAuth 2.0 Token Endpoint

Use an OAuth 2.0 and OpenID Connect library for your programming language instead of the Ory SDK to call this endpoint. You can find libraries at https://oauth.net/code/. The SDK includes this endpoint only for technical reasons.  The endpoint returns these errors:  `error` | Status | Cause | --- | --- | --- | `invalid_request` | 400 | A parameter is missing, invalid, or repeated, or `grant_type` is unknown. | `invalid_client` | 401 | Client authentication failed: the client is unknown, sent wrong credentials, or used an authentication method it is not registered for. | `invalid_grant` | 400 | The authorization code, refresh token, device code, or assertion is invalid, expired, revoked, already used, or was issued to another client, or `redirect_uri` does not match the authorization request. | `unauthorized_client` | 400 | The client is not registered for the grant type. | `invalid_scope` | 400 | The client is not allowed to request a scope in `scope`. | `invalid_target` | 400 | The client is not allowed to request a `resource`. | `authorization_pending` | 400 | The end-user has not finished the device authorization yet. Poll again after the polling interval. | `access_denied` | 403 | The end-user denied the device authorization, or the token webhook denied the request. | `scope_not_granted` | 403 | The `refresh_token` grant needs an authorization that includes the `offline_access` or `offline` scope. | `expired_token` | 400 | The device code expired. Start a new device authorization. | `server_error` | 500 | Ory could not handle the request. |

### Example

```rust
use ory_client::apis::configuration::Configuration;
use ory_client::apis::o_auth2_api;

#[tokio::main]
async fn main() {
    let mut configuration = Configuration::new();
    configuration.bearer_access_token = Some("ory_pat_...".to_owned());
    let grant_type = "grant_type_example"; // String | The grant type: `authorization_code`, `refresh_token`, `client_credentials`, `urn:ietf:params:oauth:grant-type:jwt-bearer`, `urn:ietf:params:oauth:grant-type:device_code`, or `password` where the resource owner password credentials grant is available. The client must be allowed to use the grant type.
    let dpo_p = None; // String | A DPoP proof JWT (RFC 9449) that binds the issued tokens to the client's key. When DPoP is enabled and the proof is valid, the response's `token_type` is `DPoP`. (optional)
    let assertion = None; // String | A JWT that a trusted issuer signed (RFC 7523). Required for the `urn:ietf:params:oauth:grant-type:jwt-bearer` grant. (optional)
    let audience = None; // String | The audiences the client requests for the access token, space-delimited or as a repeated parameter, for the `client_credentials`, `urn:ietf:params:oauth:grant-type:jwt-bearer` and `password` grants. Each audience must match an entry in the client's `audience` list. A URL also matches an entry with the same scheme and host whose path is a prefix of its path. Tokens from the `password` grant get all of the client's audiences unless `resource` is set. (optional)
    let client_assertion = None; // String | A JWT signed with the client's private key, for clients that authenticate with `private_key_jwt` (RFC 7523). Its `iss` and `sub` claims are the client ID, its `jti` claim is a unique value that can be used only once, and its `exp` claim is in the future. Its `aud` claim is the issuer URL as the only value. If strict client assertion validation is turned off, `aud` can also contain the token endpoint URL. (optional)
    let client_assertion_type = None; // String | The type of `client_assertion`, for clients that authenticate with `private_key_jwt`. (optional)
    let client_id = None; // String | The ID of the OAuth 2.0 client. Required for public clients (`token_endpoint_auth_method` is `none`) and for clients that authenticate with `client_secret_post`. Clients that use `client_secret_basic` send it in the `Authorization` header instead. (optional)
    let client_secret = None; // String | The client secret, for clients that authenticate with `client_secret_post`. (optional)
    let code = None; // String | The authorization code from the authorization response. Required for the `authorization_code` grant. (optional)
    let code_verifier = None; // String | The PKCE code verifier (RFC 7636): the secret from which the client derived the `code_challenge` of the authorization request. Required for the `authorization_code` grant when the authorization request contained a code challenge. (optional)
    let device_code = None; // String | The device code from the device authorization response. Required for the `urn:ietf:params:oauth:grant-type:device_code` grant. (optional)
    let password = None; // String | The resource owner's password. Required for the `password` grant. (optional)
    let redirect_uri = None; // String | The redirect URI of the authorization request. Required for the `authorization_code` grant when the authorization request contained it, and must then be identical. (optional)
    let refresh_token = None; // String | The refresh token. Required for the `refresh_token` grant. (optional)
    let resource = None; // Vec<String> | A repeated RFC 8707 resource indicator. When resource indicators are enabled, each value must be an absolute URI without a fragment. The access token audience is narrowed to the exact authorized resource values. Invalid or unauthorized values return invalid_target. (optional)
    let scope = None; // String | The space-delimited scopes the client requests, for the `client_credentials`, `urn:ietf:params:oauth:grant-type:jwt-bearer` and `password` grants. The other grants use the scopes that were granted before. With `client_credentials` and no `scope`, the client gets no scopes unless the server is configured to grant all allowed scopes by default. (optional)
    let username = None; // String | The resource owner's username. Required for the `password` grant. (optional)
    match o_auth2_api::oauth2_token_exchange(&configuration, grant_type, dpo_p, assertion, audience, client_assertion, client_assertion_type, client_id, client_secret, code, code_verifier, device_code, password, redirect_uri, refresh_token, resource, scope, username).await {
        Ok(response) => println!("OAuth2Api::oauth2_token_exchange: {:?}", response),
        Err(error) => eprintln!("Error calling OAuth2Api::oauth2_token_exchange: {:?}", error),
    }
}
```

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**grant_type** | **String** | The grant type: `authorization_code`, `refresh_token`, `client_credentials`, `urn:ietf:params:oauth:grant-type:jwt-bearer`, `urn:ietf:params:oauth:grant-type:device_code`, or `password` where the resource owner password credentials grant is available. The client must be allowed to use the grant type. | [required] |
**dpo_p** | Option<**String**> | A DPoP proof JWT (RFC 9449) that binds the issued tokens to the client's key. When DPoP is enabled and the proof is valid, the response's `token_type` is `DPoP`. |  |
**assertion** | Option<**String**> | A JWT that a trusted issuer signed (RFC 7523). Required for the `urn:ietf:params:oauth:grant-type:jwt-bearer` grant. |  |
**audience** | Option<**String**> | The audiences the client requests for the access token, space-delimited or as a repeated parameter, for the `client_credentials`, `urn:ietf:params:oauth:grant-type:jwt-bearer` and `password` grants. Each audience must match an entry in the client's `audience` list. A URL also matches an entry with the same scheme and host whose path is a prefix of its path. Tokens from the `password` grant get all of the client's audiences unless `resource` is set. |  |
**client_assertion** | Option<**String**> | A JWT signed with the client's private key, for clients that authenticate with `private_key_jwt` (RFC 7523). Its `iss` and `sub` claims are the client ID, its `jti` claim is a unique value that can be used only once, and its `exp` claim is in the future. Its `aud` claim is the issuer URL as the only value. If strict client assertion validation is turned off, `aud` can also contain the token endpoint URL. |  |
**client_assertion_type** | Option<**String**> | The type of `client_assertion`, for clients that authenticate with `private_key_jwt`. |  |
**client_id** | Option<**String**> | The ID of the OAuth 2.0 client. Required for public clients (`token_endpoint_auth_method` is `none`) and for clients that authenticate with `client_secret_post`. Clients that use `client_secret_basic` send it in the `Authorization` header instead. |  |
**client_secret** | Option<**String**> | The client secret, for clients that authenticate with `client_secret_post`. |  |
**code** | Option<**String**> | The authorization code from the authorization response. Required for the `authorization_code` grant. |  |
**code_verifier** | Option<**String**> | The PKCE code verifier (RFC 7636): the secret from which the client derived the `code_challenge` of the authorization request. Required for the `authorization_code` grant when the authorization request contained a code challenge. |  |
**device_code** | Option<**String**> | The device code from the device authorization response. Required for the `urn:ietf:params:oauth:grant-type:device_code` grant. |  |
**password** | Option<**String**> | The resource owner's password. Required for the `password` grant. |  |
**redirect_uri** | Option<**String**> | The redirect URI of the authorization request. Required for the `authorization_code` grant when the authorization request contained it, and must then be identical. |  |
**refresh_token** | Option<**String**> | The refresh token. Required for the `refresh_token` grant. |  |
**resource** | Option<[**Vec<String>**](String.md)> | A repeated RFC 8707 resource indicator. When resource indicators are enabled, each value must be an absolute URI without a fragment. The access token audience is narrowed to the exact authorized resource values. Invalid or unauthorized values return invalid_target. |  |
**scope** | Option<**String**> | The space-delimited scopes the client requests, for the `client_credentials`, `urn:ietf:params:oauth:grant-type:jwt-bearer` and `password` grants. The other grants use the scopes that were granted before. With `client_credentials` and no `scope`, the client gets no scopes unless the server is configured to grant all allowed scopes by default. |  |
**username** | Option<**String**> | The resource owner's username. Required for the `password` grant. |  |

### Return type

[**models::OAuth2TokenExchange**](oAuth2TokenExchange.md)

### Authorization

[basic](../README.md#basic)

### HTTP request headers

- **Content-Type**: application/x-www-form-urlencoded
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## patch_o_auth2_client

> models::OAuth2Client patch_o_auth2_client(id, json_patch, client_id)
Patch OAuth 2.0 Client

Patch an existing OAuth 2.0 Client using JSON Patch. Ory supports the operations `add`, `remove`, and `replace`; other operations fail with `400`. If you update `client_secret`, the secret will be updated and returned via the API. This is the only time you will be able to retrieve the client secret. Passing a new `client_secret` will clear all rotated secrets.  To perform a seamless client secret rotation, use the `rotateOAuth2ClientSecret` endpoint instead.  Updating a client with this endpoint invalidates its registration access token for OpenID Connect Dynamic Client Registration.

### Example

```rust
use ory_client::apis::configuration::Configuration;
use ory_client::apis::o_auth2_api;

#[tokio::main]
async fn main() {
    let mut configuration = Configuration::new();
    configuration.bearer_access_token = Some("ory_pat_...".to_owned());
    let id = "f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c"; // String | The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to `-` and send the ID in the `client_id` query parameter.
    let json_patch = Default::default(); // Vec<models::JsonPatch> | OAuth 2.0 Client JSON Patch Body
    let client_id = None; // String | The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the `id` path parameter to `-` and send the client ID in this parameter. If you set `id` to another value, both must name the same client, or the request fails with `400`. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: `client_id=https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json` (optional)
    match o_auth2_api::patch_o_auth2_client(&configuration, id, json_patch, client_id).await {
        Ok(response) => println!("OAuth2Api::patch_o_auth2_client: {:?}", response),
        Err(error) => eprintln!("Error calling OAuth2Api::patch_o_auth2_client: {:?}", error),
    }
}
```

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to `-` and send the ID in the `client_id` query parameter. | [required] |
**json_patch** | [**Vec<models::JsonPatch>**](jsonPatch.md) | OAuth 2.0 Client JSON Patch Body | [required] |
**client_id** | Option<**String**> | The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the `id` path parameter to `-` and send the client ID in this parameter. If you set `id` to another value, both must name the same client, or the request fails with `400`. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: `client_id=https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json` |  |

### Return type

[**models::OAuth2Client**](oAuth2Client.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## perform_o_auth2_device_verification_flow

> perform_o_auth2_device_verification_flow(user_code, client_id, device_verifier, login_verifier, consent_verifier)
OAuth 2.0 Device Verification Endpoint

This is the device user verification endpoint. The user is redirected here when trying to log in using the device flow.  Without verifiers, the endpoint redirects to the device verification UI with a `device_challenge`. After each step of the flow (user code, login, consent), the UI's accept call returns a URL back to this endpoint with the matching verifier, until the device code is authorized. When the flow completes, the endpoint redirects to the device success page. Errors redirect the end-user to the error UI with `error` and `error_description` query parameters. The end-user's browser opens this endpoint, so don't call it through the Ory SDK.

### Example

```rust
use ory_client::apis::configuration::Configuration;
use ory_client::apis::o_auth2_api;

#[tokio::main]
async fn main() {
    let mut configuration = Configuration::new();
    let user_code = None; // String | The user code that the device shows. The device verification UI receives it with the device challenge and can prefill its form with it. (optional)
    let client_id = None; // String | The ID of the OAuth 2.0 client. Ory adds it to the URL together with the verifiers. (optional)
    let device_verifier = None; // String | The device verifier. Ory adds it to the URL when the device verification UI accepts the user code. Do not set it yourself. (optional)
    let login_verifier = None; // String | The login verifier. Ory adds it to the URL when the login UI accepts the login request. Do not set it yourself. (optional)
    let consent_verifier = None; // String | The consent verifier. Ory adds it to the URL when the consent UI accepts the consent request. Do not set it yourself. (optional)
    match o_auth2_api::perform_o_auth2_device_verification_flow(&configuration, user_code, client_id, device_verifier, login_verifier, consent_verifier).await {
        Ok(_) => println!("OAuth2Api::perform_o_auth2_device_verification_flow"),
        Err(error) => eprintln!("Error calling OAuth2Api::perform_o_auth2_device_verification_flow: {:?}", error),
    }
}
```

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**user_code** | Option<**String**> | The user code that the device shows. The device verification UI receives it with the device challenge and can prefill its form with it. |  |
**client_id** | Option<**String**> | The ID of the OAuth 2.0 client. Ory adds it to the URL together with the verifiers. |  |
**device_verifier** | Option<**String**> | The device verifier. Ory adds it to the URL when the device verification UI accepts the user code. Do not set it yourself. |  |
**login_verifier** | Option<**String**> | The login verifier. Ory adds it to the URL when the login UI accepts the login request. Do not set it yourself. |  |
**consent_verifier** | Option<**String**> | The consent verifier. Ory adds it to the URL when the consent UI accepts the consent request. Do not set it yourself. |  |

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## reject_o_auth2_consent_request

> models::OAuth2RedirectTo reject_o_auth2_consent_request(consent_challenge, reject_o_auth2_request)
Reject OAuth 2.0 Consent Request

After the end-user logged in, Ory redirects the browser to your consent UI with a `consent_challenge` query parameter. The consent UI uses the challenge to fetch the consent request, asks the end-user whether the OAuth 2.0 client that started the flow may access resources on their behalf, and then accepts or rejects the request.  A consent challenge is valid until `ttl.login_consent_request` (30 minutes by default) after the authorization request started. An expired challenge returns `401` with the error `request_unauthorized`, and an unknown challenge returns `404`.  This endpoint tells Ory that the end-user did not authorize the OAuth 2.0 client, with the reason in the request body. Send at least an empty JSON object. The response contains the URL to redirect the browser to; Ory then returns the error to the OAuth 2.0 client.  In Ory Network, the Ory Account Experience is the default consent UI.

### Example

```rust
use ory_client::apis::configuration::Configuration;
use ory_client::apis::o_auth2_api;

#[tokio::main]
async fn main() {
    let mut configuration = Configuration::new();
    configuration.bearer_access_token = Some("ory_pat_...".to_owned());
    let consent_challenge = "Yiou_TZPgW3E8p3aL7zNJWM3AOCGkqL5IOETK9cUYuLArlTFuXnrjCeud7Zo38p-"; // String | OAuth 2.0 Consent Request Challenge
    let reject_o_auth2_request = Some(Default::default()); // RejectOAuth2Request (optional)
    match o_auth2_api::reject_o_auth2_consent_request(&configuration, consent_challenge, reject_o_auth2_request).await {
        Ok(response) => println!("OAuth2Api::reject_o_auth2_consent_request: {:?}", response),
        Err(error) => eprintln!("Error calling OAuth2Api::reject_o_auth2_consent_request: {:?}", error),
    }
}
```

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**consent_challenge** | **String** | OAuth 2.0 Consent Request Challenge | [required] |
**reject_o_auth2_request** | Option<[**RejectOAuth2Request**](RejectOAuth2Request.md)> |  |  |

### Return type

[**models::OAuth2RedirectTo**](oAuth2RedirectTo.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## reject_o_auth2_login_request

> models::OAuth2RedirectTo reject_o_auth2_login_request(login_challenge, reject_o_auth2_request)
Reject OAuth 2.0 Login Request

When an authorization code, hybrid, implicit, or device flow starts, Ory redirects the end-user's browser to your login UI with a `login_challenge` query parameter. The login UI uses the challenge to fetch the login request, authenticates the end-user, and then accepts or rejects the request.  A login challenge is valid until `ttl.login_consent_request` (30 minutes by default) after the authorization request started. An expired challenge returns `401` with the error `request_unauthorized`, and an unknown challenge returns `404`.  This endpoint tells Ory that the end-user did not authenticate, with the reason in the request body. Send at least an empty JSON object. The response contains the URL to redirect the browser to; Ory then returns the error to the OAuth 2.0 client.

### Example

```rust
use ory_client::apis::configuration::Configuration;
use ory_client::apis::o_auth2_api;

#[tokio::main]
async fn main() {
    let mut configuration = Configuration::new();
    configuration.bearer_access_token = Some("ory_pat_...".to_owned());
    let login_challenge = "GvF-I-LLmN7vHXkbvI29eI4gPsLSA2YC8ODmBOTJ9Wmqdw2moMTC_1DCPZWvdAl0"; // String | OAuth 2.0 Login Request Challenge
    let reject_o_auth2_request = Some(Default::default()); // RejectOAuth2Request (optional)
    match o_auth2_api::reject_o_auth2_login_request(&configuration, login_challenge, reject_o_auth2_request).await {
        Ok(response) => println!("OAuth2Api::reject_o_auth2_login_request: {:?}", response),
        Err(error) => eprintln!("Error calling OAuth2Api::reject_o_auth2_login_request: {:?}", error),
    }
}
```

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**login_challenge** | **String** | OAuth 2.0 Login Request Challenge | [required] |
**reject_o_auth2_request** | Option<[**RejectOAuth2Request**](RejectOAuth2Request.md)> |  |  |

### Return type

[**models::OAuth2RedirectTo**](oAuth2RedirectTo.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## reject_o_auth2_logout_request

> reject_o_auth2_logout_request(logout_challenge)
Reject OAuth 2.0 Session Logout Request

Tells Ory that the end-user did not confirm the logout. Ory doesn't change any session. No request body is required, and the response is empty: your logout UI decides where to send the end-user next.

### Example

```rust
use ory_client::apis::configuration::Configuration;
use ory_client::apis::o_auth2_api;

#[tokio::main]
async fn main() {
    let mut configuration = Configuration::new();
    configuration.bearer_access_token = Some("ory_pat_...".to_owned());
    let logout_challenge = "KHlGmYy1En25m1UTuYwwdtIRFq8gHXcdxGDDH79POY220qMiZekUi_IvwVzl8pzK"; // String | OAuth 2.0 Logout Request Challenge
    match o_auth2_api::reject_o_auth2_logout_request(&configuration, logout_challenge).await {
        Ok(_) => println!("OAuth2Api::reject_o_auth2_logout_request"),
        Err(error) => eprintln!("Error calling OAuth2Api::reject_o_auth2_logout_request: {:?}", error),
    }
}
```

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**logout_challenge** | **String** | OAuth 2.0 Logout Request Challenge | [required] |

### Return type

 (empty response body)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## revoke_o_auth2_consent_sessions

> revoke_o_auth2_consent_sessions(subject, client, consent_request_id, all)
Revoke OAuth 2.0 Consent Sessions of a Subject

This endpoint revokes consent sessions and everything issued under them: access tokens, refresh tokens, unused authorization codes, and pending device codes. The end-user must grant consent again on the next authorization request. Login sessions stay valid, and no logout notifications are sent.  Send one of these combinations of query parameters:  - `consent_request_id`, without `subject` and `client`, to revoke one consent session. - `subject` and `client` to revoke the consent sessions of a subject with one OAuth 2.0 Client. - `subject` and `all=true` to revoke all consent sessions of a subject.  Other combinations return `400`. The endpoint returns `204` even if nothing matched. When you revoke by `subject`, Ory also revokes tokens from grants that don't use consent: with `client`, the subject's tokens for that client, and with `all=true`, all of the subject's tokens.

### Example

```rust
use ory_client::apis::configuration::Configuration;
use ory_client::apis::o_auth2_api;

#[tokio::main]
async fn main() {
    let mut configuration = Configuration::new();
    configuration.bearer_access_token = Some("ory_pat_...".to_owned());
    let subject = None; // String | The subject whose consent sessions should be deleted. (optional)
    let client = None; // String | If set, deletes only those consent sessions that have been granted to the specified OAuth 2.0 Client ID. (optional)
    let consent_request_id = None; // String | If set, revoke all token chains derived from this particular consent request ID. (optional)
    let all = None; // bool | If set to `true` deletes all consent sessions by the Subject that have been granted. (optional)
    match o_auth2_api::revoke_o_auth2_consent_sessions(&configuration, subject, client, consent_request_id, all).await {
        Ok(_) => println!("OAuth2Api::revoke_o_auth2_consent_sessions"),
        Err(error) => eprintln!("Error calling OAuth2Api::revoke_o_auth2_consent_sessions: {:?}", error),
    }
}
```

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**subject** | Option<**String**> | The subject whose consent sessions should be deleted. |  |
**client** | Option<**String**> | If set, deletes only those consent sessions that have been granted to the specified OAuth 2.0 Client ID. |  |
**consent_request_id** | Option<**String**> | If set, revoke all token chains derived from this particular consent request ID. |  |
**all** | Option<**bool**> | If set to `true` deletes all consent sessions by the Subject that have been granted. |  |

### Return type

 (empty response body)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## revoke_o_auth2_login_sessions

> revoke_o_auth2_login_sessions(subject, sid)
Revoke OAuth 2.0 Login Sessions by Subject or Session ID

This endpoint revokes login sessions, so the end-user must log in again on the next authorization request. It does not revoke any tokens.  Send `subject` to revoke all login sessions of that subject. No OpenID Connect front-channel or back-channel logout is performed in this case.  Alternatively, send `sid` to revoke one login session. If the session is remembered and not expired, Ory deletes it, sends OpenID Connect back-channel logout requests to the clients that took part in the session and have a `backchannel_logout_uri`, and ends the identity provider session that was set as `identity_provider_session_id` when the login request was accepted. Otherwise, the call does nothing. If you send both parameters, Ory uses `sid`.

### Example

```rust
use ory_client::apis::configuration::Configuration;
use ory_client::apis::o_auth2_api;

#[tokio::main]
async fn main() {
    let mut configuration = Configuration::new();
    configuration.bearer_access_token = Some("ory_pat_...".to_owned());
    let subject = None; // String | The subject to revoke authentication sessions for. (optional)
    let sid = None; // String | The login session to revoke. (optional)
    match o_auth2_api::revoke_o_auth2_login_sessions(&configuration, subject, sid).await {
        Ok(_) => println!("OAuth2Api::revoke_o_auth2_login_sessions"),
        Err(error) => eprintln!("Error calling OAuth2Api::revoke_o_auth2_login_sessions: {:?}", error),
    }
}
```

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**subject** | Option<**String**> | The subject to revoke authentication sessions for. |  |
**sid** | Option<**String**> | The login session to revoke. |  |

### Return type

 (empty response body)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## revoke_o_auth2_token

> revoke_o_auth2_token(token, client_assertion, client_assertion_type, client_id, client_secret, token_type_hint)
Revoke OAuth 2.0 Access or Refresh Token

Revokes an access or refresh token. Revoking either token also revokes all other access and refresh tokens issued for the same authorization, including tokens issued by refreshing it. Only the client that the token was issued to can revoke it. The endpoint returns status 200 if the token is unknown, already revoked, or was issued to another client, as RFC 7009 requires. A JWT access token remains valid for resource servers that verify it without introspection until it expires.  If the endpoint returns status 503, the token may still be active. Retry the request later.  Use an OAuth 2.0 library for your programming language instead of the Ory SDK to call this endpoint. You can find libraries at https://oauth.net/code/.

### Example

```rust
use ory_client::apis::configuration::Configuration;
use ory_client::apis::o_auth2_api;

#[tokio::main]
async fn main() {
    let mut configuration = Configuration::new();
    configuration.bearer_access_token = Some("ory_pat_...".to_owned());
    let token = "token_example"; // String | The access or refresh token to revoke.
    let client_assertion = None; // String | A JWT signed with the client's private key, for clients that authenticate with `private_key_jwt` (RFC 7523). Its `iss` and `sub` claims are the client ID, its `jti` claim is a unique value that can be used only once, and its `exp` claim is in the future. Its `aud` claim is the issuer URL as the only value. If strict client assertion validation is turned off, `aud` can also contain the token endpoint URL. (optional)
    let client_assertion_type = None; // String | The type of `client_assertion`, for clients that authenticate with `private_key_jwt`. (optional)
    let client_id = None; // String | The ID of the OAuth 2.0 client. Required for public clients (`token_endpoint_auth_method` is `none`) and for clients that authenticate with `client_secret_post`. Clients that use `client_secret_basic` send it in the `Authorization` header instead. (optional)
    let client_secret = None; // String | The client secret, for clients that authenticate with `client_secret_post`. (optional)
    let token_type_hint = None; // String | The type of the token, `access_token` or `refresh_token`. The server uses it to look up the token faster and still revokes a token of the other type. (optional)
    match o_auth2_api::revoke_o_auth2_token(&configuration, token, client_assertion, client_assertion_type, client_id, client_secret, token_type_hint).await {
        Ok(_) => println!("OAuth2Api::revoke_o_auth2_token"),
        Err(error) => eprintln!("Error calling OAuth2Api::revoke_o_auth2_token: {:?}", error),
    }
}
```

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**token** | **String** | The access or refresh token to revoke. | [required] |
**client_assertion** | Option<**String**> | A JWT signed with the client's private key, for clients that authenticate with `private_key_jwt` (RFC 7523). Its `iss` and `sub` claims are the client ID, its `jti` claim is a unique value that can be used only once, and its `exp` claim is in the future. Its `aud` claim is the issuer URL as the only value. If strict client assertion validation is turned off, `aud` can also contain the token endpoint URL. |  |
**client_assertion_type** | Option<**String**> | The type of `client_assertion`, for clients that authenticate with `private_key_jwt`. |  |
**client_id** | Option<**String**> | The ID of the OAuth 2.0 client. Required for public clients (`token_endpoint_auth_method` is `none`) and for clients that authenticate with `client_secret_post`. Clients that use `client_secret_basic` send it in the `Authorization` header instead. |  |
**client_secret** | Option<**String**> | The client secret, for clients that authenticate with `client_secret_post`. |  |
**token_type_hint** | Option<**String**> | The type of the token, `access_token` or `refresh_token`. The server uses it to look up the token faster and still revokes a token of the other type. |  |

### Return type

 (empty response body)

### Authorization

[basic](../README.md#basic)

### HTTP request headers

- **Content-Type**: application/x-www-form-urlencoded
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## rotate_o_auth2_client_secret

> models::OAuth2Client rotate_o_auth2_client_secret(id, client_id, rotate_o_auth2_client_secret_body)
Rotate OAuth 2.0 Client Secret

Rotates an OAuth 2.0 client's secrets. The old secret will remain valid for authentication, allowing for zero-downtime secret rotations. A new secret will be generated and returned in the response.  Up to five rotated secrets are retained. Use the `deleteRotatedOAuth2ClientSecrets` endpoint to remove old rotated secrets when they are no longer needed.  Supply `client_secret` in the request body to rotate to a specific value instead of a generated one. The request body is optional.  Only clients that use the `client_secret_basic` or `client_secret_post` authentication method can rotate their secret; for other clients, the request fails with `400`.

### Example

```rust
use ory_client::apis::configuration::Configuration;
use ory_client::apis::o_auth2_api;

#[tokio::main]
async fn main() {
    let mut configuration = Configuration::new();
    configuration.bearer_access_token = Some("ory_pat_...".to_owned());
    let id = "f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c"; // String | The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to `-` and send the ID in the `client_id` query parameter.
    let client_id = None; // String | The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the `id` path parameter to `-` and send the client ID in this parameter. If you set `id` to another value, both must name the same client, or the request fails with `400`. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: `client_id=https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json` (optional)
    let rotate_o_auth2_client_secret_body = Some(Default::default()); // RotateOAuth2ClientSecretBody (optional)
    match o_auth2_api::rotate_o_auth2_client_secret(&configuration, id, client_id, rotate_o_auth2_client_secret_body).await {
        Ok(response) => println!("OAuth2Api::rotate_o_auth2_client_secret: {:?}", response),
        Err(error) => eprintln!("Error calling OAuth2Api::rotate_o_auth2_client_secret: {:?}", error),
    }
}
```

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to `-` and send the ID in the `client_id` query parameter. | [required] |
**client_id** | Option<**String**> | The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the `id` path parameter to `-` and send the client ID in this parameter. If you set `id` to another value, both must name the same client, or the request fails with `400`. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: `client_id=https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json` |  |
**rotate_o_auth2_client_secret_body** | Option<[**RotateOAuth2ClientSecretBody**](RotateOAuth2ClientSecretBody.md)> |  |  |

### Return type

[**models::OAuth2Client**](oAuth2Client.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## set_o_auth2_client

> models::OAuth2Client set_o_auth2_client(id, o_auth2_client, client_id)
Set OAuth 2.0 Client

Replaces an existing OAuth 2.0 Client with the payload you send. If you pass `client_secret` the secret is used, otherwise the existing secret is used. Rotated secrets will be cleared if you pass a new `client_secret`.  If set, the secret is echoed in the response. It is not possible to retrieve it later on.  To perform a seamless client secret rotation, use the `rotateOAuth2ClientSecret` endpoint instead.  Updating a client with this endpoint invalidates its registration access token for OpenID Connect Dynamic Client Registration.

### Example

```rust
use ory_client::apis::configuration::Configuration;
use ory_client::apis::o_auth2_api;

#[tokio::main]
async fn main() {
    let mut configuration = Configuration::new();
    configuration.bearer_access_token = Some("ory_pat_...".to_owned());
    let id = "f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c"; // String | The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to `-` and send the ID in the `client_id` query parameter.
    let o_auth2_client = Default::default(); // OAuth2Client | OAuth 2.0 Client Request Body
    let client_id = None; // String | The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the `id` path parameter to `-` and send the client ID in this parameter. If you set `id` to another value, both must name the same client, or the request fails with `400`. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: `client_id=https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json` (optional)
    match o_auth2_api::set_o_auth2_client(&configuration, id, o_auth2_client, client_id).await {
        Ok(response) => println!("OAuth2Api::set_o_auth2_client: {:?}", response),
        Err(error) => eprintln!("Error calling OAuth2Api::set_o_auth2_client: {:?}", error),
    }
}
```

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to `-` and send the ID in the `client_id` query parameter. | [required] |
**o_auth2_client** | [**OAuth2Client**](OAuth2Client.md) | OAuth 2.0 Client Request Body | [required] |
**client_id** | Option<**String**> | The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the `id` path parameter to `-` and send the client ID in this parameter. If you set `id` to another value, both must name the same client, or the request fails with `400`. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: `client_id=https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json` |  |

### Return type

[**models::OAuth2Client**](oAuth2Client.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## set_o_auth2_client_lifespans

> models::OAuth2Client set_o_auth2_client_lifespans(id, client_id, o_auth2_client_token_lifespans)
Set OAuth 2.0 Client Token Lifespans

Replaces the token lifespans of an OAuth 2.0 client. Lifespans you omit or set to `null` use the server-wide lifespan. Other client fields don't change. Send at least an empty JSON object.

### Example

```rust
use ory_client::apis::configuration::Configuration;
use ory_client::apis::o_auth2_api;

#[tokio::main]
async fn main() {
    let mut configuration = Configuration::new();
    configuration.bearer_access_token = Some("ory_pat_...".to_owned());
    let id = "f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c"; // String | The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to `-` and send the ID in the `client_id` query parameter.
    let client_id = None; // String | The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the `id` path parameter to `-` and send the client ID in this parameter. If you set `id` to another value, both must name the same client, or the request fails with `400`. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: `client_id=https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json` (optional)
    let o_auth2_client_token_lifespans = Some(Default::default()); // OAuth2ClientTokenLifespans (optional)
    match o_auth2_api::set_o_auth2_client_lifespans(&configuration, id, client_id, o_auth2_client_token_lifespans).await {
        Ok(response) => println!("OAuth2Api::set_o_auth2_client_lifespans: {:?}", response),
        Err(error) => eprintln!("Error calling OAuth2Api::set_o_auth2_client_lifespans: {:?}", error),
    }
}
```

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to `-` and send the ID in the `client_id` query parameter. | [required] |
**client_id** | Option<**String**> | The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the `id` path parameter to `-` and send the client ID in this parameter. If you set `id` to another value, both must name the same client, or the request fails with `400`. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: `client_id=https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json` |  |
**o_auth2_client_token_lifespans** | Option<[**OAuth2ClientTokenLifespans**](OAuth2ClientTokenLifespans.md)> |  |  |

### Return type

[**models::OAuth2Client**](oAuth2Client.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## trust_o_auth2_jwt_grant_issuer

> models::TrustedOAuth2JwtGrantIssuer trust_o_auth2_jwt_grant_issuer(trust_o_auth2_jwt_grant_issuer)
Trust OAuth2 JWT Bearer Grant Type Issuer

Use this endpoint to trust a JWT issuer for the JSON Web Token (JWT) Profile for OAuth 2.0 Authorization Grants ([RFC 7523](https://datatracker.ietf.org/doc/html/rfc7523)). A client can then exchange a JWT assertion that this issuer signed for an access token, using the grant type `urn:ietf:params:oauth:grant-type:jwt-bearer`.  Set either `subject` or `allow_any_subject`, but not both. The public key in `jwk` must have a `kid`. Ory stores it in the JSON Web Key Set named after `issuer`. A trust relationship for the same `issuer`, `subject`, and key ID can exist only once; a second one fails with `409`.

### Example

```rust
use ory_client::apis::configuration::Configuration;
use ory_client::apis::o_auth2_api;

#[tokio::main]
async fn main() {
    let mut configuration = Configuration::new();
    configuration.bearer_access_token = Some("ory_pat_...".to_owned());
    let trust_o_auth2_jwt_grant_issuer = Some(Default::default()); // TrustOAuth2JwtGrantIssuer (optional)
    match o_auth2_api::trust_o_auth2_jwt_grant_issuer(&configuration, trust_o_auth2_jwt_grant_issuer).await {
        Ok(response) => println!("OAuth2Api::trust_o_auth2_jwt_grant_issuer: {:?}", response),
        Err(error) => eprintln!("Error calling OAuth2Api::trust_o_auth2_jwt_grant_issuer: {:?}", error),
    }
}
```

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**trust_o_auth2_jwt_grant_issuer** | Option<[**TrustOAuth2JwtGrantIssuer**](TrustOAuth2JwtGrantIssuer.md)> |  |  |

### Return type

[**models::TrustedOAuth2JwtGrantIssuer**](trustedOAuth2JwtGrantIssuer.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

