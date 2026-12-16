# FrontdeskCreateOverridesBody

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DryRun** | Pointer to **bool** |  | [optional] 
**Overrides** | [**[]FrontdeskOverrideInput**](FrontdeskOverrideInput.md) | Overrides are created together or not at all. A feature and environment must not be listed more than once. | 
**Reference** | **string** |  | 
**Start** | Pointer to **time.Time** | Start is when the overrides start, now by default. Overrides for the same feature in different environments start a microsecond apart. | [optional] 

## Methods

### NewFrontdeskCreateOverridesBody

`func NewFrontdeskCreateOverridesBody(overrides []FrontdeskOverrideInput, reference string, ) *FrontdeskCreateOverridesBody`

NewFrontdeskCreateOverridesBody instantiates a new FrontdeskCreateOverridesBody object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFrontdeskCreateOverridesBodyWithDefaults

`func NewFrontdeskCreateOverridesBodyWithDefaults() *FrontdeskCreateOverridesBody`

NewFrontdeskCreateOverridesBodyWithDefaults instantiates a new FrontdeskCreateOverridesBody object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDryRun

`func (o *FrontdeskCreateOverridesBody) GetDryRun() bool`

GetDryRun returns the DryRun field if non-nil, zero value otherwise.

### GetDryRunOk

`func (o *FrontdeskCreateOverridesBody) GetDryRunOk() (*bool, bool)`

GetDryRunOk returns a tuple with the DryRun field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDryRun

`func (o *FrontdeskCreateOverridesBody) SetDryRun(v bool)`

SetDryRun sets DryRun field to given value.

### HasDryRun

`func (o *FrontdeskCreateOverridesBody) HasDryRun() bool`

HasDryRun returns a boolean if a field has been set.

### GetOverrides

`func (o *FrontdeskCreateOverridesBody) GetOverrides() []FrontdeskOverrideInput`

GetOverrides returns the Overrides field if non-nil, zero value otherwise.

### GetOverridesOk

`func (o *FrontdeskCreateOverridesBody) GetOverridesOk() (*[]FrontdeskOverrideInput, bool)`

GetOverridesOk returns a tuple with the Overrides field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOverrides

`func (o *FrontdeskCreateOverridesBody) SetOverrides(v []FrontdeskOverrideInput)`

SetOverrides sets Overrides field to given value.


### GetReference

`func (o *FrontdeskCreateOverridesBody) GetReference() string`

GetReference returns the Reference field if non-nil, zero value otherwise.

### GetReferenceOk

`func (o *FrontdeskCreateOverridesBody) GetReferenceOk() (*string, bool)`

GetReferenceOk returns a tuple with the Reference field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReference

`func (o *FrontdeskCreateOverridesBody) SetReference(v string)`

SetReference sets Reference field to given value.


### GetStart

`func (o *FrontdeskCreateOverridesBody) GetStart() time.Time`

GetStart returns the Start field if non-nil, zero value otherwise.

### GetStartOk

`func (o *FrontdeskCreateOverridesBody) GetStartOk() (*time.Time, bool)`

GetStartOk returns a tuple with the Start field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStart

`func (o *FrontdeskCreateOverridesBody) SetStart(v time.Time)`

SetStart sets Start field to given value.

### HasStart

`func (o *FrontdeskCreateOverridesBody) HasStart() bool`

HasStart returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


