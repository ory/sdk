# NormalizedProjectRevisionHookRule


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**action** | **string** | The rule\&#39;s action  &#x60;block&#x60; stops the flow, and &#x60;require_aal2&#x60; requires AAL2 to complete the login. &#x60;require_aal2&#x60; is allowed only in a login method\&#39;s &#x60;after&#x60; hooks. block RulesHookRuleActionBlock require_aal2 RulesHookRuleActionRequireAAL2 | [default to undefined]
**condition** | **string** | The rule\&#39;s condition  A CEL expression that evaluates to a bool. | [default to undefined]
**id** | **string** | The rule\&#39;s ID  Names the rule in logs, events, and error messages. | [default to undefined]
**reason** | **string** | The rule\&#39;s reason  A CEL expression that evaluates to the message shown when a &#x60;block&#x60; rule stops the flow. Only &#x60;block&#x60; rules have a reason. | [optional] [default to undefined]

## Example

```typescript
import { NormalizedProjectRevisionHookRule } from '@ory/client';

const instance: NormalizedProjectRevisionHookRule = {
    action,
    condition,
    id,
    reason,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
