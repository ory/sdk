# CreateJsonWebKeySet

Create JSON Web Key Set Request Body

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**alg** | **str** | The algorithm of the key to generate: &#x60;RS256&#x60;, &#x60;RS384&#x60;, &#x60;RS512&#x60; (4096-bit RSA), &#x60;PS256&#x60;, &#x60;PS384&#x60;, &#x60;PS512&#x60; (2048-bit RSA), &#x60;ES256&#x60; (P-256), &#x60;ES384&#x60; (P-384), &#x60;ES512&#x60; (P-521), &#x60;EdDSA&#x60; (Ed25519), &#x60;ML-DSA-44&#x60;, &#x60;ML-DSA-65&#x60;, or &#x60;ML-DSA-87&#x60;. A Hardware Security Module (HSM) supports only &#x60;RS256&#x60;, &#x60;ES256&#x60;, and &#x60;ES512&#x60;. A build with the FIPS 140-3 Go Cryptographic Module v1.0.0 does not support ML-DSA. | 
**kid** | **str** | The key ID of the generated key. If empty, Ory Hydra uses a random UUID. | 
**use** | **str** | The \&quot;use\&quot; (public key use) parameter of the generated key. Ory Hydra generates key pairs for the signature algorithms listed in &#x60;alg&#x60; only, so use &#x60;sig&#x60;, the default. Ory Hydra stores the value as given. | 

## Example

```python
from ory_client.models.create_json_web_key_set import CreateJsonWebKeySet

# TODO update the JSON string below
json = "{}"
# create an instance of CreateJsonWebKeySet from a JSON string
create_json_web_key_set_instance = CreateJsonWebKeySet.from_json(json)
# print the JSON string representation of the object
print(CreateJsonWebKeySet.to_json())

# convert the object into a dict
create_json_web_key_set_dict = create_json_web_key_set_instance.to_dict()
# create an instance of CreateJsonWebKeySet from a dict
create_json_web_key_set_from_dict = CreateJsonWebKeySet.from_dict(create_json_web_key_set_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


