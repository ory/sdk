# FrontdeskSubscriptionDetails

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Effective** | [**FrontdeskEffectiveFeatures**](FrontdeskEffectiveFeatures.md) |  | 
**Projects** | [**[]FrontdeskProject**](FrontdeskProject.md) |  | 
**Subscription** | [**FrontdeskSubscription**](FrontdeskSubscription.md) |  | 
**Workspaces** | [**[]FrontdeskWorkspace**](FrontdeskWorkspace.md) |  | 

## Methods

### NewFrontdeskSubscriptionDetails

`func NewFrontdeskSubscriptionDetails(effective FrontdeskEffectiveFeatures, projects []FrontdeskProject, subscription FrontdeskSubscription, workspaces []FrontdeskWorkspace, ) *FrontdeskSubscriptionDetails`

NewFrontdeskSubscriptionDetails instantiates a new FrontdeskSubscriptionDetails object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFrontdeskSubscriptionDetailsWithDefaults

`func NewFrontdeskSubscriptionDetailsWithDefaults() *FrontdeskSubscriptionDetails`

NewFrontdeskSubscriptionDetailsWithDefaults instantiates a new FrontdeskSubscriptionDetails object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEffective

`func (o *FrontdeskSubscriptionDetails) GetEffective() FrontdeskEffectiveFeatures`

GetEffective returns the Effective field if non-nil, zero value otherwise.

### GetEffectiveOk

`func (o *FrontdeskSubscriptionDetails) GetEffectiveOk() (*FrontdeskEffectiveFeatures, bool)`

GetEffectiveOk returns a tuple with the Effective field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEffective

`func (o *FrontdeskSubscriptionDetails) SetEffective(v FrontdeskEffectiveFeatures)`

SetEffective sets Effective field to given value.


### GetProjects

`func (o *FrontdeskSubscriptionDetails) GetProjects() []FrontdeskProject`

GetProjects returns the Projects field if non-nil, zero value otherwise.

### GetProjectsOk

`func (o *FrontdeskSubscriptionDetails) GetProjectsOk() (*[]FrontdeskProject, bool)`

GetProjectsOk returns a tuple with the Projects field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjects

`func (o *FrontdeskSubscriptionDetails) SetProjects(v []FrontdeskProject)`

SetProjects sets Projects field to given value.


### GetSubscription

`func (o *FrontdeskSubscriptionDetails) GetSubscription() FrontdeskSubscription`

GetSubscription returns the Subscription field if non-nil, zero value otherwise.

### GetSubscriptionOk

`func (o *FrontdeskSubscriptionDetails) GetSubscriptionOk() (*FrontdeskSubscription, bool)`

GetSubscriptionOk returns a tuple with the Subscription field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubscription

`func (o *FrontdeskSubscriptionDetails) SetSubscription(v FrontdeskSubscription)`

SetSubscription sets Subscription field to given value.


### GetWorkspaces

`func (o *FrontdeskSubscriptionDetails) GetWorkspaces() []FrontdeskWorkspace`

GetWorkspaces returns the Workspaces field if non-nil, zero value otherwise.

### GetWorkspacesOk

`func (o *FrontdeskSubscriptionDetails) GetWorkspacesOk() (*[]FrontdeskWorkspace, bool)`

GetWorkspacesOk returns a tuple with the Workspaces field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWorkspaces

`func (o *FrontdeskSubscriptionDetails) SetWorkspaces(v []FrontdeskWorkspace)`

SetWorkspaces sets Workspaces field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


