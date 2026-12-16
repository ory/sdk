# FrontdeskChangeResult


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**created** | [**Array&lt;FeatureOverrideRecord&gt;**](FeatureOverrideRecord.md) |  | [default to undefined]
**dry_run** | **boolean** |  | [default to undefined]
**effective_after** | [**FrontdeskEffectiveFeatures**](FrontdeskEffectiveFeatures.md) |  | [default to undefined]
**effective_before** | [**FrontdeskEffectiveFeatures**](FrontdeskEffectiveFeatures.md) |  | [default to undefined]
**ended** | [**Array&lt;FeatureOverrideRecord&gt;**](FeatureOverrideRecord.md) | Ended holds the rows the change ends, with their new end. | [default to undefined]
**warnings** | **Array&lt;string&gt;** |  | [default to undefined]

## Example

```typescript
import { FrontdeskChangeResult } from '@ory/client';

const instance: FrontdeskChangeResult = {
    created,
    dry_run,
    effective_after,
    effective_before,
    ended,
    warnings,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
