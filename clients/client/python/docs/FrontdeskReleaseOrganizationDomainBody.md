# FrontdeskReleaseOrganizationDomainBody


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain** | **str** | Domain is the SSO domain to remove from the workspace&#39;s organization. | 
**reference** | **str** |  | 

## Example

```python
from ory_client.models.frontdesk_release_organization_domain_body import FrontdeskReleaseOrganizationDomainBody

# TODO update the JSON string below
json = "{}"
# create an instance of FrontdeskReleaseOrganizationDomainBody from a JSON string
frontdesk_release_organization_domain_body_instance = FrontdeskReleaseOrganizationDomainBody.from_json(json)
# print the JSON string representation of the object
print(FrontdeskReleaseOrganizationDomainBody.to_json())

# convert the object into a dict
frontdesk_release_organization_domain_body_dict = frontdesk_release_organization_domain_body_instance.to_dict()
# create an instance of FrontdeskReleaseOrganizationDomainBody from a dict
frontdesk_release_organization_domain_body_from_dict = FrontdeskReleaseOrganizationDomainBody.from_dict(frontdesk_release_organization_domain_body_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


