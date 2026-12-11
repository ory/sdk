# FrontdeskSubscription


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**current_interval** | **str** |  | 
**current_plan** | **str** |  | 
**id** | **str** |  | 
**interval_changes_to** | **str** |  | [optional] 
**payed_until** | **datetime** |  | 
**plan_changes_at** | **datetime** |  | [optional] 
**plan_changes_to** | **str** |  | [optional] 
**status** | **str** |  | 

## Example

```python
from ory_client.models.frontdesk_subscription import FrontdeskSubscription

# TODO update the JSON string below
json = "{}"
# create an instance of FrontdeskSubscription from a JSON string
frontdesk_subscription_instance = FrontdeskSubscription.from_json(json)
# print the JSON string representation of the object
print(FrontdeskSubscription.to_json())

# convert the object into a dict
frontdesk_subscription_dict = frontdesk_subscription_instance.to_dict()
# create an instance of FrontdeskSubscription from a dict
frontdesk_subscription_from_dict = FrontdeskSubscription.from_dict(frontdesk_subscription_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


