# CredentialSupportedDraft00

Includes information about the supported verifiable credentials.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cryptographic_binding_methods_supported** | **Array&lt;string&gt;** | The methods that bind a credential to the key of its holder. | [optional] [default to undefined]
**cryptographic_suites_supported** | **Array&lt;string&gt;** | The algorithms that Ory accepts for the signature of the proof of possession. | [optional] [default to undefined]
**format** | **string** | The format of the credentials. | [optional] [default to undefined]
**types** | **Array&lt;string&gt;** | The types of the credentials. | [optional] [default to undefined]

## Example

```typescript
import { CredentialSupportedDraft00 } from '@ory/client';

const instance: CredentialSupportedDraft00 = {
    cryptographic_binding_methods_supported,
    cryptographic_suites_supported,
    format,
    types,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
