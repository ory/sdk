# FrontdeskOverrideValue


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**additional_price** | **int** |  | [optional] 
**additional_price_unit** | **str** |  | [optional] 
**boolean_usage** | **bool** |  | [optional] 
**included_usage** | **int** |  | [optional] 
**string_usage** | **str** |  | [optional] 

## Example

```python
from ory_client.models.frontdesk_override_value import FrontdeskOverrideValue

# TODO update the JSON string below
json = "{}"
# create an instance of FrontdeskOverrideValue from a JSON string
frontdesk_override_value_instance = FrontdeskOverrideValue.from_json(json)
# print the JSON string representation of the object
print(FrontdeskOverrideValue.to_json())

# convert the object into a dict
frontdesk_override_value_dict = frontdesk_override_value_instance.to_dict()
# create an instance of FrontdeskOverrideValue from a dict
frontdesk_override_value_from_dict = FrontdeskOverrideValue.from_dict(frontdesk_override_value_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


