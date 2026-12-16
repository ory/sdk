# NormalizedProjectRevisionHookRule


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**action** | **str** | The rule&#39;s action  &#x60;block&#x60; stops the flow, and &#x60;require_aal2&#x60; requires AAL2 to complete the login. &#x60;require_aal2&#x60; is allowed only in a login method&#39;s &#x60;after&#x60; hooks. block RulesHookRuleActionBlock require_aal2 RulesHookRuleActionRequireAAL2 | 
**condition** | **str** | The rule&#39;s condition  A CEL expression that evaluates to a bool. | 
**id** | **str** | The rule&#39;s ID  Names the rule in logs, events, and error messages. | 
**reason** | **str** | The rule&#39;s reason  A CEL expression that evaluates to the message shown when a &#x60;block&#x60; rule stops the flow. Only &#x60;block&#x60; rules have a reason. | [optional] 

## Example

```python
from ory_client.models.normalized_project_revision_hook_rule import NormalizedProjectRevisionHookRule

# TODO update the JSON string below
json = "{}"
# create an instance of NormalizedProjectRevisionHookRule from a JSON string
normalized_project_revision_hook_rule_instance = NormalizedProjectRevisionHookRule.from_json(json)
# print the JSON string representation of the object
print(NormalizedProjectRevisionHookRule.to_json())

# convert the object into a dict
normalized_project_revision_hook_rule_dict = normalized_project_revision_hook_rule_instance.to_dict()
# create an instance of NormalizedProjectRevisionHookRule from a dict
normalized_project_revision_hook_rule_from_dict = NormalizedProjectRevisionHookRule.from_dict(normalized_project_revision_hook_rule_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


