# # ErrorOAuth2

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error** | **string** | Error  The error code, for example one of the codes defined in RFC 6749 Section 5.2. | [optional]
**errorDebug** | **string** | Error Debug Information  Ory includes debug information in &#x60;error_description&#x60; when it is configured to share debug messages with clients, and does not return this field. | [optional]
**errorDescription** | **string** | Error Description  A human-readable description of the error, followed by a hint that helps identify its cause. | [optional]
**errorHint** | **string** | Error Hint  Helps the user identify the error cause. Ory includes the hint in &#x60;error_description&#x60; and does not return this field. | [optional]
**statusCode** | **int** | HTTP Status Code  Ory sends the status code as the HTTP response status and does not return this field. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
