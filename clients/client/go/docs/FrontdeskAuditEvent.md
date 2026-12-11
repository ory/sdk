# FrontdeskAuditEvent

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Attributes** | **map[string]string** |  | 
**Name** | **string** |  | 
**Timestamp** | **time.Time** |  | 

## Methods

### NewFrontdeskAuditEvent

`func NewFrontdeskAuditEvent(attributes map[string]string, name string, timestamp time.Time, ) *FrontdeskAuditEvent`

NewFrontdeskAuditEvent instantiates a new FrontdeskAuditEvent object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFrontdeskAuditEventWithDefaults

`func NewFrontdeskAuditEventWithDefaults() *FrontdeskAuditEvent`

NewFrontdeskAuditEventWithDefaults instantiates a new FrontdeskAuditEvent object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAttributes

`func (o *FrontdeskAuditEvent) GetAttributes() map[string]string`

GetAttributes returns the Attributes field if non-nil, zero value otherwise.

### GetAttributesOk

`func (o *FrontdeskAuditEvent) GetAttributesOk() (*map[string]string, bool)`

GetAttributesOk returns a tuple with the Attributes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAttributes

`func (o *FrontdeskAuditEvent) SetAttributes(v map[string]string)`

SetAttributes sets Attributes field to given value.


### GetName

`func (o *FrontdeskAuditEvent) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *FrontdeskAuditEvent) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *FrontdeskAuditEvent) SetName(v string)`

SetName sets Name field to given value.


### GetTimestamp

`func (o *FrontdeskAuditEvent) GetTimestamp() time.Time`

GetTimestamp returns the Timestamp field if non-nil, zero value otherwise.

### GetTimestampOk

`func (o *FrontdeskAuditEvent) GetTimestampOk() (*time.Time, bool)`

GetTimestampOk returns a tuple with the Timestamp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimestamp

`func (o *FrontdeskAuditEvent) SetTimestamp(v time.Time)`

SetTimestamp sets Timestamp field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


