# OAuth2ConsentRequestOpenIDConnectContext


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**acr_values** | **Array&lt;string&gt;** | The Authentication Context Class Reference values requested in the OAuth 2.0 authorization request. OpenID Connect defines this parameter to express which level of authentication, such as two-factor authentication, is required.  OpenID Connect defines it as follows: &gt; Requested Authentication Context Class Reference values. Space-separated string that specifies the acr values that the Authorization Server is being requested to use for processing this Authentication Request, with the values appearing in order of preference. The Authentication Context Class satisfied by the authentication performed is returned as the acr Claim Value, as specified in OpenID Connect Core 1.0, Section 2. The acr Claim is requested as a Voluntary Claim by this parameter. | [optional] [default to undefined]
**display** | **string** | How the client asks to display the login and consent screens: &#x60;page&#x60; for a full page, the default, &#x60;popup&#x60; for a popup window, &#x60;touch&#x60; for a touch screen, or &#x60;wap&#x60; for a feature phone. Your app can also detect the device itself. | [optional] [default to undefined]
**id_token_hint_claims** | **{ [key: string]: any; }** | The claims of the ID token that the client sent in the &#x60;id_token_hint&#x60; parameter as a hint about the End-User\&#39;s current or past authenticated session with the client. | [optional] [default to undefined]
**login_hint** | **string** | A hint about the end-user\&#39;s login identifier, such as an email address or phone number, from the &#x60;login_hint&#x60; parameter of the authorization request. Use it to prefill the login form. | [optional] [default to undefined]
**ui_locales** | **Array&lt;string&gt;** | The end-user\&#39;s preferred languages for the login and consent screens, from the &#x60;ui_locales&#x60; parameter of the authorization request, as BCP 47 language tags in order of preference. Use the first language that your app supports, and fall back to your default language if it supports none of them. | [optional] [default to undefined]

## Example

```typescript
import { OAuth2ConsentRequestOpenIDConnectContext } from '@ory/client';

const instance: OAuth2ConsentRequestOpenIDConnectContext = {
    acr_values,
    display,
    id_token_hint_claims,
    login_hint,
    ui_locales,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
