# OAuth2ConsentRequestOpenIDConnectContext

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AcrValues** | Pointer to **[]string** | The Authentication Context Class Reference values requested in the OAuth 2.0 authorization request. OpenID Connect defines this parameter to express which level of authentication, such as two-factor authentication, is required.  OpenID Connect defines it as follows: &gt; Requested Authentication Context Class Reference values. Space-separated string that specifies the acr values that the Authorization Server is being requested to use for processing this Authentication Request, with the values appearing in order of preference. The Authentication Context Class satisfied by the authentication performed is returned as the acr Claim Value, as specified in OpenID Connect Core 1.0, Section 2. The acr Claim is requested as a Voluntary Claim by this parameter. | [optional] 
**Display** | Pointer to **string** | How the client asks to display the login and consent screens: &#x60;page&#x60; for a full page, the default, &#x60;popup&#x60; for a popup window, &#x60;touch&#x60; for a touch screen, or &#x60;wap&#x60; for a feature phone. Your app can also detect the device itself. | [optional] 
**IdTokenHintClaims** | Pointer to **map[string]interface{}** | The claims of the ID token that the client sent in the &#x60;id_token_hint&#x60; parameter as a hint about the End-User&#39;s current or past authenticated session with the client. | [optional] 
**LoginHint** | Pointer to **string** | A hint about the end-user&#39;s login identifier, such as an email address or phone number, from the &#x60;login_hint&#x60; parameter of the authorization request. Use it to prefill the login form. | [optional] 
**UiLocales** | Pointer to **[]string** | The end-user&#39;s preferred languages for the login and consent screens, from the &#x60;ui_locales&#x60; parameter of the authorization request, as BCP 47 language tags in order of preference. Use the first language that your app supports, and fall back to your default language if it supports none of them. | [optional] 

## Methods

### NewOAuth2ConsentRequestOpenIDConnectContext

`func NewOAuth2ConsentRequestOpenIDConnectContext() *OAuth2ConsentRequestOpenIDConnectContext`

NewOAuth2ConsentRequestOpenIDConnectContext instantiates a new OAuth2ConsentRequestOpenIDConnectContext object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewOAuth2ConsentRequestOpenIDConnectContextWithDefaults

`func NewOAuth2ConsentRequestOpenIDConnectContextWithDefaults() *OAuth2ConsentRequestOpenIDConnectContext`

NewOAuth2ConsentRequestOpenIDConnectContextWithDefaults instantiates a new OAuth2ConsentRequestOpenIDConnectContext object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAcrValues

`func (o *OAuth2ConsentRequestOpenIDConnectContext) GetAcrValues() []string`

GetAcrValues returns the AcrValues field if non-nil, zero value otherwise.

### GetAcrValuesOk

`func (o *OAuth2ConsentRequestOpenIDConnectContext) GetAcrValuesOk() (*[]string, bool)`

GetAcrValuesOk returns a tuple with the AcrValues field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAcrValues

`func (o *OAuth2ConsentRequestOpenIDConnectContext) SetAcrValues(v []string)`

SetAcrValues sets AcrValues field to given value.

### HasAcrValues

`func (o *OAuth2ConsentRequestOpenIDConnectContext) HasAcrValues() bool`

HasAcrValues returns a boolean if a field has been set.

### GetDisplay

`func (o *OAuth2ConsentRequestOpenIDConnectContext) GetDisplay() string`

GetDisplay returns the Display field if non-nil, zero value otherwise.

### GetDisplayOk

`func (o *OAuth2ConsentRequestOpenIDConnectContext) GetDisplayOk() (*string, bool)`

GetDisplayOk returns a tuple with the Display field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplay

`func (o *OAuth2ConsentRequestOpenIDConnectContext) SetDisplay(v string)`

SetDisplay sets Display field to given value.

### HasDisplay

`func (o *OAuth2ConsentRequestOpenIDConnectContext) HasDisplay() bool`

HasDisplay returns a boolean if a field has been set.

### GetIdTokenHintClaims

`func (o *OAuth2ConsentRequestOpenIDConnectContext) GetIdTokenHintClaims() map[string]interface{}`

GetIdTokenHintClaims returns the IdTokenHintClaims field if non-nil, zero value otherwise.

### GetIdTokenHintClaimsOk

`func (o *OAuth2ConsentRequestOpenIDConnectContext) GetIdTokenHintClaimsOk() (*map[string]interface{}, bool)`

GetIdTokenHintClaimsOk returns a tuple with the IdTokenHintClaims field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdTokenHintClaims

`func (o *OAuth2ConsentRequestOpenIDConnectContext) SetIdTokenHintClaims(v map[string]interface{})`

SetIdTokenHintClaims sets IdTokenHintClaims field to given value.

### HasIdTokenHintClaims

`func (o *OAuth2ConsentRequestOpenIDConnectContext) HasIdTokenHintClaims() bool`

HasIdTokenHintClaims returns a boolean if a field has been set.

### GetLoginHint

`func (o *OAuth2ConsentRequestOpenIDConnectContext) GetLoginHint() string`

GetLoginHint returns the LoginHint field if non-nil, zero value otherwise.

### GetLoginHintOk

`func (o *OAuth2ConsentRequestOpenIDConnectContext) GetLoginHintOk() (*string, bool)`

GetLoginHintOk returns a tuple with the LoginHint field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLoginHint

`func (o *OAuth2ConsentRequestOpenIDConnectContext) SetLoginHint(v string)`

SetLoginHint sets LoginHint field to given value.

### HasLoginHint

`func (o *OAuth2ConsentRequestOpenIDConnectContext) HasLoginHint() bool`

HasLoginHint returns a boolean if a field has been set.

### GetUiLocales

`func (o *OAuth2ConsentRequestOpenIDConnectContext) GetUiLocales() []string`

GetUiLocales returns the UiLocales field if non-nil, zero value otherwise.

### GetUiLocalesOk

`func (o *OAuth2ConsentRequestOpenIDConnectContext) GetUiLocalesOk() (*[]string, bool)`

GetUiLocalesOk returns a tuple with the UiLocales field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUiLocales

`func (o *OAuth2ConsentRequestOpenIDConnectContext) SetUiLocales(v []string)`

SetUiLocales sets UiLocales field to given value.

### HasUiLocales

`func (o *OAuth2ConsentRequestOpenIDConnectContext) HasUiLocales() bool`

HasUiLocales returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


