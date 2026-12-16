# \WellknownApi

All URIs are relative to *https://playground.projects.oryapis.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**discover_json_web_keys**](WellknownApi.md#discover_json_web_keys) | **GET** /.well-known/jwks.json | Discover Well-Known JSON Web Keys
[**discover_oidc_configuration**](WellknownApi.md#discover_oidc_configuration) | **GET** /.well-known/openid-configuration | OpenID Connect Discovery



## discover_json_web_keys

> models::JsonWebKeySet discover_json_web_keys()
Discover Well-Known JSON Web Keys

This endpoint returns the public JSON Web Keys that verify OpenID Connect ID tokens and OAuth 2.0 JWT access tokens. Use it with client libraries such as [node-jwks-rsa](https://github.com/auth0/node-jwks-rsa). It always includes the key sets `hydra.openid.id-token` and `hydra.jwt.access-token`, and the key sets listed in the `webfinger.jwks.broadcast_keys` configuration value. Each key is reduced to its public part, and symmetric keys are left out. If a listed key set does not exist yet, Ory Hydra generates an RS256 key pair for it.  To publish your own keys, create or import a key set with the `createJsonWebKeySet` or `setJsonWebKeySet` operation, and add its name to `webfinger.jwks.broadcast_keys`.

### Example

```rust
use ory_client::apis::configuration::Configuration;
use ory_client::apis::wellknown_api;

#[tokio::main]
async fn main() {
    let mut configuration = Configuration::new();
    match wellknown_api::discover_json_web_keys(&configuration).await {
        Ok(response) => println!("WellknownApi::discover_json_web_keys: {:?}", response),
        Err(error) => eprintln!("Error calling WellknownApi::discover_json_web_keys: {:?}", error),
    }
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::JsonWebKeySet**](jsonWebKeySet.md)

### Authorization

No authorization required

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
use ory_client::apis::wellknown_api;

#[tokio::main]
async fn main() {
    let mut configuration = Configuration::new();
    match wellknown_api::discover_oidc_configuration(&configuration).await {
        Ok(response) => println!("WellknownApi::discover_oidc_configuration: {:?}", response),
        Err(error) => eprintln!("Error calling WellknownApi::discover_oidc_configuration: {:?}", error),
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

