# FrontdeskChangeResult


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**created** | [**FeatureOverrideRecord**](FeatureOverrideRecord.md) |  | [optional] 
**dry_run** | **bool** |  | 
**effective_after** | [**FrontdeskEffectiveFeatures**](FrontdeskEffectiveFeatures.md) |  | 
**effective_before** | [**FrontdeskEffectiveFeatures**](FrontdeskEffectiveFeatures.md) |  | 
**ended** | [**List[FeatureOverrideRecord]**](FeatureOverrideRecord.md) | Ended holds the rows the change ends, with their new end. | 
**warnings** | **List[str]** |  | 

## Example

```python
from ory_client.models.frontdesk_change_result import FrontdeskChangeResult

# TODO update the JSON string below
json = "{}"
# create an instance of FrontdeskChangeResult from a JSON string
frontdesk_change_result_instance = FrontdeskChangeResult.from_json(json)
# print the JSON string representation of the object
print(FrontdeskChangeResult.to_json())

# convert the object into a dict
frontdesk_change_result_dict = frontdesk_change_result_instance.to_dict()
# create an instance of FrontdeskChangeResult from a dict
frontdesk_change_result_from_dict = FrontdeskChangeResult.from_dict(frontdesk_change_result_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


