# CreateVerifiableCredentialRequestBody


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**format** | **str** | The format of the credential. Ory supports only &#x60;jwt_vc_json&#x60;. | [optional] 
**proof** | [**VerifiableCredentialProof**](VerifiableCredentialProof.md) |  | [optional] 
**types** | **List[str]** | The types of the credential. Ory ignores this value and issues credentials of the types &#x60;VerifiableCredential&#x60; and &#x60;UserInfoCredential&#x60;. | [optional] 

## Example

```python
from ory_client.models.create_verifiable_credential_request_body import CreateVerifiableCredentialRequestBody

# TODO update the JSON string below
json = "{}"
# create an instance of CreateVerifiableCredentialRequestBody from a JSON string
create_verifiable_credential_request_body_instance = CreateVerifiableCredentialRequestBody.from_json(json)
# print the JSON string representation of the object
print(CreateVerifiableCredentialRequestBody.to_json())

# convert the object into a dict
create_verifiable_credential_request_body_dict = create_verifiable_credential_request_body_instance.to_dict()
# create an instance of CreateVerifiableCredentialRequestBody from a dict
create_verifiable_credential_request_body_from_dict = CreateVerifiableCredentialRequestBody.from_dict(create_verifiable_credential_request_body_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


