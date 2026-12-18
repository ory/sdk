# CreateJsonWebKeySet

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**alg** | **String** | The algorithm of the key to generate: `RS256`, `RS384`, `RS512` (4096-bit RSA), `PS256`, `PS384`, `PS512` (2048-bit RSA), `ES256` (P-256), `ES384` (P-384), `ES512` (P-521), `EdDSA` (Ed25519), `ML-DSA-44`, `ML-DSA-65`, or `ML-DSA-87`. A Hardware Security Module (HSM) supports only `RS256`, `ES256`, and `ES512`. A build with the FIPS 140-3 Go Cryptographic Module v1.0.0 does not support ML-DSA. | 
**kid** | **String** | The key ID of the generated key. If empty, Ory Hydra uses a random UUID. | 
**r#use** | **String** | The \"use\" (public key use) parameter of the generated key. Ory Hydra generates key pairs for the signature algorithms listed in `alg` only, so use `sig`, the default. Ory Hydra stores the value as given. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


