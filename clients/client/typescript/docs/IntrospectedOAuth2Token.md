# IntrospectedOAuth2Token

The session data of an access or refresh token as specified by [IETF RFC 7662](https://tools.ietf.org/html/rfc7662).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**active** | **boolean** | Whether the presented token is currently active. The specifics of a token\&#39;s \&quot;active\&quot; state will vary depending on the implementation of the authorization server and the information it keeps about its tokens, but a \&quot;true\&quot; value return for the \&quot;active\&quot; property will generally indicate that a given token has been issued by this authorization server, has not been revoked by the resource owner, and is within its given time window of validity (e.g., after its issuance time and before its expiration time). | [default to undefined]
**aud** | **Array&lt;string&gt;** | The token\&#39;s intended audiences. | [optional] [default to undefined]
**client_id** | **string** | The ID of the OAuth 2.0 client that requested this token. | [optional] [default to undefined]
**cnf** | [**IntrospectedOAuth2TokenConfirmation**](IntrospectedOAuth2TokenConfirmation.md) |  | [optional] [default to undefined]
**exp** | **number** | An integer timestamp, measured in the number of seconds since January 1 1970 UTC, indicating when this token will expire. | [optional] [default to undefined]
**ext** | **{ [key: string]: any; }** | The data that the consent app set in &#x60;session.access_token&#x60; when it accepted the consent request. | [optional] [default to undefined]
**iat** | **number** | An integer timestamp, measured in the number of seconds since January 1 1970 UTC, indicating when this token was originally issued. | [optional] [default to undefined]
**iss** | **string** | The URL of the authorization server that issued this token. | [optional] [default to undefined]
**nbf** | **number** | An integer timestamp, measured in the number of seconds since January 1 1970 UTC, indicating when this token becomes valid. | [optional] [default to undefined]
**obfuscated_subject** | **string** | The &#x60;sub&#x60; value of the issued ID token, set when the client uses the \&quot;pairwise\&quot; subject identifier algorithm. | [optional] [default to undefined]
**scope** | **string** | A space-separated list of the scopes associated with this token. | [optional] [default to undefined]
**sub** | **string** | The subject of the token, as defined in JWT [RFC7519]. Usually a machine-readable identifier of the resource owner who authorized this token. For the client credentials grant, it is the client ID. | [optional] [default to undefined]
**token_type** | **string** | The type of the token: &#x60;DPoP&#x60; for a token bound to a DPoP key (RFC 9449), otherwise &#x60;Bearer&#x60;. Compare the value case-insensitively. | [optional] [default to undefined]
**token_use** | **string** | What the token is used as: &#x60;access_token&#x60; or &#x60;refresh_token&#x60;. | [optional] [default to undefined]
**username** | **string** | A human-readable identifier for the resource owner who authorized this token. It is set for tokens issued with the password grant. | [optional] [default to undefined]

## Example

```typescript
import { IntrospectedOAuth2Token } from '@ory/client';

const instance: IntrospectedOAuth2Token = {
    active,
    aud,
    client_id,
    cnf,
    exp,
    ext,
    iat,
    iss,
    nbf,
    obfuscated_subject,
    scope,
    sub,
    token_type,
    token_use,
    username,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
