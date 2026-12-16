# OryClient::WellknownApi

All URIs are relative to *https://playground.projects.oryapis.com*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**discover_json_web_keys**](WellknownApi.md#discover_json_web_keys) | **GET** /.well-known/jwks.json | Discover Well-Known JSON Web Keys |
| [**discover_oidc_configuration**](WellknownApi.md#discover_oidc_configuration) | **GET** /.well-known/openid-configuration | OpenID Connect Discovery |


## discover_json_web_keys

> <JsonWebKeySet> discover_json_web_keys

Discover Well-Known JSON Web Keys

This endpoint returns the public JSON Web Keys that verify OpenID Connect ID tokens and OAuth 2.0 JWT access tokens. Use it with client libraries such as [node-jwks-rsa](https://github.com/auth0/node-jwks-rsa). It always includes the key sets `hydra.openid.id-token` and `hydra.jwt.access-token`, and the key sets listed in the `webfinger.jwks.broadcast_keys` configuration value. Each key is reduced to its public part, and symmetric keys are left out. If a listed key set does not exist yet, Ory Hydra generates an RS256 key pair for it.  To publish your own keys, create or import a key set with the `createJsonWebKeySet` or `setJsonWebKeySet` operation, and add its name to `webfinger.jwks.broadcast_keys`.

### Examples

```ruby
require 'time'
require 'ory-client'

api_instance = OryClient::WellknownApi.new

begin
  # Discover Well-Known JSON Web Keys
  result = api_instance.discover_json_web_keys
  p result
rescue OryClient::ApiError => e
  puts "Error when calling WellknownApi->discover_json_web_keys: #{e}"
end
```

#### Using the discover_json_web_keys_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<JsonWebKeySet>, Integer, Hash)> discover_json_web_keys_with_http_info

```ruby
begin
  # Discover Well-Known JSON Web Keys
  data, status_code, headers = api_instance.discover_json_web_keys_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <JsonWebKeySet>
rescue OryClient::ApiError => e
  puts "Error when calling WellknownApi->discover_json_web_keys_with_http_info: #{e}"
end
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


## discover_oidc_configuration

> <OidcConfiguration> discover_oidc_configuration

OpenID Connect Discovery

Returns the OpenID Connect discovery document. It contains the endpoint URLs, the supported grant types, and the supported signing algorithms that a client needs to interact with Ory Hydra. The same document is also served at `/.well-known/oauth-authorization-server` (RFC 8414). Use a certified OpenID Connect client library to consume it: https://openid.net/developers/certified/

### Examples

```ruby
require 'time'
require 'ory-client'

api_instance = OryClient::WellknownApi.new

begin
  # OpenID Connect Discovery
  result = api_instance.discover_oidc_configuration
  p result
rescue OryClient::ApiError => e
  puts "Error when calling WellknownApi->discover_oidc_configuration: #{e}"
end
```

#### Using the discover_oidc_configuration_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<OidcConfiguration>, Integer, Hash)> discover_oidc_configuration_with_http_info

```ruby
begin
  # OpenID Connect Discovery
  data, status_code, headers = api_instance.discover_oidc_configuration_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <OidcConfiguration>
rescue OryClient::ApiError => e
  puts "Error when calling WellknownApi->discover_oidc_configuration_with_http_info: #{e}"
end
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

