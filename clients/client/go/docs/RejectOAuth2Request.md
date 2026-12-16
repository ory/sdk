# RejectOAuth2Request

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Error** | Pointer to **string** | The error code that the OAuth 2.0 client receives. Use an OAuth 2.0 or OpenID Connect error code, for example &#x60;access_denied&#x60;, &#x60;login_required&#x60;, &#x60;consent_required&#x60;, or &#x60;interaction_required&#x60;.  If empty, Ory uses &#x60;login request denied&#x60; when rejecting a login request and &#x60;consent request denied&#x60; when rejecting a consent request. These defaults aren&#39;t standard OAuth 2.0 error codes, so set &#x60;error&#x60;, for example to &#x60;access_denied&#x60;, to let clients handle the denial. | [optional] 
**ErrorDebug** | Pointer to **string** | Technical details for developers. Ory adds them to the &#x60;error_description&#x60; sent to the client only if &#x60;oauth2.expose_internal_errors&#x60; is enabled. In Ory Network, that is the case unless the project uses strict security mode. Don&#39;t include sensitive information. | [optional] 
**ErrorDescription** | Pointer to **string** | Description of the error in a human readable format. | [optional] 
**ErrorHint** | Pointer to **string** | A hint that helps resolve the error. Ory appends it to the &#x60;error_description&#x60; sent to the client. | [optional] 
**StatusCode** | Pointer to **int64** | The HTTP status code of the error, such as &#x60;401&#x60; or &#x60;403&#x60;. Defaults to &#x60;400&#x60;. | [optional] 

## Methods

### NewRejectOAuth2Request

`func NewRejectOAuth2Request() *RejectOAuth2Request`

NewRejectOAuth2Request instantiates a new RejectOAuth2Request object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewRejectOAuth2RequestWithDefaults

`func NewRejectOAuth2RequestWithDefaults() *RejectOAuth2Request`

NewRejectOAuth2RequestWithDefaults instantiates a new RejectOAuth2Request object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetError

`func (o *RejectOAuth2Request) GetError() string`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *RejectOAuth2Request) GetErrorOk() (*string, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *RejectOAuth2Request) SetError(v string)`

SetError sets Error field to given value.

### HasError

`func (o *RejectOAuth2Request) HasError() bool`

HasError returns a boolean if a field has been set.

### GetErrorDebug

`func (o *RejectOAuth2Request) GetErrorDebug() string`

GetErrorDebug returns the ErrorDebug field if non-nil, zero value otherwise.

### GetErrorDebugOk

`func (o *RejectOAuth2Request) GetErrorDebugOk() (*string, bool)`

GetErrorDebugOk returns a tuple with the ErrorDebug field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetErrorDebug

`func (o *RejectOAuth2Request) SetErrorDebug(v string)`

SetErrorDebug sets ErrorDebug field to given value.

### HasErrorDebug

`func (o *RejectOAuth2Request) HasErrorDebug() bool`

HasErrorDebug returns a boolean if a field has been set.

### GetErrorDescription

`func (o *RejectOAuth2Request) GetErrorDescription() string`

GetErrorDescription returns the ErrorDescription field if non-nil, zero value otherwise.

### GetErrorDescriptionOk

`func (o *RejectOAuth2Request) GetErrorDescriptionOk() (*string, bool)`

GetErrorDescriptionOk returns a tuple with the ErrorDescription field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetErrorDescription

`func (o *RejectOAuth2Request) SetErrorDescription(v string)`

SetErrorDescription sets ErrorDescription field to given value.

### HasErrorDescription

`func (o *RejectOAuth2Request) HasErrorDescription() bool`

HasErrorDescription returns a boolean if a field has been set.

### GetErrorHint

`func (o *RejectOAuth2Request) GetErrorHint() string`

GetErrorHint returns the ErrorHint field if non-nil, zero value otherwise.

### GetErrorHintOk

`func (o *RejectOAuth2Request) GetErrorHintOk() (*string, bool)`

GetErrorHintOk returns a tuple with the ErrorHint field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetErrorHint

`func (o *RejectOAuth2Request) SetErrorHint(v string)`

SetErrorHint sets ErrorHint field to given value.

### HasErrorHint

`func (o *RejectOAuth2Request) HasErrorHint() bool`

HasErrorHint returns a boolean if a field has been set.

### GetStatusCode

`func (o *RejectOAuth2Request) GetStatusCode() int64`

GetStatusCode returns the StatusCode field if non-nil, zero value otherwise.

### GetStatusCodeOk

`func (o *RejectOAuth2Request) GetStatusCodeOk() (*int64, bool)`

GetStatusCodeOk returns a tuple with the StatusCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatusCode

`func (o *RejectOAuth2Request) SetStatusCode(v int64)`

SetStatusCode sets StatusCode field to given value.

### HasStatusCode

`func (o *RejectOAuth2Request) HasStatusCode() bool`

HasStatusCode returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


