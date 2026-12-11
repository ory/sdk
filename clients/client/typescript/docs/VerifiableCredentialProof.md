# VerifiableCredentialProof


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**jwt** | **string** | A JWT that carries the public key to bind the credential to in its &#x60;jwk&#x60; header, is signed with the matching private key, and has the &#x60;c_nonce&#x60; value that Ory issued in its &#x60;nonce&#x60; claim. | [optional] [default to undefined]
**proof_type** | **string** | The type of the proof. Ory supports only &#x60;jwt&#x60;. | [optional] [default to undefined]

## Example

```typescript
import { VerifiableCredentialProof } from '@ory/client';

const instance: VerifiableCredentialProof = {
    jwt,
    proof_type,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
