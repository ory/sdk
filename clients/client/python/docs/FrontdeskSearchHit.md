# FrontdeskSearchHit


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kind** | **str** | Kind is \&quot;workspace\&quot; or \&quot;subscription\&quot;. | 
**plan** | **str** |  | [optional] 
**status** | **str** |  | [optional] 
**subscription_id** | **str** |  | [optional] 
**workspace_id** | **str** |  | [optional] 
**workspace_name** | **str** |  | [optional] 

## Example

```python
from ory_client.models.frontdesk_search_hit import FrontdeskSearchHit

# TODO update the JSON string below
json = "{}"
# create an instance of FrontdeskSearchHit from a JSON string
frontdesk_search_hit_instance = FrontdeskSearchHit.from_json(json)
# print the JSON string representation of the object
print(FrontdeskSearchHit.to_json())

# convert the object into a dict
frontdesk_search_hit_dict = frontdesk_search_hit_instance.to_dict()
# create an instance of FrontdeskSearchHit from a dict
frontdesk_search_hit_from_dict = FrontdeskSearchHit.from_dict(frontdesk_search_hit_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


