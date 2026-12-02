# LoginFlow

This object represents a login flow. A login flow is initiated at the \"Initiate Login API / Browser Flow\" endpoint by a client.  Once a login flow is completed successfully, a session cookie or session token will be issued.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**active** | **string** | The active login method  If set contains the login method used. If the flow is new, it is unset. password CredentialsTypePassword oidc CredentialsTypeOIDC totp CredentialsTypeTOTP lookup_secret CredentialsTypeLookup webauthn CredentialsTypeWebAuthn code CredentialsTypeCodeAuth passkey CredentialsTypePasskey profile CredentialsTypeProfile saml CredentialsTypeSAML deviceauthn CredentialsTypeDeviceAuthn identifier_first CredentialsTypeIdentifierFirst link_recovery CredentialsTypeRecoveryLink is a special credential type linked to the link strategy (recovery flow).  It is not used within the credentials object itself. code_recovery CredentialsTypeRecoveryCode | [optional] [default to undefined]
**created_at** | **string** | CreatedAt is a helper struct field for gobuffalo.pop. | [optional] [default to undefined]
**expires_at** | **string** | ExpiresAt is the time (UTC) when the flow expires. If the user still wishes to log in, a new flow has to be initiated. | [default to undefined]
**id** | **string** | ID represents the flow\&#39;s unique ID. When performing the login flow, this represents the id in the login UI\&#39;s query parameter: http://&lt;selfservice.flows.login.ui_url&gt;/?flow&#x3D;&lt;flow_id&gt; | [default to undefined]
**id_token_nonce** | **string** | IDTokenNonce is the nonce to request an ID token with when the ID token is obtained outside of this flow, for example from the Google or Apple SDK of a native app, and submitted as &#x60;id_token&#x60;. Pass it to the provider unchanged. It is set when a configured social sign-in provider accepts ID tokens. | [optional] [default to undefined]
**identity_schema** | **string** | IdentitySchema optionally holds the ID of the identity schema that is used for this flow. This value can be set by the user when creating the flow and should be retained when the flow is saved or converted to another flow. | [optional] [default to undefined]
**issued_at** | **string** | IssuedAt is the time (UTC) when the flow started. | [default to undefined]
**oauth2_login_challenge** | **string** | Ory OAuth 2.0 Login Challenge.  This value is set using the &#x60;login_challenge&#x60; query parameter of the registration and login endpoints. If set will cooperate with Ory OAuth2 and OpenID to act as an OAuth2 server / OpenID Provider. | [optional] [default to undefined]
**oauth2_login_request** | [**OAuth2LoginRequest**](OAuth2LoginRequest.md) |  | [optional] [default to undefined]
**organization_id** | **string** |  | [optional] [default to undefined]
**refresh** | **boolean** | Refresh stores whether this login flow should enforce re-authentication. | [optional] [default to undefined]
**request_url** | **string** | RequestURL is the initial URL that was requested from Ory Kratos. It can be used to forward information contained in the URL\&#39;s path or query for example. | [default to undefined]
**requested_aal** | [**AuthenticatorAssuranceLevel**](AuthenticatorAssuranceLevel.md) |  | [optional] [default to undefined]
**return_to** | **string** | ReturnTo contains the requested return_to URL. | [optional] [default to undefined]
**session_token_exchange_code** | **string** | SessionTokenExchangeCode holds the secret code that the client can use to retrieve a session token after the login flow has been completed. This is only set if the client has requested a session token exchange code, and if the flow is of type \&quot;api\&quot;, and only on creating the login flow. | [optional] [default to undefined]
**state** | [**LoginFlowState**](LoginFlowState.md) |  | [default to undefined]
**test_context** | [**LoginFlowTestContext**](LoginFlowTestContext.md) |  | [optional] [default to undefined]
**transient_payload** | **object** | TransientPayload is used to pass data from the login to hooks and email templates | [optional] [default to undefined]
**type** | **string** | The flow type can either be &#x60;api&#x60; or &#x60;browser&#x60;. | [default to undefined]
**ui** | [**UiContainer**](UiContainer.md) |  | [default to undefined]
**updated_at** | **string** | UpdatedAt is a helper struct field for gobuffalo.pop. | [optional] [default to undefined]

## Example

```typescript
import { LoginFlow } from '@ory/client';

const instance: LoginFlow = {
    active,
    created_at,
    expires_at,
    id,
    id_token_nonce,
    identity_schema,
    issued_at,
    oauth2_login_challenge,
    oauth2_login_request,
    organization_id,
    refresh,
    request_url,
    requested_aal,
    return_to,
    session_token_exchange_code,
    state,
    test_context,
    transient_payload,
    type,
    ui,
    updated_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
