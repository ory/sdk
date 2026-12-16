# JsonWebKey


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**alg** | **str** | The algorithm that the key is used with, such as &#x60;RS256&#x60; or &#x60;ES256&#x60;. | 
**crv** | **str** | The curve of an EC key (&#x60;P-256&#x60;, &#x60;P-384&#x60;, or &#x60;P-521&#x60;) or of an OKP key (&#x60;Ed25519&#x60;). | [optional] 
**d** | **str** | The private exponent of an RSA key, or the private key of an EC or OKP key, base64url-encoded. Present only in private keys. | [optional] 
**dp** | **str** | The first factor CRT exponent of an RSA private key, base64url-encoded. | [optional] 
**dq** | **str** | The second factor CRT exponent of an RSA private key, base64url-encoded. | [optional] 
**e** | **str** | The exponent of an RSA public key, base64url-encoded. | [optional] 
**k** | **str** | The secret of a symmetric (&#x60;oct&#x60;) key, base64url-encoded. | [optional] 
**kid** | **str** | The key ID. A JWT names the key that signed it in its &#x60;kid&#x60; header, so that the verifier picks the right key from a key set, for example while keys rotate. | 
**kty** | **str** | The key type: &#x60;RSA&#x60;, &#x60;EC&#x60;, &#x60;OKP&#x60; for EdDSA, or &#x60;oct&#x60; for symmetric keys. The value is case-sensitive. | 
**n** | **str** | The modulus of an RSA public key, base64url-encoded. | [optional] 
**p** | **str** | The first prime factor of an RSA private key, base64url-encoded. | [optional] 
**q** | **str** | The second prime factor of an RSA private key, base64url-encoded. | [optional] 
**qi** | **str** | The first CRT coefficient of an RSA private key, base64url-encoded. | [optional] 
**use** | **str** | What the key is for: &#x60;sig&#x60; to sign data and verify signatures, or &#x60;enc&#x60; to encrypt data. | 
**x** | **str** | The x coordinate of an EC public key, or the public key of an OKP key, base64url-encoded. | [optional] 
**x5c** | **List[str]** | The X.509 certificate chain of the key, as base64-encoded DER certificates. They use standard base64, not base64url. The first certificate contains the key. | [optional] 
**x5t** | **str** | The base64url-encoded SHA-1 thumbprint of the X.509 certificate of the key. | [optional] 
**x5t_s256** | **str** | The base64url-encoded SHA-256 thumbprint of the X.509 certificate of the key. | [optional] 
**x5u** | **str** | The URL of the X.509 certificate chain of the key. | [optional] 
**y** | **str** | The y coordinate of an EC public key, base64url-encoded. | [optional] 

## Example

```python
from ory_client.models.json_web_key import JsonWebKey

# TODO update the JSON string below
json = "{}"
# create an instance of JsonWebKey from a JSON string
json_web_key_instance = JsonWebKey.from_json(json)
# print the JSON string representation of the object
print(JsonWebKey.to_json())

# convert the object into a dict
json_web_key_dict = json_web_key_instance.to_dict()
# create an instance of JsonWebKey from a dict
json_web_key_from_dict = JsonWebKey.from_dict(json_web_key_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


