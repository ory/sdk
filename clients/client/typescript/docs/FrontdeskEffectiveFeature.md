# FrontdeskEffectiveFeature


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**additional_price** | **number** |  | [optional] [default to undefined]
**additional_price_unit** | **string** |  | [optional] [default to undefined]
**boolean_usage** | **boolean** |  | [optional] [default to undefined]
**included_usage** | **number** |  | [optional] [default to undefined]
**source** | **string** | Source tells where the value comes from. In an environment, shared_plan and shared_override mark a shared value that applies because the environment has no value of its own. | [default to undefined]
**string_usage** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { FrontdeskEffectiveFeature } from '@ory/client';

const instance: FrontdeskEffectiveFeature = {
    additional_price,
    additional_price_unit,
    boolean_usage,
    included_usage,
    source,
    string_usage,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
