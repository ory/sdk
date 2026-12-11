# VerifiableCredentialPrimingResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**c_nonce** | **string** | The nonce to include in the &#x60;nonce&#x60; claim of the proof JWT. | [optional] [default to undefined]
**c_nonce_expires_in** | **number** | The lifetime of the nonce in seconds. | [optional] [default to undefined]
**error** | **string** |  | [optional] [default to undefined]
**error_debug** | **string** |  | [optional] [default to undefined]
**error_description** | **string** |  | [optional] [default to undefined]
**error_hint** | **string** |  | [optional] [default to undefined]
**format** | **string** | The format of the credential. The priming response uses &#x60;jwt_vc&#x60;; send &#x60;jwt_vc_json&#x60; in the credential request. | [optional] [default to undefined]
**status_code** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { VerifiableCredentialPrimingResponse } from '@ory/client';

const instance: VerifiableCredentialPrimingResponse = {
    c_nonce,
    c_nonce_expires_in,
    error,
    error_debug,
    error_description,
    error_hint,
    format,
    status_code,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
