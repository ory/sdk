# JsonWebKey

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**alg** | **String** | The \"alg\" (algorithm) parameter identifies the algorithm intended for use with the key, as registered in the IANA \"JSON Web Signature and Encryption Algorithms\" registry established by [JWA](https://datatracker.ietf.org/doc/html/rfc7518). | 
**crv** | Option<**String**> | The curve of an EC key (`P-256`, `P-384`, or `P-521`) or of an OKP key (`Ed25519`). | [optional]
**d** | Option<**String**> | The private exponent of an RSA key, or the private key of an EC or OKP key, base64url-encoded. Present only in private keys. | [optional]
**dp** | Option<**String**> | The first factor CRT exponent of an RSA private key, base64url-encoded. | [optional]
**dq** | Option<**String**> | The second factor CRT exponent of an RSA private key, base64url-encoded. | [optional]
**e** | Option<**String**> | The exponent of an RSA public key, base64url-encoded. | [optional]
**k** | Option<**String**> | The secret of a symmetric (`oct`) key, base64url-encoded. | [optional]
**kid** | **String** | The \"kid\" (key ID) parameter is used to match a specific key.  This is used, for instance, to choose among a set of keys within a JWK Set during key rollover.  The structure of the \"kid\" value is unspecified.  When \"kid\" values are used within a JWK Set, different keys within the JWK Set SHOULD use distinct \"kid\" values.  (One example in which different keys might use the same \"kid\" value is if they have different \"kty\" (key type) values but are considered to be equivalent alternatives by the application using them.)  The \"kid\" value is a case-sensitive string. | 
**kty** | **String** | The \"kty\" (key type) parameter identifies the cryptographic algorithm family used with the key: \"RSA\", \"EC\", \"OKP\" (EdDSA), or \"oct\" (symmetric keys), as registered in the IANA \"JSON Web Key Types\" registry established by [JWA](https://datatracker.ietf.org/doc/html/rfc7518). The value is case-sensitive. | 
**n** | Option<**String**> | The modulus of an RSA public key, base64url-encoded. | [optional]
**p** | Option<**String**> | The first prime factor of an RSA private key, base64url-encoded. | [optional]
**q** | Option<**String**> | The second prime factor of an RSA private key, base64url-encoded. | [optional]
**qi** | Option<**String**> | The first CRT coefficient of an RSA private key, base64url-encoded. | [optional]
**r#use** | **String** | The \"public key use\" identifies the intended use of the public key. The \"use\" parameter is employed to indicate whether a public key is used for encrypting data or verifying the signature on data. Values are commonly \"sig\" (signature) or \"enc\" (encryption). | 
**x** | Option<**String**> | The x coordinate of an EC public key, or the public key of an OKP key, base64url-encoded. | [optional]
**x5c** | Option<**Vec<String>**> | The \"x5c\" (X.509 certificate chain) parameter contains a chain of one or more PKIX certificates [RFC5280].  The certificate chain is represented as a JSON array of certificate value strings.  Each string in the array is a base64-encoded (Section 4 of [RFC4648] -- not base64url-encoded) DER [ITU.X690.1994] PKIX certificate value. The PKIX certificate containing the key value MUST be the first certificate. | [optional]
**x5t** | Option<**String**> | The base64url-encoded SHA-1 thumbprint of the X.509 certificate of the key. | [optional]
**x5t_hash_s256** | Option<**String**> | The base64url-encoded SHA-256 thumbprint of the X.509 certificate of the key. | [optional]
**x5u** | Option<**String**> | The URL of the X.509 certificate chain of the key. | [optional]
**y** | Option<**String**> | The y coordinate of an EC public key, base64url-encoded. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


