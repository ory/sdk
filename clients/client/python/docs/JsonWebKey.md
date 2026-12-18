# JsonWebKey

A JSON Web Key (RFC 7517). Besides the members below, a key carries members for its key material, which depend on its key type:  | Member | Key type | Description | |---|---|---| | `crv` | `EC`, `OKP` | The curve: `P-256`, `P-384`, or `P-521` for `EC`, and `Ed25519` for `OKP`. | | `x` | `EC`, `OKP` | The x coordinate of an EC public key, or the public key of an OKP key. | | `y` | `EC` | The y coordinate of an EC public key. | | `n`, `e` | `RSA` | The modulus and the exponent of an RSA public key. | | `d` | `RSA`, `EC`, `OKP` | The private exponent of an RSA key, or the private key of an EC or OKP key. | | `p`, `q` | `RSA` | The prime factors of an RSA private key. | | `dp`, `dq`, `qi` | `RSA` | The CRT exponents and the CRT coefficient of an RSA private key. | | `k` | `oct` | The secret of a symmetric key. | | `pub` | `AKP` | The public key of an ML-DSA key (RFC 9964). | | `priv` | `AKP` | The private seed of an ML-DSA key (RFC 9964). | | `x5c` | Any | The X.509 certificate chain of the key. The first certificate contains the key. | | `x5u` | Any | The URL of the X.509 certificate chain of the key. | | `x5t`, `x5t#S256` | Any | The SHA-1 and the SHA-256 thumbprint of the X.509 certificate of the key. |  The values are base64url-encoded, except `x5u`, and `x5c`, whose DER certificates use standard base64. Private members appear only in private keys.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**alg** | **str** | The algorithm that the key is used with, such as &#x60;RS256&#x60; or &#x60;ES256&#x60;. | [optional] 
**kid** | **str** | The key ID. A JWT names the key that signed it in its &#x60;kid&#x60; header, so that the verifier picks the right key from a key set, for example while keys rotate. | [optional] 
**kty** | **str** | The key type: &#x60;RSA&#x60;, &#x60;EC&#x60;, &#x60;OKP&#x60; for EdDSA, &#x60;AKP&#x60; for ML-DSA, or &#x60;oct&#x60; for symmetric keys. The value is case-sensitive. | 
**use** | **str** | What the key is for: &#x60;sig&#x60; to sign data and verify signatures, or &#x60;enc&#x60; to encrypt data. | [optional] 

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


