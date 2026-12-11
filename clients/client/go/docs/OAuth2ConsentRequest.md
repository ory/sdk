# OAuth2ConsentRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Acr** | Pointer to **string** | The Authentication Context Class Reference value that the login app set when it accepted the login request. | [optional] 
**Amr** | Pointer to **[]string** | The Authentication Methods References values that the login app set when it accepted the login request. | [optional] 
**Challenge** | **string** | The consent challenge. Use it to get, accept, or reject the consent request. | 
**Client** | Pointer to [**OAuth2Client**](OAuth2Client.md) |  | [optional] 
**ConsentRequestId** | Pointer to **string** | The ID of the consent request. | [optional] 
**Context** | Pointer to **map[string]interface{}** |  | [optional] 
**LoginChallenge** | Pointer to **string** | The internal ID of the authorization flow that this consent request belongs to. It differs from the &#x60;login_challenge&#x60; that the login UI received. To relate a login request and a consent request, use &#x60;login_session_id&#x60; or data that you pass in &#x60;context&#x60; when you accept the login request. | [optional] 
**LoginSessionId** | Pointer to **string** | The login session ID. It stays the same while the browser reuses a remembered login session, and is a new random value otherwise. Ory uses it as the &#x60;sid&#x60; claim of the ID token and in OpenID Connect front-channel and back-channel logout. Use it to associate consecutive login requests of the same end-user. | [optional] 
**OidcContext** | Pointer to [**OAuth2ConsentRequestOpenIDConnectContext**](OAuth2ConsentRequestOpenIDConnectContext.md) |  | [optional] 
**RequestUrl** | Pointer to **string** | The original OAuth 2.0 authorization URL that the OAuth 2.0 client requested to start the authorization code or implicit flow. You typically don&#39;t need it, but it&#39;s useful to read additional request parameters. | [optional] 
**RequestedAccessTokenAudience** | Pointer to **[]string** | The access token audiences that the OAuth 2.0 client requested. | [optional] 
**RequestedResources** | Pointer to **[]string** | The RFC 8707 resource indicators that the OAuth 2.0 client requested. Approve a resource by including its exact URI in &#x60;grant_access_token_audience&#x60;. | [optional] 
**RequestedScope** | Pointer to **[]string** | The OAuth 2.0 scopes that the OAuth 2.0 client requested. | [optional] 
**Skip** | Pointer to **bool** | True if a remembered consent covers all requested scopes, audiences, and resources. In that case, don&#39;t ask the end-user again, but still accept or reject the consent request. | [optional] 
**Subject** | Pointer to **string** | The user ID of the end-user that authenticated, who now grants or denies the scopes that the OAuth 2.0 client requested. | [optional] 

## Methods

### NewOAuth2ConsentRequest

`func NewOAuth2ConsentRequest(challenge string, ) *OAuth2ConsentRequest`

NewOAuth2ConsentRequest instantiates a new OAuth2ConsentRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewOAuth2ConsentRequestWithDefaults

`func NewOAuth2ConsentRequestWithDefaults() *OAuth2ConsentRequest`

NewOAuth2ConsentRequestWithDefaults instantiates a new OAuth2ConsentRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAcr

`func (o *OAuth2ConsentRequest) GetAcr() string`

GetAcr returns the Acr field if non-nil, zero value otherwise.

### GetAcrOk

`func (o *OAuth2ConsentRequest) GetAcrOk() (*string, bool)`

GetAcrOk returns a tuple with the Acr field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAcr

`func (o *OAuth2ConsentRequest) SetAcr(v string)`

SetAcr sets Acr field to given value.

### HasAcr

`func (o *OAuth2ConsentRequest) HasAcr() bool`

HasAcr returns a boolean if a field has been set.

### GetAmr

`func (o *OAuth2ConsentRequest) GetAmr() []string`

GetAmr returns the Amr field if non-nil, zero value otherwise.

### GetAmrOk

`func (o *OAuth2ConsentRequest) GetAmrOk() (*[]string, bool)`

GetAmrOk returns a tuple with the Amr field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAmr

`func (o *OAuth2ConsentRequest) SetAmr(v []string)`

SetAmr sets Amr field to given value.

### HasAmr

`func (o *OAuth2ConsentRequest) HasAmr() bool`

HasAmr returns a boolean if a field has been set.

### GetChallenge

`func (o *OAuth2ConsentRequest) GetChallenge() string`

GetChallenge returns the Challenge field if non-nil, zero value otherwise.

### GetChallengeOk

`func (o *OAuth2ConsentRequest) GetChallengeOk() (*string, bool)`

GetChallengeOk returns a tuple with the Challenge field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChallenge

`func (o *OAuth2ConsentRequest) SetChallenge(v string)`

SetChallenge sets Challenge field to given value.


### GetClient

`func (o *OAuth2ConsentRequest) GetClient() OAuth2Client`

GetClient returns the Client field if non-nil, zero value otherwise.

### GetClientOk

`func (o *OAuth2ConsentRequest) GetClientOk() (*OAuth2Client, bool)`

GetClientOk returns a tuple with the Client field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClient

`func (o *OAuth2ConsentRequest) SetClient(v OAuth2Client)`

SetClient sets Client field to given value.

### HasClient

`func (o *OAuth2ConsentRequest) HasClient() bool`

HasClient returns a boolean if a field has been set.

### GetConsentRequestId

`func (o *OAuth2ConsentRequest) GetConsentRequestId() string`

GetConsentRequestId returns the ConsentRequestId field if non-nil, zero value otherwise.

### GetConsentRequestIdOk

`func (o *OAuth2ConsentRequest) GetConsentRequestIdOk() (*string, bool)`

GetConsentRequestIdOk returns a tuple with the ConsentRequestId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConsentRequestId

`func (o *OAuth2ConsentRequest) SetConsentRequestId(v string)`

SetConsentRequestId sets ConsentRequestId field to given value.

### HasConsentRequestId

`func (o *OAuth2ConsentRequest) HasConsentRequestId() bool`

HasConsentRequestId returns a boolean if a field has been set.

### GetContext

`func (o *OAuth2ConsentRequest) GetContext() map[string]interface{}`

GetContext returns the Context field if non-nil, zero value otherwise.

### GetContextOk

`func (o *OAuth2ConsentRequest) GetContextOk() (*map[string]interface{}, bool)`

GetContextOk returns a tuple with the Context field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContext

`func (o *OAuth2ConsentRequest) SetContext(v map[string]interface{})`

SetContext sets Context field to given value.

### HasContext

`func (o *OAuth2ConsentRequest) HasContext() bool`

HasContext returns a boolean if a field has been set.

### GetLoginChallenge

`func (o *OAuth2ConsentRequest) GetLoginChallenge() string`

GetLoginChallenge returns the LoginChallenge field if non-nil, zero value otherwise.

### GetLoginChallengeOk

`func (o *OAuth2ConsentRequest) GetLoginChallengeOk() (*string, bool)`

GetLoginChallengeOk returns a tuple with the LoginChallenge field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLoginChallenge

`func (o *OAuth2ConsentRequest) SetLoginChallenge(v string)`

SetLoginChallenge sets LoginChallenge field to given value.

### HasLoginChallenge

`func (o *OAuth2ConsentRequest) HasLoginChallenge() bool`

HasLoginChallenge returns a boolean if a field has been set.

### GetLoginSessionId

`func (o *OAuth2ConsentRequest) GetLoginSessionId() string`

GetLoginSessionId returns the LoginSessionId field if non-nil, zero value otherwise.

### GetLoginSessionIdOk

`func (o *OAuth2ConsentRequest) GetLoginSessionIdOk() (*string, bool)`

GetLoginSessionIdOk returns a tuple with the LoginSessionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLoginSessionId

`func (o *OAuth2ConsentRequest) SetLoginSessionId(v string)`

SetLoginSessionId sets LoginSessionId field to given value.

### HasLoginSessionId

`func (o *OAuth2ConsentRequest) HasLoginSessionId() bool`

HasLoginSessionId returns a boolean if a field has been set.

### GetOidcContext

`func (o *OAuth2ConsentRequest) GetOidcContext() OAuth2ConsentRequestOpenIDConnectContext`

GetOidcContext returns the OidcContext field if non-nil, zero value otherwise.

### GetOidcContextOk

`func (o *OAuth2ConsentRequest) GetOidcContextOk() (*OAuth2ConsentRequestOpenIDConnectContext, bool)`

GetOidcContextOk returns a tuple with the OidcContext field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOidcContext

`func (o *OAuth2ConsentRequest) SetOidcContext(v OAuth2ConsentRequestOpenIDConnectContext)`

SetOidcContext sets OidcContext field to given value.

### HasOidcContext

`func (o *OAuth2ConsentRequest) HasOidcContext() bool`

HasOidcContext returns a boolean if a field has been set.

### GetRequestUrl

`func (o *OAuth2ConsentRequest) GetRequestUrl() string`

GetRequestUrl returns the RequestUrl field if non-nil, zero value otherwise.

### GetRequestUrlOk

`func (o *OAuth2ConsentRequest) GetRequestUrlOk() (*string, bool)`

GetRequestUrlOk returns a tuple with the RequestUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestUrl

`func (o *OAuth2ConsentRequest) SetRequestUrl(v string)`

SetRequestUrl sets RequestUrl field to given value.

### HasRequestUrl

`func (o *OAuth2ConsentRequest) HasRequestUrl() bool`

HasRequestUrl returns a boolean if a field has been set.

### GetRequestedAccessTokenAudience

`func (o *OAuth2ConsentRequest) GetRequestedAccessTokenAudience() []string`

GetRequestedAccessTokenAudience returns the RequestedAccessTokenAudience field if non-nil, zero value otherwise.

### GetRequestedAccessTokenAudienceOk

`func (o *OAuth2ConsentRequest) GetRequestedAccessTokenAudienceOk() (*[]string, bool)`

GetRequestedAccessTokenAudienceOk returns a tuple with the RequestedAccessTokenAudience field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestedAccessTokenAudience

`func (o *OAuth2ConsentRequest) SetRequestedAccessTokenAudience(v []string)`

SetRequestedAccessTokenAudience sets RequestedAccessTokenAudience field to given value.

### HasRequestedAccessTokenAudience

`func (o *OAuth2ConsentRequest) HasRequestedAccessTokenAudience() bool`

HasRequestedAccessTokenAudience returns a boolean if a field has been set.

### GetRequestedResources

`func (o *OAuth2ConsentRequest) GetRequestedResources() []string`

GetRequestedResources returns the RequestedResources field if non-nil, zero value otherwise.

### GetRequestedResourcesOk

`func (o *OAuth2ConsentRequest) GetRequestedResourcesOk() (*[]string, bool)`

GetRequestedResourcesOk returns a tuple with the RequestedResources field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestedResources

`func (o *OAuth2ConsentRequest) SetRequestedResources(v []string)`

SetRequestedResources sets RequestedResources field to given value.

### HasRequestedResources

`func (o *OAuth2ConsentRequest) HasRequestedResources() bool`

HasRequestedResources returns a boolean if a field has been set.

### GetRequestedScope

`func (o *OAuth2ConsentRequest) GetRequestedScope() []string`

GetRequestedScope returns the RequestedScope field if non-nil, zero value otherwise.

### GetRequestedScopeOk

`func (o *OAuth2ConsentRequest) GetRequestedScopeOk() (*[]string, bool)`

GetRequestedScopeOk returns a tuple with the RequestedScope field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestedScope

`func (o *OAuth2ConsentRequest) SetRequestedScope(v []string)`

SetRequestedScope sets RequestedScope field to given value.

### HasRequestedScope

`func (o *OAuth2ConsentRequest) HasRequestedScope() bool`

HasRequestedScope returns a boolean if a field has been set.

### GetSkip

`func (o *OAuth2ConsentRequest) GetSkip() bool`

GetSkip returns the Skip field if non-nil, zero value otherwise.

### GetSkipOk

`func (o *OAuth2ConsentRequest) GetSkipOk() (*bool, bool)`

GetSkipOk returns a tuple with the Skip field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSkip

`func (o *OAuth2ConsentRequest) SetSkip(v bool)`

SetSkip sets Skip field to given value.

### HasSkip

`func (o *OAuth2ConsentRequest) HasSkip() bool`

HasSkip returns a boolean if a field has been set.

### GetSubject

`func (o *OAuth2ConsentRequest) GetSubject() string`

GetSubject returns the Subject field if non-nil, zero value otherwise.

### GetSubjectOk

`func (o *OAuth2ConsentRequest) GetSubjectOk() (*string, bool)`

GetSubjectOk returns a tuple with the Subject field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubject

`func (o *OAuth2ConsentRequest) SetSubject(v string)`

SetSubject sets Subject field to given value.

### HasSubject

`func (o *OAuth2ConsentRequest) HasSubject() bool`

HasSubject returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


