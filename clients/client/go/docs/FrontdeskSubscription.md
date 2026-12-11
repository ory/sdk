# FrontdeskSubscription

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CurrentInterval** | **string** |  | 
**CurrentPlan** | **string** |  | 
**Id** | **string** |  | 
**IntervalChangesTo** | Pointer to **string** |  | [optional] 
**PayedUntil** | **time.Time** |  | 
**PlanChangesAt** | Pointer to **time.Time** |  | [optional] 
**PlanChangesTo** | Pointer to **string** |  | [optional] 
**Status** | **string** |  | 

## Methods

### NewFrontdeskSubscription

`func NewFrontdeskSubscription(currentInterval string, currentPlan string, id string, payedUntil time.Time, status string, ) *FrontdeskSubscription`

NewFrontdeskSubscription instantiates a new FrontdeskSubscription object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFrontdeskSubscriptionWithDefaults

`func NewFrontdeskSubscriptionWithDefaults() *FrontdeskSubscription`

NewFrontdeskSubscriptionWithDefaults instantiates a new FrontdeskSubscription object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCurrentInterval

`func (o *FrontdeskSubscription) GetCurrentInterval() string`

GetCurrentInterval returns the CurrentInterval field if non-nil, zero value otherwise.

### GetCurrentIntervalOk

`func (o *FrontdeskSubscription) GetCurrentIntervalOk() (*string, bool)`

GetCurrentIntervalOk returns a tuple with the CurrentInterval field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrentInterval

`func (o *FrontdeskSubscription) SetCurrentInterval(v string)`

SetCurrentInterval sets CurrentInterval field to given value.


### GetCurrentPlan

`func (o *FrontdeskSubscription) GetCurrentPlan() string`

GetCurrentPlan returns the CurrentPlan field if non-nil, zero value otherwise.

### GetCurrentPlanOk

`func (o *FrontdeskSubscription) GetCurrentPlanOk() (*string, bool)`

GetCurrentPlanOk returns a tuple with the CurrentPlan field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrentPlan

`func (o *FrontdeskSubscription) SetCurrentPlan(v string)`

SetCurrentPlan sets CurrentPlan field to given value.


### GetId

`func (o *FrontdeskSubscription) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *FrontdeskSubscription) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *FrontdeskSubscription) SetId(v string)`

SetId sets Id field to given value.


### GetIntervalChangesTo

`func (o *FrontdeskSubscription) GetIntervalChangesTo() string`

GetIntervalChangesTo returns the IntervalChangesTo field if non-nil, zero value otherwise.

### GetIntervalChangesToOk

`func (o *FrontdeskSubscription) GetIntervalChangesToOk() (*string, bool)`

GetIntervalChangesToOk returns a tuple with the IntervalChangesTo field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIntervalChangesTo

`func (o *FrontdeskSubscription) SetIntervalChangesTo(v string)`

SetIntervalChangesTo sets IntervalChangesTo field to given value.

### HasIntervalChangesTo

`func (o *FrontdeskSubscription) HasIntervalChangesTo() bool`

HasIntervalChangesTo returns a boolean if a field has been set.

### GetPayedUntil

`func (o *FrontdeskSubscription) GetPayedUntil() time.Time`

GetPayedUntil returns the PayedUntil field if non-nil, zero value otherwise.

### GetPayedUntilOk

`func (o *FrontdeskSubscription) GetPayedUntilOk() (*time.Time, bool)`

GetPayedUntilOk returns a tuple with the PayedUntil field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPayedUntil

`func (o *FrontdeskSubscription) SetPayedUntil(v time.Time)`

SetPayedUntil sets PayedUntil field to given value.


### GetPlanChangesAt

`func (o *FrontdeskSubscription) GetPlanChangesAt() time.Time`

GetPlanChangesAt returns the PlanChangesAt field if non-nil, zero value otherwise.

### GetPlanChangesAtOk

`func (o *FrontdeskSubscription) GetPlanChangesAtOk() (*time.Time, bool)`

GetPlanChangesAtOk returns a tuple with the PlanChangesAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlanChangesAt

`func (o *FrontdeskSubscription) SetPlanChangesAt(v time.Time)`

SetPlanChangesAt sets PlanChangesAt field to given value.

### HasPlanChangesAt

`func (o *FrontdeskSubscription) HasPlanChangesAt() bool`

HasPlanChangesAt returns a boolean if a field has been set.

### GetPlanChangesTo

`func (o *FrontdeskSubscription) GetPlanChangesTo() string`

GetPlanChangesTo returns the PlanChangesTo field if non-nil, zero value otherwise.

### GetPlanChangesToOk

`func (o *FrontdeskSubscription) GetPlanChangesToOk() (*string, bool)`

GetPlanChangesToOk returns a tuple with the PlanChangesTo field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlanChangesTo

`func (o *FrontdeskSubscription) SetPlanChangesTo(v string)`

SetPlanChangesTo sets PlanChangesTo field to given value.

### HasPlanChangesTo

`func (o *FrontdeskSubscription) HasPlanChangesTo() bool`

HasPlanChangesTo returns a boolean if a field has been set.

### GetStatus

`func (o *FrontdeskSubscription) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *FrontdeskSubscription) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *FrontdeskSubscription) SetStatus(v string)`

SetStatus sets Status field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


