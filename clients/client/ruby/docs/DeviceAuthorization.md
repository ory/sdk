# OryClient::DeviceAuthorization

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **device_code** | **String** | The device verification code. | [optional] |
| **expires_in** | **Integer** | The lifetime in seconds of the \&quot;device_code\&quot; and \&quot;user_code\&quot;. | [optional] |
| **interval** | **Integer** | The minimum amount of time in seconds that the client SHOULD wait between polling requests to the token endpoint.  If no value is provided, clients MUST use 5 as the default. | [optional] |
| **user_code** | **String** | The end-user verification code. | [optional] |
| **verification_uri** | **String** | The device verification endpoint, &#x60;/oauth2/device/verify&#x60; at the public URL. The device shows it to the end-user, who opens it and enters the user code. A device can show a shorter vanity URL instead, such as &#x60;https://example.com/tv&#x60;, that redirects to this URL. | [optional] |
| **verification_uri_complete** | **String** | The device verification endpoint with the user code in the &#x60;user_code&#x60; query parameter, for example to show as a QR code. The end-user doesn&#39;t have to enter the user code. A device can show a shorter vanity URL instead, such as &#x60;https://example.com/tv?user_code&#x3D;kT7pGx3M&#x60;, that redirects to this URL and keeps the &#x60;user_code&#x60; query parameter. | [optional] |

## Example

```ruby
require 'ory-client'

instance = OryClient::DeviceAuthorization.new(
  device_code: ory_dc_2CA78SQYK2WjMHCBr-7_DTjovrFm87fNDLvqp-ztUYg.XPZ_TUsr9JNvJhls1SB9GyE25QZcBTOT0566wWhAcaI,
  expires_in: 600,
  interval: 5,
  user_code: kT7pGx3M,
  verification_uri: https://{slug}.projects.oryapis.com/oauth2/device/verify,
  verification_uri_complete: https://{slug}.projects.oryapis.com/oauth2/device/verify?user_code&#x3D;kT7pGx3M
)
```

