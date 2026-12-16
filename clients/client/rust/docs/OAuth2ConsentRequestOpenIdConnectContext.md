# OAuth2ConsentRequestOpenIdConnectContext

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**acr_values** | Option<**Vec<String>**> | The Authentication Context Class Reference values requested in the OAuth 2.0 authorization request. OpenID Connect defines this parameter to express which level of authentication, such as two-factor authentication, is required.  OpenID Connect defines it as follows: > Requested Authentication Context Class Reference values. Space-separated string that specifies the acr values that the Authorization Server is being requested to use for processing this Authentication Request, with the values appearing in order of preference. The Authentication Context Class satisfied by the authentication performed is returned as the acr Claim Value, as specified in OpenID Connect Core 1.0, Section 2. The acr Claim is requested as a Voluntary Claim by this parameter. | [optional]
**display** | Option<**String**> | How the client asks to display the login and consent screens: `page` for a full page, the default, `popup` for a popup window, `touch` for a touch screen, or `wap` for a feature phone. Your app can also detect the device itself. | [optional]
**id_token_hint_claims** | Option<[**std::collections::HashMap<String, serde_json::Value>**](serde_json::Value.md)> | The claims of the ID token that the client sent in the `id_token_hint` parameter as a hint about the End-User's current or past authenticated session with the client. | [optional]
**login_hint** | Option<**String**> | A hint about the end-user's login identifier, such as an email address or phone number, from the `login_hint` parameter of the authorization request. Use it to prefill the login form. | [optional]
**ui_locales** | Option<**Vec<String>**> | The end-user's preferred languages for the login and consent screens, from the `ui_locales` parameter of the authorization request, as BCP 47 language tags in order of preference. Use the first language that your app supports, and fall back to your default language if it supports none of them. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


