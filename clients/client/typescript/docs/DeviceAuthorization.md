# DeviceAuthorization

The response of the OAuth 2.0 device authorization endpoint.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**device_code** | **string** | The device verification code. | [optional] [default to undefined]
**expires_in** | **number** | The lifetime in seconds of the \&quot;device_code\&quot; and \&quot;user_code\&quot;. | [optional] [default to undefined]
**interval** | **number** | The minimum amount of time in seconds that the client SHOULD wait between polling requests to the token endpoint.  If no value is provided, clients MUST use 5 as the default. | [optional] [default to undefined]
**user_code** | **string** | The end-user verification code. | [optional] [default to undefined]
**verification_uri** | **string** | The device verification endpoint, &#x60;/oauth2/device/verify&#x60; at the public URL. The device shows it to the end-user, who opens it and enters the user code. A device can show a shorter vanity URL instead, such as &#x60;https://example.com/tv&#x60;, that redirects to this URL. | [optional] [default to undefined]
**verification_uri_complete** | **string** | The device verification endpoint with the user code in the &#x60;user_code&#x60; query parameter, for example to show as a QR code. The end-user doesn\&#39;t have to enter the user code. A device can show a shorter vanity URL instead, such as &#x60;https://example.com/tv?user_code&#x3D;kT7pGx3M&#x60;, that redirects to this URL and keeps the &#x60;user_code&#x60; query parameter. | [optional] [default to undefined]

## Example

```typescript
import { DeviceAuthorization } from '@ory/client';

const instance: DeviceAuthorization = {
    device_code,
    expires_in,
    interval,
    user_code,
    verification_uri,
    verification_uri_complete,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
