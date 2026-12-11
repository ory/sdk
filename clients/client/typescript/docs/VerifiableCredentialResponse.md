# VerifiableCredentialResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**credential_draft_00** | **string** | The verifiable credential, a JWT signed with the key that signs OpenID Connect ID tokens. Its &#x60;credentialSubject&#x60; contains the end-user\&#39;s &#x60;sub&#x60; and the claims of &#x60;session.id_token&#x60;. | [optional] [default to undefined]
**format** | **string** | The format of the credential. | [optional] [default to undefined]

## Example

```typescript
import { VerifiableCredentialResponse } from '@ory/client';

const instance: VerifiableCredentialResponse = {
    credential_draft_00,
    format,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
