# FrontdeskEffectiveFeature


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**additional_price** | **int** |  | [optional] 
**additional_price_unit** | **str** |  | [optional] 
**boolean_usage** | **bool** |  | [optional] 
**included_usage** | **int** |  | [optional] 
**source** | **str** | Source tells where the value comes from. In an environment, shared_plan and shared_override mark a shared value that applies because the environment has no value of its own. | 
**string_usage** | **str** |  | [optional] 

## Example

```python
from ory_client.models.frontdesk_effective_feature import FrontdeskEffectiveFeature

# TODO update the JSON string below
json = "{}"
# create an instance of FrontdeskEffectiveFeature from a JSON string
frontdesk_effective_feature_instance = FrontdeskEffectiveFeature.from_json(json)
# print the JSON string representation of the object
print(FrontdeskEffectiveFeature.to_json())

# convert the object into a dict
frontdesk_effective_feature_dict = frontdesk_effective_feature_instance.to_dict()
# create an instance of FrontdeskEffectiveFeature from a dict
frontdesk_effective_feature_from_dict = FrontdeskEffectiveFeature.from_dict(frontdesk_effective_feature_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


