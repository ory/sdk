# FrontdeskProject


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**environment** | **str** | Environment is the environment whose features apply to the project. | 
**id** | **str** |  | 
**name** | **str** |  | 
**slug** | **str** |  | 

## Example

```python
from ory_client.models.frontdesk_project import FrontdeskProject

# TODO update the JSON string below
json = "{}"
# create an instance of FrontdeskProject from a JSON string
frontdesk_project_instance = FrontdeskProject.from_json(json)
# print the JSON string representation of the object
print(FrontdeskProject.to_json())

# convert the object into a dict
frontdesk_project_dict = frontdesk_project_instance.to_dict()
# create an instance of FrontdeskProject from a dict
frontdesk_project_from_dict = FrontdeskProject.from_dict(frontdesk_project_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


