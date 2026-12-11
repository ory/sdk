# ErrorOAuth2

Error

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error** | **str** | Error  The error code, for example one of the codes defined in RFC 6749 Section 5.2. | [optional] 
**error_debug** | **str** | Error Debug Information  Ory includes debug information in &#x60;error_description&#x60; when it is configured to share debug messages with clients, and does not return this field. | [optional] 
**error_description** | **str** | Error Description  A human-readable description of the error, followed by a hint that helps identify its cause. | [optional] 
**error_hint** | **str** | Error Hint  Helps the user identify the error cause. Ory includes the hint in &#x60;error_description&#x60; and does not return this field. | [optional] 
**status_code** | **int** | HTTP Status Code  Ory sends the status code as the HTTP response status and does not return this field. | [optional] 

## Example

```python
from ory_client.models.error_o_auth2 import ErrorOAuth2

# TODO update the JSON string below
json = "{}"
# create an instance of ErrorOAuth2 from a JSON string
error_o_auth2_instance = ErrorOAuth2.from_json(json)
# print the JSON string representation of the object
print(ErrorOAuth2.to_json())

# convert the object into a dict
error_o_auth2_dict = error_o_auth2_instance.to_dict()
# create an instance of ErrorOAuth2 from a dict
error_o_auth2_from_dict = ErrorOAuth2.from_dict(error_o_auth2_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


