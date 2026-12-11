# TrustOAuth2JwtGrantIssuer

Trust OAuth2 JWT Bearer Grant Type Issuer Request Body

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**allow_any_subject** | **bool** | Whether JWT assertions from this issuer may have any subject. Set either &#x60;subject&#x60; or &#x60;allow_any_subject&#x60;, but not both. | [optional] 
**expires_at** | **datetime** | The time when the trust relationship expires. Ory rejects JWT assertions that rely on it after this time. Ory rounds it to whole seconds. | 
**issuer** | **str** | The issuer of the JWT assertions, matched against their &#x60;iss&#x60; claim. | 
**jwk** | [**JsonWebKey**](JsonWebKey.md) |  | 
**scope** | **List[str]** | The scopes that JWT assertions from this issuer may request. A token request for a scope that none of these values allows fails with &#x60;invalid_scope&#x60;. | 
**subject** | **str** | The subject of the JWT assertions, matched against their &#x60;sub&#x60; claim. Set either &#x60;subject&#x60; or &#x60;allow_any_subject&#x60;, but not both. | [optional] 

## Example

```python
from ory_client.models.trust_o_auth2_jwt_grant_issuer import TrustOAuth2JwtGrantIssuer

# TODO update the JSON string below
json = "{}"
# create an instance of TrustOAuth2JwtGrantIssuer from a JSON string
trust_o_auth2_jwt_grant_issuer_instance = TrustOAuth2JwtGrantIssuer.from_json(json)
# print the JSON string representation of the object
print(TrustOAuth2JwtGrantIssuer.to_json())

# convert the object into a dict
trust_o_auth2_jwt_grant_issuer_dict = trust_o_auth2_jwt_grant_issuer_instance.to_dict()
# create an instance of TrustOAuth2JwtGrantIssuer from a dict
trust_o_auth2_jwt_grant_issuer_from_dict = TrustOAuth2JwtGrantIssuer.from_dict(trust_o_auth2_jwt_grant_issuer_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


