# RejectOAuth2Request


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error** | **string** | The error code that the OAuth 2.0 client receives. Use an OAuth 2.0 or OpenID Connect error code, for example &#x60;access_denied&#x60;, &#x60;login_required&#x60;, &#x60;consent_required&#x60;, or &#x60;interaction_required&#x60;.  If empty, Ory uses &#x60;login request denied&#x60; when rejecting a login request and &#x60;consent request denied&#x60; when rejecting a consent request. These defaults aren\&#39;t standard OAuth 2.0 error codes, so set &#x60;error&#x60;, for example to &#x60;access_denied&#x60;, to let clients handle the denial. | [optional] [default to undefined]
**error_debug** | **string** | Technical details for developers. Ory adds them to the &#x60;error_description&#x60; sent to the client only if &#x60;oauth2.expose_internal_errors&#x60; is enabled. In Ory Network, that is the case unless the project uses strict security mode. Don\&#39;t include sensitive information. | [optional] [default to undefined]
**error_description** | **string** | Description of the error in a human readable format. | [optional] [default to undefined]
**error_hint** | **string** | A hint that helps resolve the error. Ory appends it to the &#x60;error_description&#x60; sent to the client. | [optional] [default to undefined]
**status_code** | **number** | The HTTP status code of the error, such as &#x60;401&#x60; or &#x60;403&#x60;. Defaults to &#x60;400&#x60;. | [optional] [default to undefined]

## Example

```typescript
import { RejectOAuth2Request } from '@ory/client';

const instance: RejectOAuth2Request = {
    error,
    error_debug,
    error_description,
    error_hint,
    status_code,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
