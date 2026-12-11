# FrontdeskChangeResult

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Created** | Pointer to [**FeatureOverrideRecord**](FeatureOverrideRecord.md) |  | [optional] 
**DryRun** | **bool** |  | 
**EffectiveAfter** | [**FrontdeskEffectiveFeatures**](FrontdeskEffectiveFeatures.md) |  | 
**EffectiveBefore** | [**FrontdeskEffectiveFeatures**](FrontdeskEffectiveFeatures.md) |  | 
**Ended** | [**[]FeatureOverrideRecord**](FeatureOverrideRecord.md) | Ended holds the rows the change ends, with their new end. | 
**Warnings** | **[]string** |  | 

## Methods

### NewFrontdeskChangeResult

`func NewFrontdeskChangeResult(dryRun bool, effectiveAfter FrontdeskEffectiveFeatures, effectiveBefore FrontdeskEffectiveFeatures, ended []FeatureOverrideRecord, warnings []string, ) *FrontdeskChangeResult`

NewFrontdeskChangeResult instantiates a new FrontdeskChangeResult object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFrontdeskChangeResultWithDefaults

`func NewFrontdeskChangeResultWithDefaults() *FrontdeskChangeResult`

NewFrontdeskChangeResultWithDefaults instantiates a new FrontdeskChangeResult object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCreated

`func (o *FrontdeskChangeResult) GetCreated() FeatureOverrideRecord`

GetCreated returns the Created field if non-nil, zero value otherwise.

### GetCreatedOk

`func (o *FrontdeskChangeResult) GetCreatedOk() (*FeatureOverrideRecord, bool)`

GetCreatedOk returns a tuple with the Created field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreated

`func (o *FrontdeskChangeResult) SetCreated(v FeatureOverrideRecord)`

SetCreated sets Created field to given value.

### HasCreated

`func (o *FrontdeskChangeResult) HasCreated() bool`

HasCreated returns a boolean if a field has been set.

### GetDryRun

`func (o *FrontdeskChangeResult) GetDryRun() bool`

GetDryRun returns the DryRun field if non-nil, zero value otherwise.

### GetDryRunOk

`func (o *FrontdeskChangeResult) GetDryRunOk() (*bool, bool)`

GetDryRunOk returns a tuple with the DryRun field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDryRun

`func (o *FrontdeskChangeResult) SetDryRun(v bool)`

SetDryRun sets DryRun field to given value.


### GetEffectiveAfter

`func (o *FrontdeskChangeResult) GetEffectiveAfter() FrontdeskEffectiveFeatures`

GetEffectiveAfter returns the EffectiveAfter field if non-nil, zero value otherwise.

### GetEffectiveAfterOk

`func (o *FrontdeskChangeResult) GetEffectiveAfterOk() (*FrontdeskEffectiveFeatures, bool)`

GetEffectiveAfterOk returns a tuple with the EffectiveAfter field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEffectiveAfter

`func (o *FrontdeskChangeResult) SetEffectiveAfter(v FrontdeskEffectiveFeatures)`

SetEffectiveAfter sets EffectiveAfter field to given value.


### GetEffectiveBefore

`func (o *FrontdeskChangeResult) GetEffectiveBefore() FrontdeskEffectiveFeatures`

GetEffectiveBefore returns the EffectiveBefore field if non-nil, zero value otherwise.

### GetEffectiveBeforeOk

`func (o *FrontdeskChangeResult) GetEffectiveBeforeOk() (*FrontdeskEffectiveFeatures, bool)`

GetEffectiveBeforeOk returns a tuple with the EffectiveBefore field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEffectiveBefore

`func (o *FrontdeskChangeResult) SetEffectiveBefore(v FrontdeskEffectiveFeatures)`

SetEffectiveBefore sets EffectiveBefore field to given value.


### GetEnded

`func (o *FrontdeskChangeResult) GetEnded() []FeatureOverrideRecord`

GetEnded returns the Ended field if non-nil, zero value otherwise.

### GetEndedOk

`func (o *FrontdeskChangeResult) GetEndedOk() (*[]FeatureOverrideRecord, bool)`

GetEndedOk returns a tuple with the Ended field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnded

`func (o *FrontdeskChangeResult) SetEnded(v []FeatureOverrideRecord)`

SetEnded sets Ended field to given value.


### GetWarnings

`func (o *FrontdeskChangeResult) GetWarnings() []string`

GetWarnings returns the Warnings field if non-nil, zero value otherwise.

### GetWarningsOk

`func (o *FrontdeskChangeResult) GetWarningsOk() (*[]string, bool)`

GetWarningsOk returns a tuple with the Warnings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWarnings

`func (o *FrontdeskChangeResult) SetWarnings(v []string)`

SetWarnings sets Warnings field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


