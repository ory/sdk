# DeviceAuthorization

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**device_code** | Option<**String**> | The device verification code. | [optional]
**expires_in** | Option<**i64**> | The lifetime in seconds of the \"device_code\" and \"user_code\". | [optional]
**interval** | Option<**i64**> | The minimum amount of time in seconds that the client SHOULD wait between polling requests to the token endpoint.  If no value is provided, clients MUST use 5 as the default. | [optional]
**user_code** | Option<**String**> | The end-user verification code. | [optional]
**verification_uri** | Option<**String**> | The device verification endpoint, `/oauth2/device/verify` at the public URL. The device shows it to the end-user, who opens it and enters the user code. A device can show a shorter vanity URL instead, such as `https://example.com/tv`, that redirects to this URL. | [optional]
**verification_uri_complete** | Option<**String**> | The device verification endpoint with the user code in the `user_code` query parameter, for example to show as a QR code. The end-user doesn't have to enter the user code. A device can show a shorter vanity URL instead, such as `https://example.com/tv?user_code=kT7pGx3M`, that redirects to this URL and keeps the `user_code` query parameter. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


