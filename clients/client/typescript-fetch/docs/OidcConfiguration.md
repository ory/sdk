
# OidcConfiguration

Includes links to several endpoints (for example `/oauth2/token`) and exposes information on supported signature algorithms among others.

## Properties

Name | Type
------------ | -------------
`authorization_endpoint` | string
`backchannel_logout_session_supported` | boolean
`backchannel_logout_supported` | boolean
`claims_parameter_supported` | boolean
`claims_supported` | Array&lt;string&gt;
`client_id_metadata_document_supported` | boolean
`code_challenge_methods_supported` | Array&lt;string&gt;
`credentials_endpoint_draft_00` | string
`credentials_supported_draft_00` | [Array&lt;CredentialSupportedDraft00&gt;](CredentialSupportedDraft00.md)
`device_authorization_endpoint` | string
`dpop_signing_alg_values_supported` | Array&lt;string&gt;
`end_session_endpoint` | string
`frontchannel_logout_session_supported` | boolean
`frontchannel_logout_supported` | boolean
`grant_types_supported` | Array&lt;string&gt;
`id_token_signed_response_alg` | Array&lt;string&gt;
`id_token_signing_alg_values_supported` | Array&lt;string&gt;
`issuer` | string
`jwks_uri` | string
`registration_endpoint` | string
`request_object_signing_alg_values_supported` | Array&lt;string&gt;
`request_parameter_supported` | boolean
`request_uri_parameter_supported` | boolean
`require_request_uri_registration` | boolean
`response_modes_supported` | Array&lt;string&gt;
`response_types_supported` | Array&lt;string&gt;
`revocation_endpoint` | string
`revocation_endpoint_auth_methods_supported` | Array&lt;string&gt;
`revocation_endpoint_auth_signing_alg_values_supported` | Array&lt;string&gt;
`scopes_supported` | Array&lt;string&gt;
`subject_types_supported` | Array&lt;string&gt;
`token_endpoint` | string
`token_endpoint_auth_methods_supported` | Array&lt;string&gt;
`token_endpoint_auth_signing_alg_values_supported` | Array&lt;string&gt;
`userinfo_endpoint` | string
`userinfo_signed_response_alg` | Array&lt;string&gt;
`userinfo_signing_alg_values_supported` | Array&lt;string&gt;

## Example

```typescript
import type { OidcConfiguration } from '@ory/client-fetch'

// TODO: Update the object below with actual values
const example = {
  "authorization_endpoint": https://{slug}.projects.oryapis.com/oauth2/auth,
  "backchannel_logout_session_supported": true,
  "backchannel_logout_supported": true,
  "claims_parameter_supported": false,
  "claims_supported": ["sub","email","email_verified","name"],
  "client_id_metadata_document_supported": true,
  "code_challenge_methods_supported": ["S256"],
  "credentials_endpoint_draft_00": https://{slug}.projects.oryapis.com/credentials,
  "credentials_supported_draft_00": null,
  "device_authorization_endpoint": https://{slug}.projects.oryapis.com/oauth2/device/auth,
  "dpop_signing_alg_values_supported": ["ES256","EdDSA","PS256"],
  "end_session_endpoint": https://{slug}.projects.oryapis.com/oauth2/sessions/logout,
  "frontchannel_logout_session_supported": true,
  "frontchannel_logout_supported": true,
  "grant_types_supported": ["authorization_code","implicit","client_credentials","refresh_token","urn:ietf:params:oauth:grant-type:jwt-bearer","urn:ietf:params:oauth:grant-type:device_code"],
  "id_token_signed_response_alg": ["RS256"],
  "id_token_signing_alg_values_supported": ["RS256"],
  "issuer": https://{slug}.projects.oryapis.com,
  "jwks_uri": https://{slug}.projects.oryapis.com/.well-known/jwks.json,
  "registration_endpoint": https://{slug}.projects.oryapis.com/oauth2/register,
  "request_object_signing_alg_values_supported": ["none","RS256","RS384","RS512","PS256","PS384","PS512","ES256","ES384","ES512","ML-DSA-44","ML-DSA-65","ML-DSA-87"],
  "request_parameter_supported": true,
  "request_uri_parameter_supported": true,
  "require_request_uri_registration": true,
  "response_modes_supported": ["query","fragment","form_post"],
  "response_types_supported": ["code","code id_token","code token","id_token","token id_token","token","token id_token code"],
  "revocation_endpoint": https://{slug}.projects.oryapis.com/oauth2/revoke,
  "revocation_endpoint_auth_methods_supported": ["client_secret_post","client_secret_basic","private_key_jwt","none"],
  "revocation_endpoint_auth_signing_alg_values_supported": ["RS256","RS384","RS512","PS256","PS384","PS512","ES256","ES384","ES512","ML-DSA-44","ML-DSA-65","ML-DSA-87"],
  "scopes_supported": ["offline_access","offline","openid","email","profile"],
  "subject_types_supported": ["public","pairwise"],
  "token_endpoint": https://{slug}.projects.oryapis.com/oauth2/token,
  "token_endpoint_auth_methods_supported": ["client_secret_post","client_secret_basic","private_key_jwt","none"],
  "token_endpoint_auth_signing_alg_values_supported": ["RS256","RS384","RS512","PS256","PS384","PS512","ES256","ES384","ES512","ML-DSA-44","ML-DSA-65","ML-DSA-87"],
  "userinfo_endpoint": https://{slug}.projects.oryapis.com/userinfo,
  "userinfo_signed_response_alg": ["RS256"],
  "userinfo_signing_alg_values_supported": ["none","RS256"],
} satisfies OidcConfiguration

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as OidcConfiguration
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


