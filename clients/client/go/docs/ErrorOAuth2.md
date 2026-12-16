# ErrorOAuth2

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Error** | Pointer to **string** | The error code. The OAuth 2.0 and OpenID Connect endpoints return these codes:  - &#x60;invalid_request&#x60;: A parameter is missing, invalid, or repeated, or the grant type is unknown. - &#x60;invalid_client&#x60;: Client authentication failed, for example because the client is unknown or its secret is wrong. - &#x60;invalid_grant&#x60;: The authorization code, refresh token, device code, or assertion is invalid, expired, revoked, or was issued to another client. - &#x60;unauthorized_client&#x60;: The client is not allowed to use the grant type. - &#x60;invalid_scope&#x60;: The client is not allowed to request a scope. - &#x60;invalid_target&#x60;: A requested resource is not allowed. - &#x60;access_denied&#x60;: The end-user or a webhook denied the request. - &#x60;scope_not_granted&#x60;: The authorization does not include a scope that the request needs, such as &#x60;offline_access&#x60; for a refresh. - &#x60;authorization_pending&#x60; and &#x60;expired_token&#x60;: The end-user has not finished the device authorization yet, or the device code expired. - &#x60;request_unauthorized&#x60;: The access token or other credentials are missing or invalid, or a login, consent, or logout challenge expired. - &#x60;server_error&#x60; and &#x60;temporarily_unavailable&#x60;: Ory could not handle the request. Retry it later.  The client endpoints return &#x60;invalid_client_metadata&#x60; and &#x60;invalid_redirect_uri&#x60; for invalid client settings. Some admin API errors carry a short message instead of a code, such as &#x60;Not Found&#x60; or &#x60;Unable to locate the resource&#x60;. | [optional] 
**ErrorDebug** | Pointer to **string** | Ory includes debug information in &#x60;error_description&#x60; when it is configured to share debug messages with clients, and does not return this field. | [optional] 
**ErrorDescription** | Pointer to **string** | A human-readable description of the error. It can end with a hint about the cause. The wording can change, so don&#39;t parse it. | [optional] 
**ErrorHint** | Pointer to **string** | Ory includes the hint in &#x60;error_description&#x60; and does not return this field. | [optional] 
**StatusCode** | Pointer to **int64** | Ory sends the status code as the HTTP response status and does not return this field. | [optional] 

## Methods

### NewErrorOAuth2

`func NewErrorOAuth2() *ErrorOAuth2`

NewErrorOAuth2 instantiates a new ErrorOAuth2 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewErrorOAuth2WithDefaults

`func NewErrorOAuth2WithDefaults() *ErrorOAuth2`

NewErrorOAuth2WithDefaults instantiates a new ErrorOAuth2 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetError

`func (o *ErrorOAuth2) GetError() string`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *ErrorOAuth2) GetErrorOk() (*string, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *ErrorOAuth2) SetError(v string)`

SetError sets Error field to given value.

### HasError

`func (o *ErrorOAuth2) HasError() bool`

HasError returns a boolean if a field has been set.

### GetErrorDebug

`func (o *ErrorOAuth2) GetErrorDebug() string`

GetErrorDebug returns the ErrorDebug field if non-nil, zero value otherwise.

### GetErrorDebugOk

`func (o *ErrorOAuth2) GetErrorDebugOk() (*string, bool)`

GetErrorDebugOk returns a tuple with the ErrorDebug field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetErrorDebug

`func (o *ErrorOAuth2) SetErrorDebug(v string)`

SetErrorDebug sets ErrorDebug field to given value.

### HasErrorDebug

`func (o *ErrorOAuth2) HasErrorDebug() bool`

HasErrorDebug returns a boolean if a field has been set.

### GetErrorDescription

`func (o *ErrorOAuth2) GetErrorDescription() string`

GetErrorDescription returns the ErrorDescription field if non-nil, zero value otherwise.

### GetErrorDescriptionOk

`func (o *ErrorOAuth2) GetErrorDescriptionOk() (*string, bool)`

GetErrorDescriptionOk returns a tuple with the ErrorDescription field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetErrorDescription

`func (o *ErrorOAuth2) SetErrorDescription(v string)`

SetErrorDescription sets ErrorDescription field to given value.

### HasErrorDescription

`func (o *ErrorOAuth2) HasErrorDescription() bool`

HasErrorDescription returns a boolean if a field has been set.

### GetErrorHint

`func (o *ErrorOAuth2) GetErrorHint() string`

GetErrorHint returns the ErrorHint field if non-nil, zero value otherwise.

### GetErrorHintOk

`func (o *ErrorOAuth2) GetErrorHintOk() (*string, bool)`

GetErrorHintOk returns a tuple with the ErrorHint field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetErrorHint

`func (o *ErrorOAuth2) SetErrorHint(v string)`

SetErrorHint sets ErrorHint field to given value.

### HasErrorHint

`func (o *ErrorOAuth2) HasErrorHint() bool`

HasErrorHint returns a boolean if a field has been set.

### GetStatusCode

`func (o *ErrorOAuth2) GetStatusCode() int64`

GetStatusCode returns the StatusCode field if non-nil, zero value otherwise.

### GetStatusCodeOk

`func (o *ErrorOAuth2) GetStatusCodeOk() (*int64, bool)`

GetStatusCodeOk returns a tuple with the StatusCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatusCode

`func (o *ErrorOAuth2) SetStatusCode(v int64)`

SetStatusCode sets StatusCode field to given value.

### HasStatusCode

`func (o *ErrorOAuth2) HasStatusCode() bool`

HasStatusCode returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


