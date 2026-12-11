# VerifiableCredentialPrimingResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**c_nonce** | **str** | The nonce to include in the &#x60;nonce&#x60; claim of the proof JWT. | [optional] 
**c_nonce_expires_in** | **int** | The lifetime of the nonce in seconds. | [optional] 
**error** | **str** |  | [optional] 
**error_debug** | **str** |  | [optional] 
**error_description** | **str** |  | [optional] 
**error_hint** | **str** |  | [optional] 
**format** | **str** | The format of the credential. The priming response uses &#x60;jwt_vc&#x60;; send &#x60;jwt_vc_json&#x60; in the credential request. | [optional] 
**status_code** | **int** |  | [optional] 

## Example

```python
from ory_client.models.verifiable_credential_priming_response import VerifiableCredentialPrimingResponse

# TODO update the JSON string below
json = "{}"
# create an instance of VerifiableCredentialPrimingResponse from a JSON string
verifiable_credential_priming_response_instance = VerifiableCredentialPrimingResponse.from_json(json)
# print the JSON string representation of the object
print(VerifiableCredentialPrimingResponse.to_json())

# convert the object into a dict
verifiable_credential_priming_response_dict = verifiable_credential_priming_response_instance.to_dict()
# create an instance of VerifiableCredentialPrimingResponse from a dict
verifiable_credential_priming_response_from_dict = VerifiableCredentialPrimingResponse.from_dict(verifiable_credential_priming_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


