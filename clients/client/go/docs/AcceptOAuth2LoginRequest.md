# AcceptOAuth2LoginRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Acr** | Pointer to **string** | The Authentication Context Class Reference value of this login, which Ory sets as the &#x60;acr&#x60; claim of the ID token. Use it to express, for example, that the end-user authenticated with two-factor authentication. Ory doesn&#39;t check it against the requested &#x60;acr_values&#x60;. | [optional] 
**Amr** | Pointer to **[]string** | The Authentication Methods References values of this authentication session: the methods the end-user used to authenticate. For example, if &#x60;acr&#x60; indicates two-factor authentication, &#x60;amr&#x60; can express that the end-user used a password and a one-time code. | [optional] 
**Context** | Pointer to **map[string]interface{}** |  | [optional] 
**ExtendSessionLifespan** | Pointer to **bool** | Extend OAuth2 login session lifespan  If true and &#x60;skip&#x60; is true, Ory extends the existing login session and its cookie to &#x60;remember_for&#x60; seconds from now, or to the authentication session lifespan if &#x60;remember_for&#x60; is &#x60;0&#x60;. Use it, for example, to keep &#x60;prompt&#x3D;none&#x60; requests working. If &#x60;skip&#x60; is false, Ory ignores this field. | [optional] 
**ForceSubjectIdentifier** | Pointer to **string** | The subject identifier that clients with &#x60;subject_type: pairwise&#x60; receive in the ID token and from the userinfo endpoint, instead of the one Ory computes with the [pairwise identifier algorithm](https://openid.net/specs/openid-connect-core-1_0.html#PairwiseAlg). Access tokens and token introspection keep the real subject. Ory ignores this field for other clients.  Send the same value on every login of this end-user to this client, including when &#x60;skip&#x60; is true. Otherwise, the end-user&#39;s &#x60;sub&#x60; changes and &#x60;id_token_hint&#x60; checks can fail. | [optional] 
**IdentityProviderSessionId** | Pointer to **string** | The ID of the end-user&#39;s session at the identity provider (Ory Kratos). If Ory is configured with the Ory Kratos admin URL, which is always the case in Ory Network, Ory ends this session when the login session ends through OpenID Connect logout or when you revoke the login session by &#x60;sid&#x60;. Ory stores it only when &#x60;skip&#x60; is false. | [optional] 
**Remember** | Pointer to **bool** | If true, Ory remembers the login session in a browser cookie. The next authorization request from this browser then returns a login request with &#x60;skip&#x60; set to true. If false, Ory doesn&#39;t set the cookie and ends a login session that the browser already has. Ory ignores this field when &#x60;skip&#x60; is true. | [optional] 
**RememberFor** | Pointer to **int64** | How long, in seconds, Ory remembers the login session when &#x60;remember&#x60; is true. If &#x60;0&#x60;, Ory uses the authentication session lifespan (&#x60;ttl.authentication_session&#x60;, 30 days by default). Larger values are reduced to that lifespan. When &#x60;skip&#x60; is true, Ory uses this value only if &#x60;extend_session_lifespan&#x60; is true. | [optional] 
**Subject** | **string** | The user ID of the end-user that authenticated. | 

## Methods

### NewAcceptOAuth2LoginRequest

`func NewAcceptOAuth2LoginRequest(subject string, ) *AcceptOAuth2LoginRequest`

NewAcceptOAuth2LoginRequest instantiates a new AcceptOAuth2LoginRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAcceptOAuth2LoginRequestWithDefaults

`func NewAcceptOAuth2LoginRequestWithDefaults() *AcceptOAuth2LoginRequest`

NewAcceptOAuth2LoginRequestWithDefaults instantiates a new AcceptOAuth2LoginRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAcr

`func (o *AcceptOAuth2LoginRequest) GetAcr() string`

GetAcr returns the Acr field if non-nil, zero value otherwise.

### GetAcrOk

`func (o *AcceptOAuth2LoginRequest) GetAcrOk() (*string, bool)`

GetAcrOk returns a tuple with the Acr field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAcr

`func (o *AcceptOAuth2LoginRequest) SetAcr(v string)`

SetAcr sets Acr field to given value.

### HasAcr

`func (o *AcceptOAuth2LoginRequest) HasAcr() bool`

HasAcr returns a boolean if a field has been set.

### GetAmr

`func (o *AcceptOAuth2LoginRequest) GetAmr() []string`

GetAmr returns the Amr field if non-nil, zero value otherwise.

### GetAmrOk

`func (o *AcceptOAuth2LoginRequest) GetAmrOk() (*[]string, bool)`

GetAmrOk returns a tuple with the Amr field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAmr

`func (o *AcceptOAuth2LoginRequest) SetAmr(v []string)`

SetAmr sets Amr field to given value.

### HasAmr

`func (o *AcceptOAuth2LoginRequest) HasAmr() bool`

HasAmr returns a boolean if a field has been set.

### GetContext

`func (o *AcceptOAuth2LoginRequest) GetContext() map[string]interface{}`

GetContext returns the Context field if non-nil, zero value otherwise.

### GetContextOk

`func (o *AcceptOAuth2LoginRequest) GetContextOk() (*map[string]interface{}, bool)`

GetContextOk returns a tuple with the Context field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContext

`func (o *AcceptOAuth2LoginRequest) SetContext(v map[string]interface{})`

SetContext sets Context field to given value.

### HasContext

`func (o *AcceptOAuth2LoginRequest) HasContext() bool`

HasContext returns a boolean if a field has been set.

### GetExtendSessionLifespan

`func (o *AcceptOAuth2LoginRequest) GetExtendSessionLifespan() bool`

GetExtendSessionLifespan returns the ExtendSessionLifespan field if non-nil, zero value otherwise.

### GetExtendSessionLifespanOk

`func (o *AcceptOAuth2LoginRequest) GetExtendSessionLifespanOk() (*bool, bool)`

GetExtendSessionLifespanOk returns a tuple with the ExtendSessionLifespan field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExtendSessionLifespan

`func (o *AcceptOAuth2LoginRequest) SetExtendSessionLifespan(v bool)`

SetExtendSessionLifespan sets ExtendSessionLifespan field to given value.

### HasExtendSessionLifespan

`func (o *AcceptOAuth2LoginRequest) HasExtendSessionLifespan() bool`

HasExtendSessionLifespan returns a boolean if a field has been set.

### GetForceSubjectIdentifier

`func (o *AcceptOAuth2LoginRequest) GetForceSubjectIdentifier() string`

GetForceSubjectIdentifier returns the ForceSubjectIdentifier field if non-nil, zero value otherwise.

### GetForceSubjectIdentifierOk

`func (o *AcceptOAuth2LoginRequest) GetForceSubjectIdentifierOk() (*string, bool)`

GetForceSubjectIdentifierOk returns a tuple with the ForceSubjectIdentifier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetForceSubjectIdentifier

`func (o *AcceptOAuth2LoginRequest) SetForceSubjectIdentifier(v string)`

SetForceSubjectIdentifier sets ForceSubjectIdentifier field to given value.

### HasForceSubjectIdentifier

`func (o *AcceptOAuth2LoginRequest) HasForceSubjectIdentifier() bool`

HasForceSubjectIdentifier returns a boolean if a field has been set.

### GetIdentityProviderSessionId

`func (o *AcceptOAuth2LoginRequest) GetIdentityProviderSessionId() string`

GetIdentityProviderSessionId returns the IdentityProviderSessionId field if non-nil, zero value otherwise.

### GetIdentityProviderSessionIdOk

`func (o *AcceptOAuth2LoginRequest) GetIdentityProviderSessionIdOk() (*string, bool)`

GetIdentityProviderSessionIdOk returns a tuple with the IdentityProviderSessionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdentityProviderSessionId

`func (o *AcceptOAuth2LoginRequest) SetIdentityProviderSessionId(v string)`

SetIdentityProviderSessionId sets IdentityProviderSessionId field to given value.

### HasIdentityProviderSessionId

`func (o *AcceptOAuth2LoginRequest) HasIdentityProviderSessionId() bool`

HasIdentityProviderSessionId returns a boolean if a field has been set.

### GetRemember

`func (o *AcceptOAuth2LoginRequest) GetRemember() bool`

GetRemember returns the Remember field if non-nil, zero value otherwise.

### GetRememberOk

`func (o *AcceptOAuth2LoginRequest) GetRememberOk() (*bool, bool)`

GetRememberOk returns a tuple with the Remember field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRemember

`func (o *AcceptOAuth2LoginRequest) SetRemember(v bool)`

SetRemember sets Remember field to given value.

### HasRemember

`func (o *AcceptOAuth2LoginRequest) HasRemember() bool`

HasRemember returns a boolean if a field has been set.

### GetRememberFor

`func (o *AcceptOAuth2LoginRequest) GetRememberFor() int64`

GetRememberFor returns the RememberFor field if non-nil, zero value otherwise.

### GetRememberForOk

`func (o *AcceptOAuth2LoginRequest) GetRememberForOk() (*int64, bool)`

GetRememberForOk returns a tuple with the RememberFor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRememberFor

`func (o *AcceptOAuth2LoginRequest) SetRememberFor(v int64)`

SetRememberFor sets RememberFor field to given value.

### HasRememberFor

`func (o *AcceptOAuth2LoginRequest) HasRememberFor() bool`

HasRememberFor returns a boolean if a field has been set.

### GetSubject

`func (o *AcceptOAuth2LoginRequest) GetSubject() string`

GetSubject returns the Subject field if non-nil, zero value otherwise.

### GetSubjectOk

`func (o *AcceptOAuth2LoginRequest) GetSubjectOk() (*string, bool)`

GetSubjectOk returns a tuple with the Subject field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubject

`func (o *AcceptOAuth2LoginRequest) SetSubject(v string)`

SetSubject sets Subject field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


