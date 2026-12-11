# RejectOAuth2Request

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error** | Option<**String**> | The error code that the OAuth 2.0 client receives. Use an OAuth 2.0 or OpenID Connect error code, for example `access_denied`, `login_required`, `consent_required`, or `interaction_required`.  If empty, Ory uses `login request denied` when rejecting a login request and `consent request denied` when rejecting a consent request. These defaults aren't standard OAuth 2.0 error codes, so set `error`, for example to `access_denied`, to let clients handle the denial. | [optional]
**error_debug** | Option<**String**> | Technical details for developers. Ory adds them to the `error_description` sent to the client only if `oauth2.expose_internal_errors` is enabled. In Ory Network, that is the case unless the project uses strict security mode. Don't include sensitive information. | [optional]
**error_description** | Option<**String**> | Description of the error in a human readable format. | [optional]
**error_hint** | Option<**String**> | A hint that helps resolve the error. Ory appends it to the `error_description` sent to the client. | [optional]
**status_code** | Option<**i64**> | Represents the HTTP status code of the error (e.g. 401 or 403)  Defaults to 400. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


