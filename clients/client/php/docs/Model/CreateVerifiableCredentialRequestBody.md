# # CreateVerifiableCredentialRequestBody

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**format** | **string** | The format of the credential. Ory supports only &#x60;jwt_vc_json&#x60;. | [optional]
**proof** | [**\Ory\Client\Model\VerifiableCredentialProof**](VerifiableCredentialProof.md) |  | [optional]
**types** | **string[]** | The types of the credential. Ory ignores this value and issues credentials of the types &#x60;VerifiableCredential&#x60; and &#x60;UserInfoCredential&#x60;. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
