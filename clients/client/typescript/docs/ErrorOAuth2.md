# ErrorOAuth2

Error

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error** | **string** | Error  The error code, for example one of the codes defined in RFC 6749 Section 5.2. | [optional] [default to undefined]
**error_debug** | **string** | Error Debug Information  Ory includes debug information in &#x60;error_description&#x60; when it is configured to share debug messages with clients, and does not return this field. | [optional] [default to undefined]
**error_description** | **string** | Error Description  A human-readable description of the error, followed by a hint that helps identify its cause. | [optional] [default to undefined]
**error_hint** | **string** | Error Hint  Helps the user identify the error cause. Ory includes the hint in &#x60;error_description&#x60; and does not return this field. | [optional] [default to undefined]
**status_code** | **number** | HTTP Status Code  Ory sends the status code as the HTTP response status and does not return this field. | [optional] [default to undefined]

## Example

```typescript
import { ErrorOAuth2 } from '@ory/client';

const instance: ErrorOAuth2 = {
    error,
    error_debug,
    error_description,
    error_hint,
    status_code,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
