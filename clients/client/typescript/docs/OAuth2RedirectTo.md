# OAuth2RedirectTo

Contains a redirect URL used to complete a login, consent, or logout request.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**redirect_to** | **string** | The URL to redirect the end-user\&#39;s browser to next. | [default to undefined]

## Example

```typescript
import { OAuth2RedirectTo } from '@ory/client';

const instance: OAuth2RedirectTo = {
    redirect_to,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
