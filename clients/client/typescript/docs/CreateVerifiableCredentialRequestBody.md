# CreateVerifiableCredentialRequestBody


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**format** | **string** | The format of the credential. Ory supports only &#x60;jwt_vc_json&#x60;. | [optional] [default to undefined]
**proof** | [**VerifiableCredentialProof**](VerifiableCredentialProof.md) |  | [optional] [default to undefined]
**types** | **Array&lt;string&gt;** | The types of the credential. Ory ignores this value and issues credentials of the types &#x60;VerifiableCredential&#x60; and &#x60;UserInfoCredential&#x60;. | [optional] [default to undefined]

## Example

```typescript
import { CreateVerifiableCredentialRequestBody } from '@ory/client';

const instance: CreateVerifiableCredentialRequestBody = {
    format,
    proof,
    types,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
