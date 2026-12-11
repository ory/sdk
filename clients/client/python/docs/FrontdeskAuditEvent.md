# FrontdeskAuditEvent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**attributes** | **Dict[str, str]** |  | 
**name** | **str** |  | 
**timestamp** | **datetime** |  | 

## Example

```python
from ory_client.models.frontdesk_audit_event import FrontdeskAuditEvent

# TODO update the JSON string below
json = "{}"
# create an instance of FrontdeskAuditEvent from a JSON string
frontdesk_audit_event_instance = FrontdeskAuditEvent.from_json(json)
# print the JSON string representation of the object
print(FrontdeskAuditEvent.to_json())

# convert the object into a dict
frontdesk_audit_event_dict = frontdesk_audit_event_instance.to_dict()
# create an instance of FrontdeskAuditEvent from a dict
frontdesk_audit_event_from_dict = FrontdeskAuditEvent.from_dict(frontdesk_audit_event_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


