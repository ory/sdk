# DeviceAuthorization

The response of the OAuth 2.0 device authorization endpoint.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**device_code** | **str** | The device verification code. | [optional] 
**expires_in** | **int** | The lifetime in seconds of the \&quot;device_code\&quot; and \&quot;user_code\&quot;. | [optional] 
**interval** | **int** | The minimum amount of time in seconds that the client SHOULD wait between polling requests to the token endpoint.  If no value is provided, clients MUST use 5 as the default. | [optional] 
**user_code** | **str** | The end-user verification code. | [optional] 
**verification_uri** | **str** | The device verification endpoint, &#x60;/oauth2/device/verify&#x60; at the public URL. The device shows it to the end-user, who opens it and enters the user code. A device can show a shorter vanity URL instead, such as &#x60;https://example.com/tv&#x60;, that redirects to this URL. | [optional] 
**verification_uri_complete** | **str** | The device verification endpoint with the user code in the &#x60;user_code&#x60; query parameter, for example to show as a QR code. The end-user doesn&#39;t have to enter the user code. A device can show a shorter vanity URL instead, such as &#x60;https://example.com/tv?user_code&#x3D;kT7pGx3M&#x60;, that redirects to this URL and keeps the &#x60;user_code&#x60; query parameter. | [optional] 

## Example

```python
from ory_client.models.device_authorization import DeviceAuthorization

# TODO update the JSON string below
json = "{}"
# create an instance of DeviceAuthorization from a JSON string
device_authorization_instance = DeviceAuthorization.from_json(json)
# print the JSON string representation of the object
print(DeviceAuthorization.to_json())

# convert the object into a dict
device_authorization_dict = device_authorization_instance.to_dict()
# create an instance of DeviceAuthorization from a dict
device_authorization_from_dict = DeviceAuthorization.from_dict(device_authorization_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


