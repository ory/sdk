# TrustedOAuth2JwtGrantIssuer

OAuth2 JWT Bearer Grant Type Issuer Trust Relationship

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**allow_any_subject** | **boolean** | Whether JWT assertions from this issuer may have any subject. | [optional] [default to undefined]
**created_at** | **string** | The time when the trust relationship was created. | [optional] [default to undefined]
**expires_at** | **string** | The time when the trust relationship expires. Ory rejects JWT assertions that rely on it after this time. | [optional] [default to undefined]
**id** | **string** | The ID of the trust relationship. | [optional] [default to undefined]
**issuer** | **string** | The issuer of the JWT assertions, matched against their &#x60;iss&#x60; claim. | [optional] [default to undefined]
**public_key** | [**TrustedOAuth2JwtGrantJsonWebKey**](TrustedOAuth2JwtGrantJsonWebKey.md) |  | [optional] [default to undefined]
**scope** | **Array&lt;string&gt;** | The scopes that JWT assertions from this issuer may request. A token request for a scope that none of these values allows fails with &#x60;invalid_scope&#x60;. | [optional] [default to undefined]
**subject** | **string** | The subject of the JWT assertions, matched against their &#x60;sub&#x60; claim. It is empty when &#x60;allow_any_subject&#x60; is true. | [optional] [default to undefined]

## Example

```typescript
import { TrustedOAuth2JwtGrantIssuer } from '@ory/client';

const instance: TrustedOAuth2JwtGrantIssuer = {
    allow_any_subject,
    created_at,
    expires_at,
    id,
    issuer,
    public_key,
    scope,
    subject,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
