# FrontdeskCreateOverridesBody


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**dry_run** | **bool** |  | [optional] 
**overrides** | [**List[FrontdeskOverrideInput]**](FrontdeskOverrideInput.md) | Overrides are created together or not at all. A feature and environment must not be listed more than once. | 
**reference** | **str** |  | 
**start** | **datetime** | Start is when the overrides start, now by default. Overrides for the same feature in different environments start a microsecond apart. | [optional] 

## Example

```python
from ory_client.models.frontdesk_create_overrides_body import FrontdeskCreateOverridesBody

# TODO update the JSON string below
json = "{}"
# create an instance of FrontdeskCreateOverridesBody from a JSON string
frontdesk_create_overrides_body_instance = FrontdeskCreateOverridesBody.from_json(json)
# print the JSON string representation of the object
print(FrontdeskCreateOverridesBody.to_json())

# convert the object into a dict
frontdesk_create_overrides_body_dict = frontdesk_create_overrides_body_instance.to_dict()
# create an instance of FrontdeskCreateOverridesBody from a dict
frontdesk_create_overrides_body_from_dict = FrontdeskCreateOverridesBody.from_dict(frontdesk_create_overrides_body_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


