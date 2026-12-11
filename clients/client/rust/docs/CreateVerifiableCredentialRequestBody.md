# CreateVerifiableCredentialRequestBody

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**format** | Option<**String**> | The format of the credential. Ory supports only `jwt_vc_json`. | [optional]
**proof** | Option<[**models::VerifiableCredentialProof**](VerifiableCredentialProof.md)> |  | [optional]
**types** | Option<**Vec<String>**> | The types of the credential. Ory ignores this value and issues credentials of the types `VerifiableCredential` and `UserInfoCredential`. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


