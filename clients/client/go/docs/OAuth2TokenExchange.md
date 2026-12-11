# OAuth2TokenExchange

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AccessToken** | Pointer to **string** | The access token issued by the authorization server. | [optional] 
**CNonceDraft00** | Pointer to **string** | A nonce for the proof JWT of a verifiable credential request. Present when the &#x60;openid&#x60; and &#x60;userinfo_credential_draft_00&#x60; scopes were granted for an authenticated end-user, which grants such as &#x60;client_credentials&#x60; don&#39;t have. | [optional] 
**CNonceExpiresInDraft00** | Pointer to **int64** | The lifetime of &#x60;c_nonce_draft_00&#x60; in seconds. Present together with &#x60;c_nonce_draft_00&#x60;. | [optional] 
**ExpiresIn** | Pointer to **int64** | The lifetime in seconds of the access token. For example, the value \&quot;3600\&quot; denotes that the access token will expire in one hour from the time the response was generated. | [optional] 
**IdToken** | Pointer to **string** | The ID token. Present for the &#x60;authorization_code&#x60;, &#x60;refresh_token&#x60;, and &#x60;urn:ietf:params:oauth:grant-type:device_code&#x60; grants when the &#x60;openid&#x60; scope was granted. | [optional] 
**RefreshToken** | Pointer to **string** | The refresh token, which can be used to obtain new access tokens. Present when the &#x60;offline_access&#x60; or &#x60;offline&#x60; scope was granted and the client may use the &#x60;refresh_token&#x60; grant type. | [optional] 
**Scope** | Pointer to **string** | The space-delimited scopes granted to the access token. | [optional] 
**TokenType** | Pointer to **string** | The type of the access token: &#x60;bearer&#x60;, or &#x60;DPoP&#x60; for an access token that is bound to a DPoP key. Compare the value case-insensitively. | [optional] 

## Methods

### NewOAuth2TokenExchange

`func NewOAuth2TokenExchange() *OAuth2TokenExchange`

NewOAuth2TokenExchange instantiates a new OAuth2TokenExchange object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewOAuth2TokenExchangeWithDefaults

`func NewOAuth2TokenExchangeWithDefaults() *OAuth2TokenExchange`

NewOAuth2TokenExchangeWithDefaults instantiates a new OAuth2TokenExchange object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAccessToken

`func (o *OAuth2TokenExchange) GetAccessToken() string`

GetAccessToken returns the AccessToken field if non-nil, zero value otherwise.

### GetAccessTokenOk

`func (o *OAuth2TokenExchange) GetAccessTokenOk() (*string, bool)`

GetAccessTokenOk returns a tuple with the AccessToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccessToken

`func (o *OAuth2TokenExchange) SetAccessToken(v string)`

SetAccessToken sets AccessToken field to given value.

### HasAccessToken

`func (o *OAuth2TokenExchange) HasAccessToken() bool`

HasAccessToken returns a boolean if a field has been set.

### GetCNonceDraft00

`func (o *OAuth2TokenExchange) GetCNonceDraft00() string`

GetCNonceDraft00 returns the CNonceDraft00 field if non-nil, zero value otherwise.

### GetCNonceDraft00Ok

`func (o *OAuth2TokenExchange) GetCNonceDraft00Ok() (*string, bool)`

GetCNonceDraft00Ok returns a tuple with the CNonceDraft00 field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCNonceDraft00

`func (o *OAuth2TokenExchange) SetCNonceDraft00(v string)`

SetCNonceDraft00 sets CNonceDraft00 field to given value.

### HasCNonceDraft00

`func (o *OAuth2TokenExchange) HasCNonceDraft00() bool`

HasCNonceDraft00 returns a boolean if a field has been set.

### GetCNonceExpiresInDraft00

`func (o *OAuth2TokenExchange) GetCNonceExpiresInDraft00() int64`

GetCNonceExpiresInDraft00 returns the CNonceExpiresInDraft00 field if non-nil, zero value otherwise.

### GetCNonceExpiresInDraft00Ok

`func (o *OAuth2TokenExchange) GetCNonceExpiresInDraft00Ok() (*int64, bool)`

GetCNonceExpiresInDraft00Ok returns a tuple with the CNonceExpiresInDraft00 field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCNonceExpiresInDraft00

`func (o *OAuth2TokenExchange) SetCNonceExpiresInDraft00(v int64)`

SetCNonceExpiresInDraft00 sets CNonceExpiresInDraft00 field to given value.

### HasCNonceExpiresInDraft00

`func (o *OAuth2TokenExchange) HasCNonceExpiresInDraft00() bool`

HasCNonceExpiresInDraft00 returns a boolean if a field has been set.

### GetExpiresIn

`func (o *OAuth2TokenExchange) GetExpiresIn() int64`

GetExpiresIn returns the ExpiresIn field if non-nil, zero value otherwise.

### GetExpiresInOk

`func (o *OAuth2TokenExchange) GetExpiresInOk() (*int64, bool)`

GetExpiresInOk returns a tuple with the ExpiresIn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpiresIn

`func (o *OAuth2TokenExchange) SetExpiresIn(v int64)`

SetExpiresIn sets ExpiresIn field to given value.

### HasExpiresIn

`func (o *OAuth2TokenExchange) HasExpiresIn() bool`

HasExpiresIn returns a boolean if a field has been set.

### GetIdToken

`func (o *OAuth2TokenExchange) GetIdToken() string`

GetIdToken returns the IdToken field if non-nil, zero value otherwise.

### GetIdTokenOk

`func (o *OAuth2TokenExchange) GetIdTokenOk() (*string, bool)`

GetIdTokenOk returns a tuple with the IdToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdToken

`func (o *OAuth2TokenExchange) SetIdToken(v string)`

SetIdToken sets IdToken field to given value.

### HasIdToken

`func (o *OAuth2TokenExchange) HasIdToken() bool`

HasIdToken returns a boolean if a field has been set.

### GetRefreshToken

`func (o *OAuth2TokenExchange) GetRefreshToken() string`

GetRefreshToken returns the RefreshToken field if non-nil, zero value otherwise.

### GetRefreshTokenOk

`func (o *OAuth2TokenExchange) GetRefreshTokenOk() (*string, bool)`

GetRefreshTokenOk returns a tuple with the RefreshToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRefreshToken

`func (o *OAuth2TokenExchange) SetRefreshToken(v string)`

SetRefreshToken sets RefreshToken field to given value.

### HasRefreshToken

`func (o *OAuth2TokenExchange) HasRefreshToken() bool`

HasRefreshToken returns a boolean if a field has been set.

### GetScope

`func (o *OAuth2TokenExchange) GetScope() string`

GetScope returns the Scope field if non-nil, zero value otherwise.

### GetScopeOk

`func (o *OAuth2TokenExchange) GetScopeOk() (*string, bool)`

GetScopeOk returns a tuple with the Scope field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScope

`func (o *OAuth2TokenExchange) SetScope(v string)`

SetScope sets Scope field to given value.

### HasScope

`func (o *OAuth2TokenExchange) HasScope() bool`

HasScope returns a boolean if a field has been set.

### GetTokenType

`func (o *OAuth2TokenExchange) GetTokenType() string`

GetTokenType returns the TokenType field if non-nil, zero value otherwise.

### GetTokenTypeOk

`func (o *OAuth2TokenExchange) GetTokenTypeOk() (*string, bool)`

GetTokenTypeOk returns a tuple with the TokenType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTokenType

`func (o *OAuth2TokenExchange) SetTokenType(v string)`

SetTokenType sets TokenType field to given value.

### HasTokenType

`func (o *OAuth2TokenExchange) HasTokenType() bool`

HasTokenType returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


