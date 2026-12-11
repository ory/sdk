# # JsonWebKey

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**alg** | **string** | The \&quot;alg\&quot; (algorithm) parameter identifies the algorithm intended for use with the key, as registered in the IANA \&quot;JSON Web Signature and Encryption Algorithms\&quot; registry established by [JWA](https://datatracker.ietf.org/doc/html/rfc7518). |
**crv** | **string** | The curve of an EC key (&#x60;P-256&#x60;, &#x60;P-384&#x60;, or &#x60;P-521&#x60;) or of an OKP key (&#x60;Ed25519&#x60;). | [optional]
**d** | **string** | The private exponent of an RSA key, or the private key of an EC or OKP key, base64url-encoded. Present only in private keys. | [optional]
**dp** | **string** | The first factor CRT exponent of an RSA private key, base64url-encoded. | [optional]
**dq** | **string** | The second factor CRT exponent of an RSA private key, base64url-encoded. | [optional]
**e** | **string** | The exponent of an RSA public key, base64url-encoded. | [optional]
**k** | **string** | The secret of a symmetric (&#x60;oct&#x60;) key, base64url-encoded. | [optional]
**kid** | **string** | The \&quot;kid\&quot; (key ID) parameter is used to match a specific key.  This is used, for instance, to choose among a set of keys within a JWK Set during key rollover.  The structure of the \&quot;kid\&quot; value is unspecified.  When \&quot;kid\&quot; values are used within a JWK Set, different keys within the JWK Set SHOULD use distinct \&quot;kid\&quot; values.  (One example in which different keys might use the same \&quot;kid\&quot; value is if they have different \&quot;kty\&quot; (key type) values but are considered to be equivalent alternatives by the application using them.)  The \&quot;kid\&quot; value is a case-sensitive string. |
**kty** | **string** | The \&quot;kty\&quot; (key type) parameter identifies the cryptographic algorithm family used with the key: \&quot;RSA\&quot;, \&quot;EC\&quot;, \&quot;OKP\&quot; (EdDSA), or \&quot;oct\&quot; (symmetric keys), as registered in the IANA \&quot;JSON Web Key Types\&quot; registry established by [JWA](https://datatracker.ietf.org/doc/html/rfc7518). The value is case-sensitive. |
**n** | **string** | The modulus of an RSA public key, base64url-encoded. | [optional]
**p** | **string** | The first prime factor of an RSA private key, base64url-encoded. | [optional]
**q** | **string** | The second prime factor of an RSA private key, base64url-encoded. | [optional]
**qi** | **string** | The first CRT coefficient of an RSA private key, base64url-encoded. | [optional]
**use** | **string** | The \&quot;public key use\&quot; identifies the intended use of the public key. The \&quot;use\&quot; parameter is employed to indicate whether a public key is used for encrypting data or verifying the signature on data. Values are commonly \&quot;sig\&quot; (signature) or \&quot;enc\&quot; (encryption). |
**x** | **string** | The x coordinate of an EC public key, or the public key of an OKP key, base64url-encoded. | [optional]
**x5c** | **string[]** | The \&quot;x5c\&quot; (X.509 certificate chain) parameter contains a chain of one or more PKIX certificates [RFC5280].  The certificate chain is represented as a JSON array of certificate value strings.  Each string in the array is a base64-encoded (Section 4 of [RFC4648] -- not base64url-encoded) DER [ITU.X690.1994] PKIX certificate value. The PKIX certificate containing the key value MUST be the first certificate. | [optional]
**x5t** | **string** | The base64url-encoded SHA-1 thumbprint of the X.509 certificate of the key. | [optional]
**x5tS256** | **string** | The base64url-encoded SHA-256 thumbprint of the X.509 certificate of the key. | [optional]
**x5u** | **string** | The URL of the X.509 certificate chain of the key. | [optional]
**y** | **string** | The y coordinate of an EC public key, base64url-encoded. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
