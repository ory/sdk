

# DeviceAuthorization

The response of the OAuth 2.0 device authorization endpoint.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**deviceCode** | **String** | The device verification code. |  [optional] |
|**expiresIn** | **Long** | The lifetime in seconds of the \&quot;device_code\&quot; and \&quot;user_code\&quot;. |  [optional] |
|**interval** | **Long** | The minimum amount of time in seconds that the client SHOULD wait between polling requests to the token endpoint.  If no value is provided, clients MUST use 5 as the default. |  [optional] |
|**userCode** | **String** | The end-user verification code. |  [optional] |
|**verificationUri** | **String** | The device verification endpoint, &#x60;/oauth2/device/verify&#x60; at the public URL. The device shows it to the end-user, who opens it and enters the user code. A device can show a shorter vanity URL instead, such as &#x60;https://example.com/tv&#x60;, that redirects to this URL. |  [optional] |
|**verificationUriComplete** | **String** | The device verification endpoint with the user code in the &#x60;user_code&#x60; query parameter, for example to show as a QR code. The end-user doesn&#39;t have to enter the user code. A device can show a shorter vanity URL instead, such as &#x60;https://example.com/tv?user_code&#x3D;kT7pGx3M&#x60;, that redirects to this URL and keeps the &#x60;user_code&#x60; query parameter. |  [optional] |



