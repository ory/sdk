# TrustOAuth2JwtGrantIssuer

Trust OAuth2 JWT Bearer Grant Type Issuer Request Body

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**allow_any_subject** | **boolean** | Whether JWT assertions from this issuer may have any subject. Set either &#x60;subject&#x60; or &#x60;allow_any_subject&#x60;, but not both. | [optional] [default to undefined]
**expires_at** | **string** | The time when the trust relationship expires. Ory rejects JWT assertions that rely on it after this time. Ory rounds it to whole seconds. | [default to undefined]
**issuer** | **string** | The issuer of the JWT assertions, matched against their &#x60;iss&#x60; claim. | [default to undefined]
**jwk** | [**JsonWebKey**](JsonWebKey.md) |  | [default to undefined]
**scope** | **Array&lt;string&gt;** | The scopes that JWT assertions from this issuer may request. A token request for a scope that none of these values allows fails with &#x60;invalid_scope&#x60;. | [default to undefined]
**subject** | **string** | The subject of the JWT assertions, matched against their &#x60;sub&#x60; claim. Set either &#x60;subject&#x60; or &#x60;allow_any_subject&#x60;, but not both. | [optional] [default to undefined]

## Example

```typescript
import { TrustOAuth2JwtGrantIssuer } from '@ory/client';

const instance: TrustOAuth2JwtGrantIssuer = {
    allow_any_subject,
    expires_at,
    issuer,
    jwk,
    scope,
    subject,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
