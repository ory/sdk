# FrontdeskEffectiveFeatures


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**dev** | [**Dict[str, FrontdeskEffectiveFeature]**](FrontdeskEffectiveFeature.md) |  | 
**prod** | [**Dict[str, FrontdeskEffectiveFeature]**](FrontdeskEffectiveFeature.md) |  | 
**shared** | [**Dict[str, FrontdeskEffectiveFeature]**](FrontdeskEffectiveFeature.md) |  | 
**stage** | [**Dict[str, FrontdeskEffectiveFeature]**](FrontdeskEffectiveFeature.md) |  | 

## Example

```python
from ory_client.models.frontdesk_effective_features import FrontdeskEffectiveFeatures

# TODO update the JSON string below
json = "{}"
# create an instance of FrontdeskEffectiveFeatures from a JSON string
frontdesk_effective_features_instance = FrontdeskEffectiveFeatures.from_json(json)
# print the JSON string representation of the object
print(FrontdeskEffectiveFeatures.to_json())

# convert the object into a dict
frontdesk_effective_features_dict = frontdesk_effective_features_instance.to_dict()
# create an instance of FrontdeskEffectiveFeatures from a dict
frontdesk_effective_features_from_dict = FrontdeskEffectiveFeatures.from_dict(frontdesk_effective_features_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


