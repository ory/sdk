# VerifiableCredentialProof

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**jwt** | Option<**String**> | A JWT that carries the public key to bind the credential to in its `jwk` header, is signed with the matching private key, and has the `c_nonce` value that Ory issued in its `nonce` claim. | [optional]
**proof_type** | Option<**String**> | The type of the proof. Ory supports only `jwt`. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


