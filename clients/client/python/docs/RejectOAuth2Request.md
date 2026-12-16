# RejectOAuth2Request


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error** | **str** | The error code that the OAuth 2.0 client receives. Use an OAuth 2.0 or OpenID Connect error code, for example &#x60;access_denied&#x60;, &#x60;login_required&#x60;, &#x60;consent_required&#x60;, or &#x60;interaction_required&#x60;.  If empty, Ory uses &#x60;login request denied&#x60; when rejecting a login request and &#x60;consent request denied&#x60; when rejecting a consent request. These defaults aren&#39;t standard OAuth 2.0 error codes, so set &#x60;error&#x60;, for example to &#x60;access_denied&#x60;, to let clients handle the denial. | [optional] 
**error_debug** | **str** | Technical details for developers. Ory adds them to the &#x60;error_description&#x60; sent to the client only if &#x60;oauth2.expose_internal_errors&#x60; is enabled. In Ory Network, that is the case unless the project uses strict security mode. Don&#39;t include sensitive information. | [optional] 
**error_description** | **str** | Description of the error in a human readable format. | [optional] 
**error_hint** | **str** | A hint that helps resolve the error. Ory appends it to the &#x60;error_description&#x60; sent to the client. | [optional] 
**status_code** | **int** | The HTTP status code of the error, such as &#x60;401&#x60; or &#x60;403&#x60;. Defaults to &#x60;400&#x60;. | [optional] 

## Example

```python
from ory_client.models.reject_o_auth2_request import RejectOAuth2Request

# TODO update the JSON string below
json = "{}"
# create an instance of RejectOAuth2Request from a JSON string
reject_o_auth2_request_instance = RejectOAuth2Request.from_json(json)
# print the JSON string representation of the object
print(RejectOAuth2Request.to_json())

# convert the object into a dict
reject_o_auth2_request_dict = reject_o_auth2_request_instance.to_dict()
# create an instance of RejectOAuth2Request from a dict
reject_o_auth2_request_from_dict = RejectOAuth2Request.from_dict(reject_o_auth2_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


