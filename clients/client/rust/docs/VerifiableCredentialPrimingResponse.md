# VerifiableCredentialPrimingResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**c_nonce** | Option<**String**> | The nonce to include in the `nonce` claim of the proof JWT. | [optional]
**c_nonce_expires_in** | Option<**i64**> | The lifetime of the nonce in seconds. | [optional]
**error** | Option<**String**> |  | [optional]
**error_debug** | Option<**String**> |  | [optional]
**error_description** | Option<**String**> |  | [optional]
**error_hint** | Option<**String**> |  | [optional]
**format** | Option<**String**> | The format of the credential. The priming response uses `jwt_vc`; send `jwt_vc_json` in the credential request. | [optional]
**status_code** | Option<**i64**> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


