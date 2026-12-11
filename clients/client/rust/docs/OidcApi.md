# \OidcApi

All URIs are relative to *https://playground.projects.oryapis.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_oidc_dynamic_client**](OidcApi.md#create_oidc_dynamic_client) | **POST** /oauth2/register | Register OAuth 2.0 Client using OpenID Connect Dynamic Client Registration
[**create_verifiable_credential**](OidcApi.md#create_verifiable_credential) | **POST** /credentials | Issues a Verifiable Credential
[**delete_oidc_dynamic_client**](OidcApi.md#delete_oidc_dynamic_client) | **DELETE** /oauth2/register/{id} | Delete OAuth 2.0 Client using OpenID Connect Dynamic Client Registration
[**discover_oidc_configuration**](OidcApi.md#discover_oidc_configuration) | **GET** /.well-known/openid-configuration | OpenID Connect Discovery
[**get_oidc_dynamic_client**](OidcApi.md#get_oidc_dynamic_client) | **GET** /oauth2/register/{id} | Get OAuth 2.0 Client using OpenID Connect Dynamic Client Registration
[**get_oidc_user_info**](OidcApi.md#get_oidc_user_info) | **GET** /userinfo | OpenID Connect Userinfo
[**revoke_oidc_session**](OidcApi.md#revoke_oidc_session) | **GET** /oauth2/sessions/logout | OpenID Connect Front- and Back-channel Enabled Logout
[**set_oidc_dynamic_client**](OidcApi.md#set_oidc_dynamic_client) | **PUT** /oauth2/register/{id} | Set OAuth 2.0 Client using OpenID Connect Dynamic Client Registration



## create_oidc_dynamic_client

> models::OAuth2Client create_oidc_dynamic_client(o_auth2_client)
Register OAuth 2.0 Client using OpenID Connect Dynamic Client Registration

This endpoint behaves like the administrative counterpart (`createOAuth2Client`) but is capable of facing the public internet directly and can be used in self-service. It implements OpenID Connect Dynamic Client Registration. It is disabled by default, and an administrator can enable it. While it is disabled, it returns `404`.  Ory always generates the `client_id` and ignores a value you send. You cannot set `client_secret`: a request that includes it fails with `400`. Ory generates a secret for every client and returns it in the response, except for public clients (`token_endpoint_auth_method` `none`). Write the secret down and keep it somewhere safe; you can't retrieve it later. Requests that set `metadata`, `access_token_strategy`, `skip_consent`, `skip_logout_consent`, or a token lifespan fail with `400`; set these with the admin API. If you omit `audience`, the client gets the audience configured in `oidc.dynamic_client_registration.default_audience`. Ory ignores client metadata it does not support.  The response contains the registration access token for managing the client with the other OpenID Connect Dynamic Client Registration endpoints.

### Example

```rust
use ory_client::apis::configuration::Configuration;
use ory_client::apis::oidc_api;

#[tokio::main]
async fn main() {
    let mut configuration = Configuration::new();
    let o_auth2_client = Default::default(); // OAuth2Client | Dynamic Client Registration Request Body
    match oidc_api::create_oidc_dynamic_client(&configuration, o_auth2_client).await {
        Ok(response) => println!("OidcApi::create_oidc_dynamic_client: {:?}", response),
        Err(error) => eprintln!("Error calling OidcApi::create_oidc_dynamic_client: {:?}", error),
    }
}
```

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**o_auth2_client** | [**OAuth2Client**](OAuth2Client.md) | Dynamic Client Registration Request Body | [required] |

### Return type

[**models::OAuth2Client**](oAuth2Client.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_verifiable_credential

> models::VerifiableCredentialResponse create_verifiable_credential(create_verifiable_credential_request_body)
Issues a Verifiable Credential

Issues a verifiable credential that attests that the end-user who authorized the access token controls a key pair (OpenID Connect UserInfo Verifiable Credentials, draft 00). The access token must have been granted the `openid` and `userinfo_credential_draft_00` scopes.  Send the request first without `proof`: the response has status 400, the error `missing_proof`, and a `c_nonce`. Then send it again with a `proof` JWT whose `nonce` claim is that value. The token endpoint also returns a nonce in `c_nonce_draft_00` when it grants these scopes for an authenticated end-user.  More information can be found at https://openid.net/specs/openid-connect-userinfo-vc-1_0.html.

### Example

```rust
use ory_client::apis::configuration::Configuration;
use ory_client::apis::oidc_api;

#[tokio::main]
async fn main() {
    let mut configuration = Configuration::new();
    configuration.bearer_access_token = Some("ory_pat_...".to_owned());
    let create_verifiable_credential_request_body = Some(Default::default()); // CreateVerifiableCredentialRequestBody (optional)
    match oidc_api::create_verifiable_credential(&configuration, create_verifiable_credential_request_body).await {
        Ok(response) => println!("OidcApi::create_verifiable_credential: {:?}", response),
        Err(error) => eprintln!("Error calling OidcApi::create_verifiable_credential: {:?}", error),
    }
}
```

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_verifiable_credential_request_body** | Option<[**CreateVerifiableCredentialRequestBody**](CreateVerifiableCredentialRequestBody.md)> |  |  |

### Return type

[**models::VerifiableCredentialResponse**](verifiableCredentialResponse.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_oidc_dynamic_client

> delete_oidc_dynamic_client(id)
Delete OAuth 2.0 Client using OpenID Connect Dynamic Client Registration

This endpoint behaves like the administrative counterpart (`deleteOAuth2Client`) but is capable of facing the public internet directly and can be used in self-service. It implements the OAuth 2.0 Dynamic Client Registration Management Protocol (RFC 7592). It is disabled by default, and an administrator can enable it.  Authenticate with the client's registration access token as a bearer token: `Authorization: Bearer <registration_access_token>`. The client ID and client secret are not accepted. A missing or wrong token, or an unknown client, returns `401`. If dynamic client registration is disabled, the endpoint returns `404`.

### Example

```rust
use ory_client::apis::configuration::Configuration;
use ory_client::apis::oidc_api;

#[tokio::main]
async fn main() {
    let mut configuration = Configuration::new();
    configuration.bearer_access_token = Some("ory_pat_...".to_owned());
    let id = "f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c"; // String | The ID of the OAuth 2.0 client.
    match oidc_api::delete_oidc_dynamic_client(&configuration, id).await {
        Ok(_) => println!("OidcApi::delete_oidc_dynamic_client"),
        Err(error) => eprintln!("Error calling OidcApi::delete_oidc_dynamic_client: {:?}", error),
    }
}
```

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | The ID of the OAuth 2.0 client. | [required] |

### Return type

 (empty response body)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## discover_oidc_configuration

> models::OidcConfiguration discover_oidc_configuration()
OpenID Connect Discovery

Returns the OpenID Connect discovery document. It contains the endpoint URLs, the supported grant types, and the supported signing algorithms that a client needs to interact with Ory Hydra. The same document is also served at `/.well-known/oauth-authorization-server` (RFC 8414). Use a certified OpenID Connect client library to consume it: https://openid.net/developers/certified/

### Example

```rust
use ory_client::apis::configuration::Configuration;
use ory_client::apis::oidc_api;

#[tokio::main]
async fn main() {
    let mut configuration = Configuration::new();
    match oidc_api::discover_oidc_configuration(&configuration).await {
        Ok(response) => println!("OidcApi::discover_oidc_configuration: {:?}", response),
        Err(error) => eprintln!("Error calling OidcApi::discover_oidc_configuration: {:?}", error),
    }
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::OidcConfiguration**](oidcConfiguration.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_oidc_dynamic_client

> models::OAuth2Client get_oidc_dynamic_client(id)
Get OAuth 2.0 Client using OpenID Connect Dynamic Client Registration

This endpoint behaves like the administrative counterpart (`getOAuth2Client`) but is capable of facing the public internet directly and can be used in self-service. It implements the OAuth 2.0 Dynamic Client Registration Management Protocol (RFC 7592). It is disabled by default, and an administrator can enable it. The response does not include the client secret or `metadata`.  Authenticate with the client's registration access token as a bearer token: `Authorization: Bearer <registration_access_token>`. The client ID and client secret are not accepted. A missing or wrong token, or an unknown client, returns `401`. If dynamic client registration is disabled, the endpoint returns `404`.

### Example

```rust
use ory_client::apis::configuration::Configuration;
use ory_client::apis::oidc_api;

#[tokio::main]
async fn main() {
    let mut configuration = Configuration::new();
    configuration.bearer_access_token = Some("ory_pat_...".to_owned());
    let id = "f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c"; // String | The ID of the OAuth 2.0 client.
    match oidc_api::get_oidc_dynamic_client(&configuration, id).await {
        Ok(response) => println!("OidcApi::get_oidc_dynamic_client: {:?}", response),
        Err(error) => eprintln!("Error calling OidcApi::get_oidc_dynamic_client: {:?}", error),
    }
}
```

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | The ID of the OAuth 2.0 client. | [required] |

### Return type

[**models::OAuth2Client**](oAuth2Client.md)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_oidc_user_info

> models::OidcUserInfo get_oidc_user_info(dpo_p)
OpenID Connect Userinfo

This endpoint returns the payload of the ID Token, including `session.id_token` values, of the provided OAuth 2.0 Access Token's consent request.  If the OAuth 2.0 client's `userinfo_signed_response_alg` is `RS256`, the response is a JWT with the content type `application/jwt` instead of a JSON object, signed with the key that signs ID tokens. The endpoint also accepts POST requests, and the access token in the `access_token` parameter.  In the case of authentication error, a WWW-Authenticate header might be set in the response with more information about the error. See [the spec](https://datatracker.ietf.org/doc/html/rfc6750#section-3) for more details about header format.  Use an OpenID Connect library for your programming language instead of the Ory SDK to call this endpoint. You can find libraries at https://oauth.net/code/.

### Example

```rust
use ory_client::apis::configuration::Configuration;
use ory_client::apis::oidc_api;

#[tokio::main]
async fn main() {
    let mut configuration = Configuration::new();
    configuration.bearer_access_token = Some("ory_pat_...".to_owned());
    let dpo_p = None; // String | A DPoP proof JWT (RFC 9449). Required when the access token is bound to a DPoP key, which the client then sends with the `DPoP` authorization scheme instead of `Bearer`. The proof's `htm` and `htu` claims are the request's method and URL, and its `ath` claim is the hash of the access token. (optional)
    match oidc_api::get_oidc_user_info(&configuration, dpo_p).await {
        Ok(response) => println!("OidcApi::get_oidc_user_info: {:?}", response),
        Err(error) => eprintln!("Error calling OidcApi::get_oidc_user_info: {:?}", error),
    }
}
```

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**dpo_p** | Option<**String**> | A DPoP proof JWT (RFC 9449). Required when the access token is bound to a DPoP key, which the client then sends with the `DPoP` authorization scheme instead of `Bearer`. The proof's `htm` and `htu` claims are the request's method and URL, and its `ath` claim is the hash of the access token. |  |

### Return type

[**models::OidcUserInfo**](oidcUserInfo.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/jwt

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## revoke_oidc_session

> String revoke_oidc_session(id_token_hint, post_logout_redirect_uri, state, logout_verifier)
OpenID Connect Front- and Back-channel Enabled Logout

This endpoint initiates and completes end-user logout at Ory Hydra and initiates OpenID Connect front-channel and back-channel logout:  - https://openid.net/specs/openid-connect-rpinitiated-1_0.html - https://openid.net/specs/openid-connect-frontchannel-1_0.html - https://openid.net/specs/openid-connect-backchannel-1_0.html  Back-channel logout is performed asynchronously and does not affect the logout flow.  If a client that took part in the session has a `frontchannel_logout_uri`, the response is an HTML page with status 200 that loads these URLs and then redirects to the post-logout URL. Errors redirect the end-user to the error UI.  The endpoint also accepts the parameters as a form-encoded POST request. Redirect the end-user's browser to this endpoint instead of calling it through the Ory SDK.

### Example

```rust
use ory_client::apis::configuration::Configuration;
use ory_client::apis::oidc_api;

#[tokio::main]
async fn main() {
    let mut configuration = Configuration::new();
    let id_token_hint = None; // String | A previously issued ID token of the logged-in end-user. It identifies the end-user and the OAuth 2.0 client that requests the logout. Without it, the logout is treated as initiated by the OpenID provider, which does not allow `post_logout_redirect_uri` and `state`. An expired ID token is accepted, but it must contain the `sid` claim. (optional)
    let post_logout_redirect_uri = None; // String | The URL to redirect the end-user to after the logout. It must exactly match one of the `post_logout_redirect_uris` of the OAuth 2.0 client named in `id_token_hint`. Requires `id_token_hint`. Without it, the end-user is redirected to the configured default post-logout URL. (optional)
    let state = None; // String | An opaque value that is appended to `post_logout_redirect_uri`, so the client can restore its state after the logout. Requires `id_token_hint`. (optional)
    let logout_verifier = None; // String | The logout verifier. Ory adds it to the URL when the logout UI accepts the logout request. Do not set it yourself. (optional)
    match oidc_api::revoke_oidc_session(&configuration, id_token_hint, post_logout_redirect_uri, state, logout_verifier).await {
        Ok(response) => println!("OidcApi::revoke_oidc_session: {:?}", response),
        Err(error) => eprintln!("Error calling OidcApi::revoke_oidc_session: {:?}", error),
    }
}
```

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id_token_hint** | Option<**String**> | A previously issued ID token of the logged-in end-user. It identifies the end-user and the OAuth 2.0 client that requests the logout. Without it, the logout is treated as initiated by the OpenID provider, which does not allow `post_logout_redirect_uri` and `state`. An expired ID token is accepted, but it must contain the `sid` claim. |  |
**post_logout_redirect_uri** | Option<**String**> | The URL to redirect the end-user to after the logout. It must exactly match one of the `post_logout_redirect_uris` of the OAuth 2.0 client named in `id_token_hint`. Requires `id_token_hint`. Without it, the end-user is redirected to the configured default post-logout URL. |  |
**state** | Option<**String**> | An opaque value that is appended to `post_logout_redirect_uri`, so the client can restore its state after the logout. Requires `id_token_hint`. |  |
**logout_verifier** | Option<**String**> | The logout verifier. Ory adds it to the URL when the logout UI accepts the logout request. Do not set it yourself. |  |

### Return type

**String**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/html

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## set_oidc_dynamic_client

> models::OAuth2Client set_oidc_dynamic_client(id, o_auth2_client)
Set OAuth 2.0 Client using OpenID Connect Dynamic Client Registration

This endpoint behaves like the administrative counterpart (`setOAuth2Client`) but is capable of facing the public internet directly to be used by third parties. It implements the OAuth 2.0 Dynamic Client Registration Management Protocol (RFC 7592). It is disabled by default, and an administrator can enable it.  The request body replaces the client's metadata. You cannot set or change `client_secret` with this endpoint: a request that includes it fails with `403`. The client keeps its secret, and the response does not include it. Invalid metadata fails with `400`.  The response contains a new `registration_access_token`. The previous token stops working, so store the new one.  Authenticate with the client's registration access token as a bearer token: `Authorization: Bearer <registration_access_token>`. The client ID and client secret are not accepted. A missing or wrong token, or an unknown client, returns `401`. If dynamic client registration is disabled, the endpoint returns `404`.

### Example

```rust
use ory_client::apis::configuration::Configuration;
use ory_client::apis::oidc_api;

#[tokio::main]
async fn main() {
    let mut configuration = Configuration::new();
    configuration.bearer_access_token = Some("ory_pat_...".to_owned());
    let id = "f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c"; // String | The ID of the OAuth 2.0 client.
    let o_auth2_client = Default::default(); // OAuth2Client | OAuth 2.0 Client Request Body
    match oidc_api::set_oidc_dynamic_client(&configuration, id, o_auth2_client).await {
        Ok(response) => println!("OidcApi::set_oidc_dynamic_client: {:?}", response),
        Err(error) => eprintln!("Error calling OidcApi::set_oidc_dynamic_client: {:?}", error),
    }
}
```

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | The ID of the OAuth 2.0 client. | [required] |
**o_auth2_client** | [**OAuth2Client**](OAuth2Client.md) | OAuth 2.0 Client Request Body | [required] |

### Return type

[**models::OAuth2Client**](oAuth2Client.md)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

