# TrustedOAuth2JwtGrantJsonWebKey

OAuth2 JWT Bearer Grant Type Issuer Trusted JSON Web Key

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kid** | **string** | The key ID of the trusted public key. It matches the &#x60;kid&#x60; header of the JWT assertions it verifies. | [optional] [default to undefined]
**set** | **string** | The JSON Web Key Set that holds the trusted public key. It is always equal to &#x60;issuer&#x60;. Read the key with the &#x60;getJsonWebKey&#x60; operation. | [optional] [default to undefined]

## Example

```typescript
import { TrustedOAuth2JwtGrantJsonWebKey } from '@ory/client';

const instance: TrustedOAuth2JwtGrantJsonWebKey = {
    kid,
    set,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
