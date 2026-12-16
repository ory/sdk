# ErrorOAuth2

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error** | Option<**String**> | The error code. The OAuth 2.0 and OpenID Connect endpoints return these codes:  - `invalid_request`: A parameter is missing, invalid, or repeated, or the grant type is unknown. - `invalid_client`: Client authentication failed, for example because the client is unknown or its secret is wrong. - `invalid_grant`: The authorization code, refresh token, device code, or assertion is invalid, expired, revoked, or was issued to another client. - `unauthorized_client`: The client is not allowed to use the grant type. - `invalid_scope`: The client is not allowed to request a scope. - `invalid_target`: A requested resource is not allowed. - `access_denied`: The end-user or a webhook denied the request. - `scope_not_granted`: The authorization does not include a scope that the request needs, such as `offline_access` for a refresh. - `authorization_pending` and `expired_token`: The end-user has not finished the device authorization yet, or the device code expired. - `request_unauthorized`: The access token or other credentials are missing or invalid, or a login, consent, or logout challenge expired. - `server_error` and `temporarily_unavailable`: Ory could not handle the request. Retry it later.  The client endpoints return `invalid_client_metadata` and `invalid_redirect_uri` for invalid client settings. Some admin API errors carry a short message instead of a code, such as `Not Found` or `Unable to locate the resource`. | [optional]
**error_debug** | Option<**String**> | Ory includes debug information in `error_description` when it is configured to share debug messages with clients, and does not return this field. | [optional]
**error_description** | Option<**String**> | A human-readable description of the error. It can end with a hint about the cause. The wording can change, so don't parse it. | [optional]
**error_hint** | Option<**String**> | Ory includes the hint in `error_description` and does not return this field. | [optional]
**status_code** | Option<**i64**> | Ory sends the status code as the HTTP response status and does not return this field. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


