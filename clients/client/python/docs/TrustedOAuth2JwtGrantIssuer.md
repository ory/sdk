# TrustedOAuth2JwtGrantIssuer

OAuth2 JWT Bearer Grant Type Issuer Trust Relationship

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**allow_any_subject** | **bool** | Whether JWT assertions from this issuer may have any subject. | [optional] 
**created_at** | **datetime** | The time when the trust relationship was created. | [optional] 
**expires_at** | **datetime** | The time when the trust relationship expires. Ory rejects JWT assertions that rely on it after this time. | [optional] 
**id** | **str** | The ID of the trust relationship. | [optional] 
**issuer** | **str** | The issuer of the JWT assertions, matched against their &#x60;iss&#x60; claim. | [optional] 
**public_key** | [**TrustedOAuth2JwtGrantJsonWebKey**](TrustedOAuth2JwtGrantJsonWebKey.md) |  | [optional] 
**scope** | **List[str]** | The scopes that JWT assertions from this issuer may request. A token request for a scope that none of these values allows fails with &#x60;invalid_scope&#x60;. | [optional] 
**subject** | **str** | The subject of the JWT assertions, matched against their &#x60;sub&#x60; claim. It is empty when &#x60;allow_any_subject&#x60; is true. | [optional] 

## Example

```python
from ory_client.models.trusted_o_auth2_jwt_grant_issuer import TrustedOAuth2JwtGrantIssuer

# TODO update the JSON string below
json = "{}"
# create an instance of TrustedOAuth2JwtGrantIssuer from a JSON string
trusted_o_auth2_jwt_grant_issuer_instance = TrustedOAuth2JwtGrantIssuer.from_json(json)
# print the JSON string representation of the object
print(TrustedOAuth2JwtGrantIssuer.to_json())

# convert the object into a dict
trusted_o_auth2_jwt_grant_issuer_dict = trusted_o_auth2_jwt_grant_issuer_instance.to_dict()
# create an instance of TrustedOAuth2JwtGrantIssuer from a dict
trusted_o_auth2_jwt_grant_issuer_from_dict = TrustedOAuth2JwtGrantIssuer.from_dict(trusted_o_auth2_jwt_grant_issuer_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


