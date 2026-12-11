# # VerifiableCredentialPrimingResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cNonce** | **string** | The nonce to include in the &#x60;nonce&#x60; claim of the proof JWT. | [optional]
**cNonceExpiresIn** | **int** | The lifetime of the nonce in seconds. | [optional]
**error** | **string** |  | [optional]
**errorDebug** | **string** |  | [optional]
**errorDescription** | **string** |  | [optional]
**errorHint** | **string** |  | [optional]
**format** | **string** | The format of the credential. The priming response uses &#x60;jwt_vc&#x60;; send &#x60;jwt_vc_json&#x60; in the credential request. | [optional]
**statusCode** | **int** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
