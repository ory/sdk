# WorkspaceOrganization

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ActiveLink** | Pointer to [**OnboardingPortalLink**](OnboardingPortalLink.md) |  | [optional] 
**CreatedAt** | **time.Time** |  | 
**DefaultRegion** | Pointer to **string** | DefaultRegion sets the default region for identities provisioned into this organization, when the identity does not specify a region explictly. eu-central EUCentral asia-northeast AsiaNorthEast us-east USEast us-west USWest eu EU asia Asia us US global Global | [optional] 
**DomainVerifications** | Pointer to [**[]DomainVerificationStatus**](DomainVerificationStatus.md) | The verification status of each organization domain, including the DNS TXT record the customer must publish to prove control. A domain that has no verification started yet still appears, with the TXT record name set and an empty status. | [optional] 
**Domains** | **[]string** | The list of organization&#39;s domains. | 
**Id** | **string** | The organization&#39;s ID. | 
**Label** | **string** | The organization&#39;s human-readable label. | 
**MaxDomains** | **int64** | The maximum number of domains the organization can have. | 
**Providers** | **[]string** |  | 
**SessionLifespan** | Pointer to **string** | SessionLifespan overrides the project-level session lifespan for sessions issued for this organization. A Go duration string between 1m and 8760h. A null (or zero) value means the project default applies. | [optional] 

## Methods

### NewWorkspaceOrganization

`func NewWorkspaceOrganization(createdAt time.Time, domains []string, id string, label string, maxDomains int64, providers []string, ) *WorkspaceOrganization`

NewWorkspaceOrganization instantiates a new WorkspaceOrganization object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewWorkspaceOrganizationWithDefaults

`func NewWorkspaceOrganizationWithDefaults() *WorkspaceOrganization`

NewWorkspaceOrganizationWithDefaults instantiates a new WorkspaceOrganization object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetActiveLink

`func (o *WorkspaceOrganization) GetActiveLink() OnboardingPortalLink`

GetActiveLink returns the ActiveLink field if non-nil, zero value otherwise.

### GetActiveLinkOk

`func (o *WorkspaceOrganization) GetActiveLinkOk() (*OnboardingPortalLink, bool)`

GetActiveLinkOk returns a tuple with the ActiveLink field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActiveLink

`func (o *WorkspaceOrganization) SetActiveLink(v OnboardingPortalLink)`

SetActiveLink sets ActiveLink field to given value.

### HasActiveLink

`func (o *WorkspaceOrganization) HasActiveLink() bool`

HasActiveLink returns a boolean if a field has been set.

### GetCreatedAt

`func (o *WorkspaceOrganization) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *WorkspaceOrganization) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *WorkspaceOrganization) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.


### GetDefaultRegion

`func (o *WorkspaceOrganization) GetDefaultRegion() string`

GetDefaultRegion returns the DefaultRegion field if non-nil, zero value otherwise.

### GetDefaultRegionOk

`func (o *WorkspaceOrganization) GetDefaultRegionOk() (*string, bool)`

GetDefaultRegionOk returns a tuple with the DefaultRegion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefaultRegion

`func (o *WorkspaceOrganization) SetDefaultRegion(v string)`

SetDefaultRegion sets DefaultRegion field to given value.

### HasDefaultRegion

`func (o *WorkspaceOrganization) HasDefaultRegion() bool`

HasDefaultRegion returns a boolean if a field has been set.

### GetDomainVerifications

`func (o *WorkspaceOrganization) GetDomainVerifications() []DomainVerificationStatus`

GetDomainVerifications returns the DomainVerifications field if non-nil, zero value otherwise.

### GetDomainVerificationsOk

`func (o *WorkspaceOrganization) GetDomainVerificationsOk() (*[]DomainVerificationStatus, bool)`

GetDomainVerificationsOk returns a tuple with the DomainVerifications field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDomainVerifications

`func (o *WorkspaceOrganization) SetDomainVerifications(v []DomainVerificationStatus)`

SetDomainVerifications sets DomainVerifications field to given value.

### HasDomainVerifications

`func (o *WorkspaceOrganization) HasDomainVerifications() bool`

HasDomainVerifications returns a boolean if a field has been set.

### GetDomains

`func (o *WorkspaceOrganization) GetDomains() []string`

GetDomains returns the Domains field if non-nil, zero value otherwise.

### GetDomainsOk

`func (o *WorkspaceOrganization) GetDomainsOk() (*[]string, bool)`

GetDomainsOk returns a tuple with the Domains field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDomains

`func (o *WorkspaceOrganization) SetDomains(v []string)`

SetDomains sets Domains field to given value.


### GetId

`func (o *WorkspaceOrganization) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *WorkspaceOrganization) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *WorkspaceOrganization) SetId(v string)`

SetId sets Id field to given value.


### GetLabel

`func (o *WorkspaceOrganization) GetLabel() string`

GetLabel returns the Label field if non-nil, zero value otherwise.

### GetLabelOk

`func (o *WorkspaceOrganization) GetLabelOk() (*string, bool)`

GetLabelOk returns a tuple with the Label field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabel

`func (o *WorkspaceOrganization) SetLabel(v string)`

SetLabel sets Label field to given value.


### GetMaxDomains

`func (o *WorkspaceOrganization) GetMaxDomains() int64`

GetMaxDomains returns the MaxDomains field if non-nil, zero value otherwise.

### GetMaxDomainsOk

`func (o *WorkspaceOrganization) GetMaxDomainsOk() (*int64, bool)`

GetMaxDomainsOk returns a tuple with the MaxDomains field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxDomains

`func (o *WorkspaceOrganization) SetMaxDomains(v int64)`

SetMaxDomains sets MaxDomains field to given value.


### GetProviders

`func (o *WorkspaceOrganization) GetProviders() []string`

GetProviders returns the Providers field if non-nil, zero value otherwise.

### GetProvidersOk

`func (o *WorkspaceOrganization) GetProvidersOk() (*[]string, bool)`

GetProvidersOk returns a tuple with the Providers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProviders

`func (o *WorkspaceOrganization) SetProviders(v []string)`

SetProviders sets Providers field to given value.


### GetSessionLifespan

`func (o *WorkspaceOrganization) GetSessionLifespan() string`

GetSessionLifespan returns the SessionLifespan field if non-nil, zero value otherwise.

### GetSessionLifespanOk

`func (o *WorkspaceOrganization) GetSessionLifespanOk() (*string, bool)`

GetSessionLifespanOk returns a tuple with the SessionLifespan field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSessionLifespan

`func (o *WorkspaceOrganization) SetSessionLifespan(v string)`

SetSessionLifespan sets SessionLifespan field to given value.

### HasSessionLifespan

`func (o *WorkspaceOrganization) HasSessionLifespan() bool`

HasSessionLifespan returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


