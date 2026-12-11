# FrontdeskWorkspace


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**name** | **str** |  | 

## Example

```python
from ory_client.models.frontdesk_workspace import FrontdeskWorkspace

# TODO update the JSON string below
json = "{}"
# create an instance of FrontdeskWorkspace from a JSON string
frontdesk_workspace_instance = FrontdeskWorkspace.from_json(json)
# print the JSON string representation of the object
print(FrontdeskWorkspace.to_json())

# convert the object into a dict
frontdesk_workspace_dict = frontdesk_workspace_instance.to_dict()
# create an instance of FrontdeskWorkspace from a dict
frontdesk_workspace_from_dict = FrontdeskWorkspace.from_dict(frontdesk_workspace_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


