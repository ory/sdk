# TrustedOAuth2JwtGrantJsonWebKey

OAuth2 JWT Bearer Grant Type Issuer Trusted JSON Web Key

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kid** | **str** | The key ID of the trusted public key. It matches the &#x60;kid&#x60; header of the JWT assertions it verifies. | [optional] 
**set** | **str** | The JSON Web Key Set that holds the trusted public key. It is always equal to &#x60;issuer&#x60;. Read the key with the &#x60;getJsonWebKey&#x60; operation. | [optional] 

## Example

```python
from ory_client.models.trusted_o_auth2_jwt_grant_json_web_key import TrustedOAuth2JwtGrantJsonWebKey

# TODO update the JSON string below
json = "{}"
# create an instance of TrustedOAuth2JwtGrantJsonWebKey from a JSON string
trusted_o_auth2_jwt_grant_json_web_key_instance = TrustedOAuth2JwtGrantJsonWebKey.from_json(json)
# print the JSON string representation of the object
print(TrustedOAuth2JwtGrantJsonWebKey.to_json())

# convert the object into a dict
trusted_o_auth2_jwt_grant_json_web_key_dict = trusted_o_auth2_jwt_grant_json_web_key_instance.to_dict()
# create an instance of TrustedOAuth2JwtGrantJsonWebKey from a dict
trusted_o_auth2_jwt_grant_json_web_key_from_dict = TrustedOAuth2JwtGrantJsonWebKey.from_dict(trusted_o_auth2_jwt_grant_json_web_key_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


