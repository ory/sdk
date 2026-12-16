# NormalizedProjectRevisionHookRule

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**action** | **String** | The rule's action  `block` stops the flow, and `require_aal2` requires AAL2 to complete the login. `require_aal2` is allowed only in a login method's `after` hooks. block RulesHookRuleActionBlock require_aal2 RulesHookRuleActionRequireAAL2 | 
**condition** | **String** | The rule's condition  A CEL expression that evaluates to a bool. | 
**id** | **String** | The rule's ID  Names the rule in logs, events, and error messages. | 
**reason** | Option<**String**> | The rule's reason  A CEL expression that evaluates to the message shown when a `block` rule stops the flow. Only `block` rules have a reason. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


