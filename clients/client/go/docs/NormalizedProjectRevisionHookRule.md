# NormalizedProjectRevisionHookRule

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Action** | **string** | The rule&#39;s action  &#x60;block&#x60; stops the flow, and &#x60;require_aal2&#x60; requires AAL2 to complete the login. &#x60;require_aal2&#x60; is allowed only in a login method&#39;s &#x60;after&#x60; hooks. block RulesHookRuleActionBlock require_aal2 RulesHookRuleActionRequireAAL2 | 
**Condition** | **string** | The rule&#39;s condition  A CEL expression that evaluates to a bool. | 
**Id** | **string** | The rule&#39;s ID  Names the rule in logs, events, and error messages. | 
**Reason** | Pointer to **string** | The rule&#39;s reason  A CEL expression that evaluates to the message shown when a &#x60;block&#x60; rule stops the flow. Only &#x60;block&#x60; rules have a reason. | [optional] 

## Methods

### NewNormalizedProjectRevisionHookRule

`func NewNormalizedProjectRevisionHookRule(action string, condition string, id string, ) *NormalizedProjectRevisionHookRule`

NewNormalizedProjectRevisionHookRule instantiates a new NormalizedProjectRevisionHookRule object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewNormalizedProjectRevisionHookRuleWithDefaults

`func NewNormalizedProjectRevisionHookRuleWithDefaults() *NormalizedProjectRevisionHookRule`

NewNormalizedProjectRevisionHookRuleWithDefaults instantiates a new NormalizedProjectRevisionHookRule object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAction

`func (o *NormalizedProjectRevisionHookRule) GetAction() string`

GetAction returns the Action field if non-nil, zero value otherwise.

### GetActionOk

`func (o *NormalizedProjectRevisionHookRule) GetActionOk() (*string, bool)`

GetActionOk returns a tuple with the Action field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAction

`func (o *NormalizedProjectRevisionHookRule) SetAction(v string)`

SetAction sets Action field to given value.


### GetCondition

`func (o *NormalizedProjectRevisionHookRule) GetCondition() string`

GetCondition returns the Condition field if non-nil, zero value otherwise.

### GetConditionOk

`func (o *NormalizedProjectRevisionHookRule) GetConditionOk() (*string, bool)`

GetConditionOk returns a tuple with the Condition field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCondition

`func (o *NormalizedProjectRevisionHookRule) SetCondition(v string)`

SetCondition sets Condition field to given value.


### GetId

`func (o *NormalizedProjectRevisionHookRule) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *NormalizedProjectRevisionHookRule) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *NormalizedProjectRevisionHookRule) SetId(v string)`

SetId sets Id field to given value.


### GetReason

`func (o *NormalizedProjectRevisionHookRule) GetReason() string`

GetReason returns the Reason field if non-nil, zero value otherwise.

### GetReasonOk

`func (o *NormalizedProjectRevisionHookRule) GetReasonOk() (*string, bool)`

GetReasonOk returns a tuple with the Reason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReason

`func (o *NormalizedProjectRevisionHookRule) SetReason(v string)`

SetReason sets Reason field to given value.

### HasReason

`func (o *NormalizedProjectRevisionHookRule) HasReason() bool`

HasReason returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


