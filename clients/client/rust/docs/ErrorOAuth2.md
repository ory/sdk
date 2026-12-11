# ErrorOAuth2

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error** | Option<**String**> | Error  The error code, for example one of the codes defined in RFC 6749 Section 5.2. | [optional]
**error_debug** | Option<**String**> | Error Debug Information  Ory includes debug information in `error_description` when it is configured to share debug messages with clients, and does not return this field. | [optional]
**error_description** | Option<**String**> | Error Description  A human-readable description of the error, followed by a hint that helps identify its cause. | [optional]
**error_hint** | Option<**String**> | Error Hint  Helps the user identify the error cause. Ory includes the hint in `error_description` and does not return this field. | [optional]
**status_code** | Option<**i64**> | HTTP Status Code  Ory sends the status code as the HTTP response status and does not return this field. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


