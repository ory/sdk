# OAuth2ConsentSession

A completed OAuth 2.0 Consent Session.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**consent_request** | [**OAuth2ConsentRequest**](OAuth2ConsentRequest.md) |  | [optional] [default to undefined]
**consent_request_id** | **string** | The ID of the consent request that started this consent session. | [optional] [default to undefined]
**context** | **object** |  | [optional] [default to undefined]
**grant_access_token_audience** | **Array&lt;string&gt;** | Audience Granted  The access token audiences that the end-user approved, including resource URIs. | [optional] [default to undefined]
**grant_scope** | **Array&lt;string&gt;** | Scope Granted  The scopes that the end-user granted to the client. | [optional] [default to undefined]
**handled_at** | **string** |  | [optional] [default to undefined]
**remember** | **boolean** | Remember Consent  Whether Ory reuses this consent for later authorization requests of the same client and end-user. | [optional] [default to undefined]
**remember_for** | **number** | Remember Consent For  How long, in seconds, counted from the start of the authorization request, Ory reuses this consent. &#x60;0&#x60; means no limit. | [optional] [default to undefined]
**session** | [**AcceptOAuth2ConsentRequestSession**](AcceptOAuth2ConsentRequestSession.md) |  | [optional] [default to undefined]

## Example

```typescript
import { OAuth2ConsentSession } from '@ory/client';

const instance: OAuth2ConsentSession = {
    consent_request,
    consent_request_id,
    context,
    grant_access_token_audience,
    grant_scope,
    handled_at,
    remember,
    remember_for,
    session,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
