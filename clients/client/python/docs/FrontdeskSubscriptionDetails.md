# FrontdeskSubscriptionDetails


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**effective** | [**FrontdeskEffectiveFeatures**](FrontdeskEffectiveFeatures.md) |  | 
**projects** | [**List[FrontdeskProject]**](FrontdeskProject.md) |  | 
**subscription** | [**FrontdeskSubscription**](FrontdeskSubscription.md) |  | 
**workspaces** | [**List[FrontdeskWorkspace]**](FrontdeskWorkspace.md) |  | 

## Example

```python
from ory_client.models.frontdesk_subscription_details import FrontdeskSubscriptionDetails

# TODO update the JSON string below
json = "{}"
# create an instance of FrontdeskSubscriptionDetails from a JSON string
frontdesk_subscription_details_instance = FrontdeskSubscriptionDetails.from_json(json)
# print the JSON string representation of the object
print(FrontdeskSubscriptionDetails.to_json())

# convert the object into a dict
frontdesk_subscription_details_dict = frontdesk_subscription_details_instance.to_dict()
# create an instance of FrontdeskSubscriptionDetails from a dict
frontdesk_subscription_details_from_dict = FrontdeskSubscriptionDetails.from_dict(frontdesk_subscription_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


