# FrontdeskEffectiveFeature

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AdditionalPrice** | Pointer to **int64** |  | [optional] 
**AdditionalPriceUnit** | Pointer to **string** |  | [optional] 
**BooleanUsage** | Pointer to **bool** |  | [optional] 
**IncludedUsage** | Pointer to **int64** |  | [optional] 
**Source** | **string** | Source tells where the value comes from. In an environment, shared_plan and shared_override mark a shared value that applies because the environment has no value of its own. | 
**StringUsage** | Pointer to **string** |  | [optional] 

## Methods

### NewFrontdeskEffectiveFeature

`func NewFrontdeskEffectiveFeature(source string, ) *FrontdeskEffectiveFeature`

NewFrontdeskEffectiveFeature instantiates a new FrontdeskEffectiveFeature object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFrontdeskEffectiveFeatureWithDefaults

`func NewFrontdeskEffectiveFeatureWithDefaults() *FrontdeskEffectiveFeature`

NewFrontdeskEffectiveFeatureWithDefaults instantiates a new FrontdeskEffectiveFeature object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAdditionalPrice

`func (o *FrontdeskEffectiveFeature) GetAdditionalPrice() int64`

GetAdditionalPrice returns the AdditionalPrice field if non-nil, zero value otherwise.

### GetAdditionalPriceOk

`func (o *FrontdeskEffectiveFeature) GetAdditionalPriceOk() (*int64, bool)`

GetAdditionalPriceOk returns a tuple with the AdditionalPrice field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdditionalPrice

`func (o *FrontdeskEffectiveFeature) SetAdditionalPrice(v int64)`

SetAdditionalPrice sets AdditionalPrice field to given value.

### HasAdditionalPrice

`func (o *FrontdeskEffectiveFeature) HasAdditionalPrice() bool`

HasAdditionalPrice returns a boolean if a field has been set.

### GetAdditionalPriceUnit

`func (o *FrontdeskEffectiveFeature) GetAdditionalPriceUnit() string`

GetAdditionalPriceUnit returns the AdditionalPriceUnit field if non-nil, zero value otherwise.

### GetAdditionalPriceUnitOk

`func (o *FrontdeskEffectiveFeature) GetAdditionalPriceUnitOk() (*string, bool)`

GetAdditionalPriceUnitOk returns a tuple with the AdditionalPriceUnit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdditionalPriceUnit

`func (o *FrontdeskEffectiveFeature) SetAdditionalPriceUnit(v string)`

SetAdditionalPriceUnit sets AdditionalPriceUnit field to given value.

### HasAdditionalPriceUnit

`func (o *FrontdeskEffectiveFeature) HasAdditionalPriceUnit() bool`

HasAdditionalPriceUnit returns a boolean if a field has been set.

### GetBooleanUsage

`func (o *FrontdeskEffectiveFeature) GetBooleanUsage() bool`

GetBooleanUsage returns the BooleanUsage field if non-nil, zero value otherwise.

### GetBooleanUsageOk

`func (o *FrontdeskEffectiveFeature) GetBooleanUsageOk() (*bool, bool)`

GetBooleanUsageOk returns a tuple with the BooleanUsage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBooleanUsage

`func (o *FrontdeskEffectiveFeature) SetBooleanUsage(v bool)`

SetBooleanUsage sets BooleanUsage field to given value.

### HasBooleanUsage

`func (o *FrontdeskEffectiveFeature) HasBooleanUsage() bool`

HasBooleanUsage returns a boolean if a field has been set.

### GetIncludedUsage

`func (o *FrontdeskEffectiveFeature) GetIncludedUsage() int64`

GetIncludedUsage returns the IncludedUsage field if non-nil, zero value otherwise.

### GetIncludedUsageOk

`func (o *FrontdeskEffectiveFeature) GetIncludedUsageOk() (*int64, bool)`

GetIncludedUsageOk returns a tuple with the IncludedUsage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIncludedUsage

`func (o *FrontdeskEffectiveFeature) SetIncludedUsage(v int64)`

SetIncludedUsage sets IncludedUsage field to given value.

### HasIncludedUsage

`func (o *FrontdeskEffectiveFeature) HasIncludedUsage() bool`

HasIncludedUsage returns a boolean if a field has been set.

### GetSource

`func (o *FrontdeskEffectiveFeature) GetSource() string`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *FrontdeskEffectiveFeature) GetSourceOk() (*string, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *FrontdeskEffectiveFeature) SetSource(v string)`

SetSource sets Source field to given value.


### GetStringUsage

`func (o *FrontdeskEffectiveFeature) GetStringUsage() string`

GetStringUsage returns the StringUsage field if non-nil, zero value otherwise.

### GetStringUsageOk

`func (o *FrontdeskEffectiveFeature) GetStringUsageOk() (*string, bool)`

GetStringUsageOk returns a tuple with the StringUsage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStringUsage

`func (o *FrontdeskEffectiveFeature) SetStringUsage(v string)`

SetStringUsage sets StringUsage field to given value.

### HasStringUsage

`func (o *FrontdeskEffectiveFeature) HasStringUsage() bool`

HasStringUsage returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


