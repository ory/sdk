
# JsonWebKey

A JSON Web Key (RFC 7517). Besides the members below, a key carries members for its key material, which depend on its key type:  | Member | Key type | Description | |---|---|---| | `crv` | `EC`, `OKP` | The curve: `P-256`, `P-384`, or `P-521` for `EC`, and `Ed25519` for `OKP`. | | `x` | `EC`, `OKP` | The x coordinate of an EC public key, or the public key of an OKP key. | | `y` | `EC` | The y coordinate of an EC public key. | | `n`, `e` | `RSA` | The modulus and the exponent of an RSA public key. | | `d` | `RSA`, `EC`, `OKP` | The private exponent of an RSA key, or the private key of an EC or OKP key. | | `p`, `q` | `RSA` | The prime factors of an RSA private key. | | `dp`, `dq`, `qi` | `RSA` | The CRT exponents and the CRT coefficient of an RSA private key. | | `k` | `oct` | The secret of a symmetric key. | | `pub` | `AKP` | The public key of an ML-DSA key (RFC 9964). | | `priv` | `AKP` | The private seed of an ML-DSA key (RFC 9964). | | `x5c` | Any | The X.509 certificate chain of the key. The first certificate contains the key. | | `x5u` | Any | The URL of the X.509 certificate chain of the key. | | `x5t`, `x5t#S256` | Any | The SHA-1 and the SHA-256 thumbprint of the X.509 certificate of the key. |  The values are base64url-encoded, except `x5u`, and `x5c`, whose DER certificates use standard base64. Private members appear only in private keys.

## Properties

Name | Type
------------ | -------------
`alg` | string
`kid` | string
`kty` | string
`use` | string

## Example

```typescript
import type { JsonWebKey } from '@ory/client-fetch'

// TODO: Update the object below with actual values
const example = {
  "alg": RS256,
  "kid": b2b6c3f1-6e0a-4c4f-8a43-1f8c2d9e7a15,
  "kty": RSA,
  "use": sig,
} satisfies JsonWebKey

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as JsonWebKey
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


