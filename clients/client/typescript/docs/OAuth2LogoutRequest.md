# OAuth2LogoutRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**challenge** | **string** | The logout challenge. Use it to get, accept, or reject the logout request. | [optional] [default to undefined]
**client** | [**OAuth2Client**](OAuth2Client.md) |  | [optional] [default to undefined]
**expires_at** | **string** | The time after which the logout request can no longer be accepted or rejected. | [optional] [default to undefined]
**request_url** | **string** | The path and query of the original logout request. | [optional] [default to undefined]
**requested_at** | **string** | The time at which the logout was requested. | [optional] [default to undefined]
**rp_initiated** | **boolean** | True if a client started the logout and identified itself with an &#x60;id_token_hint&#x60;. False if the end-user opened the logout URL without one. | [optional] [default to undefined]
**sid** | **string** | The ID of the login session to log out. | [optional] [default to undefined]
**subject** | **string** | The user ID of the end-user whose logout was requested. | [optional] [default to undefined]

## Example

```typescript
import { OAuth2LogoutRequest } from '@ory/client';

const instance: OAuth2LogoutRequest = {
    challenge,
    client,
    expires_at,
    request_url,
    requested_at,
    rp_initiated,
    sid,
    subject,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
