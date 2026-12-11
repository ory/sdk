
# OAuth2Client

OAuth 2.0 Clients are used to perform OAuth 2.0 and OpenID Connect flows. Usually, OAuth 2.0 clients are generated for applications which want to consume your OAuth 2.0 or OpenID Connect capabilities.

## Properties

Name | Type
------------ | -------------
`access_token_strategy` | string
`allowed_cors_origins` | Array&lt;string&gt;
`audience` | Array&lt;string&gt;
`authorization_code_grant_access_token_lifespan` | string
`authorization_code_grant_id_token_lifespan` | string
`authorization_code_grant_refresh_token_lifespan` | string
`backchannel_logout_session_required` | boolean
`backchannel_logout_uri` | string
`client_credentials_grant_access_token_lifespan` | string
`client_id` | string
`client_name` | string
`client_secret` | string
`client_secret_expires_at` | number
`client_uri` | string
`contacts` | Array&lt;string&gt;
`created_at` | Date
`device_authorization_grant_access_token_lifespan` | string
`device_authorization_grant_id_token_lifespan` | string
`device_authorization_grant_refresh_token_lifespan` | string
`frontchannel_logout_session_required` | boolean
`frontchannel_logout_uri` | string
`grant_types` | Array&lt;string&gt;
`implicit_grant_access_token_lifespan` | string
`implicit_grant_id_token_lifespan` | string
`jwks` | [JsonWebKeySet](JsonWebKeySet.md)
`jwks_uri` | string
`jwt_bearer_grant_access_token_lifespan` | string
`logo_uri` | string
`metadata` | object
`owner` | string
`policy_uri` | string
`post_logout_redirect_uris` | Array&lt;string&gt;
`redirect_uris` | Array&lt;string&gt;
`refresh_token_grant_access_token_lifespan` | string
`refresh_token_grant_id_token_lifespan` | string
`refresh_token_grant_refresh_token_lifespan` | string
`registration_access_token` | string
`registration_client_uri` | string
`request_object_signing_alg` | string
`request_uris` | Array&lt;string&gt;
`response_types` | Array&lt;string&gt;
`scope` | string
`sector_identifier_uri` | string
`skip_consent` | boolean
`skip_logout_consent` | boolean
`subject_type` | string
`token_endpoint_auth_method` | string
`token_endpoint_auth_signing_alg` | string
`tos_uri` | string
`updated_at` | Date
`userinfo_signed_response_alg` | string

## Example

```typescript
import type { OAuth2Client } from '@ory/client-fetch'

// TODO: Update the object below with actual values
const example = {
  "access_token_strategy": opaque,
  "allowed_cors_origins": ["https://app.example.com"],
  "audience": ["https://api.example.com"],
  "authorization_code_grant_access_token_lifespan": 1h0m0s,
  "authorization_code_grant_id_token_lifespan": 1h0m0s,
  "authorization_code_grant_refresh_token_lifespan": 1h0m0s,
  "backchannel_logout_session_required": true,
  "backchannel_logout_uri": https://app.example.com/logout/backchannel,
  "client_credentials_grant_access_token_lifespan": 1h0m0s,
  "client_id": f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c,
  "client_name": Example App,
  "client_secret": tQEh4qebEKhw…,
  "client_secret_expires_at": 0,
  "client_uri": https://app.example.com,
  "contacts": ["admin@example.com"],
  "created_at": 2026-12-08T10:15:30Z,
  "device_authorization_grant_access_token_lifespan": 1h0m0s,
  "device_authorization_grant_id_token_lifespan": 1h0m0s,
  "device_authorization_grant_refresh_token_lifespan": 1h0m0s,
  "frontchannel_logout_session_required": true,
  "frontchannel_logout_uri": https://app.example.com/logout/frontchannel,
  "grant_types": ["authorization_code","refresh_token"],
  "implicit_grant_access_token_lifespan": 1h0m0s,
  "implicit_grant_id_token_lifespan": 1h0m0s,
  "jwks": null,
  "jwks_uri": https://app.example.com/.well-known/jwks.json,
  "jwt_bearer_grant_access_token_lifespan": 1h0m0s,
  "logo_uri": https://app.example.com/logo.png,
  "metadata": null,
  "owner": example-org,
  "policy_uri": https://app.example.com/privacy,
  "post_logout_redirect_uris": ["https://app.example.com/logout/callback"],
  "redirect_uris": ["https://app.example.com/oauth2/callback"],
  "refresh_token_grant_access_token_lifespan": 1h0m0s,
  "refresh_token_grant_id_token_lifespan": 1h0m0s,
  "refresh_token_grant_refresh_token_lifespan": 1h0m0s,
  "registration_access_token": ory_at_227D3xKgrqb1S…,
  "registration_client_uri": https://{slug}.projects.oryapis.com/oauth2/register/f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c,
  "request_object_signing_alg": RS256,
  "request_uris": ["https://app.example.com/oauth2/request.jwt"],
  "response_types": ["code"],
  "scope": openid offline_access,
  "sector_identifier_uri": https://app.example.com/oauth2/sector-identifier.json,
  "skip_consent": false,
  "skip_logout_consent": false,
  "subject_type": public,
  "token_endpoint_auth_method": client_secret_basic,
  "token_endpoint_auth_signing_alg": RS256,
  "tos_uri": https://app.example.com/terms,
  "updated_at": 2026-12-08T10:15:30Z,
  "userinfo_signed_response_alg": none,
} satisfies OAuth2Client

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as OAuth2Client
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


