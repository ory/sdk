# CreateJsonWebKeySet

Create JSON Web Key Set Request Body

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**alg** | **string** | JSON Web Key Algorithm  The algorithm of the key to generate: &#x60;RS256&#x60;, &#x60;RS384&#x60;, &#x60;RS512&#x60; (4096-bit RSA), &#x60;PS256&#x60;, &#x60;PS384&#x60;, &#x60;PS512&#x60; (2048-bit RSA), &#x60;ES256&#x60; (P-256), &#x60;ES384&#x60; (P-384), &#x60;ES512&#x60; (P-521), or &#x60;EdDSA&#x60; (Ed25519). A Hardware Security Module (HSM) supports only &#x60;RS256&#x60;, &#x60;ES256&#x60;, and &#x60;ES512&#x60;. | [default to undefined]
**kid** | **string** | JSON Web Key ID  The key ID of the generated key. If empty, Ory Hydra uses a random UUID. | [default to undefined]
**use** | **string** | JSON Web Key Use  The \&quot;use\&quot; (public key use) parameter of the generated key. Ory Hydra generates key pairs for the signature algorithms listed in &#x60;alg&#x60; only, so use &#x60;sig&#x60;, the default. Ory Hydra stores the value as given. | [default to undefined]

## Example

```typescript
import { CreateJsonWebKeySet } from '@ory/client';

const instance: CreateJsonWebKeySet = {
    alg,
    kid,
    use,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
