# FrontdeskCreateOverridesBody


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**dry_run** | **boolean** |  | [optional] [default to undefined]
**overrides** | [**Array&lt;FrontdeskOverrideInput&gt;**](FrontdeskOverrideInput.md) | Overrides are created together or not at all. A feature and environment must not be listed more than once. | [default to undefined]
**reference** | **string** |  | [default to undefined]
**start** | **string** | Start is when the overrides start, now by default. Overrides for the same feature in different environments start a microsecond apart. | [optional] [default to undefined]

## Example

```typescript
import { FrontdeskCreateOverridesBody } from '@ory/client';

const instance: FrontdeskCreateOverridesBody = {
    dry_run,
    overrides,
    reference,
    start,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
