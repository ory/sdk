

# IntrospectedOAuth2Token

The session data of an access or refresh token as specified by [IETF RFC 7662](https://tools.ietf.org/html/rfc7662).

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**active** | **Boolean** | Whether the presented token is currently active. The specifics of a token&#39;s \&quot;active\&quot; state will vary depending on the implementation of the authorization server and the information it keeps about its tokens, but a \&quot;true\&quot; value return for the \&quot;active\&quot; property will generally indicate that a given token has been issued by this authorization server, has not been revoked by the resource owner, and is within its given time window of validity (e.g., after its issuance time and before its expiration time). |  |
|**aud** | **List&lt;String&gt;** | The token&#39;s intended audiences. |  [optional] |
|**clientId** | **String** | The ID of the OAuth 2.0 client that requested this token. |  [optional] |
|**cnf** | [**IntrospectedOAuth2TokenConfirmation**](IntrospectedOAuth2TokenConfirmation.md) |  |  [optional] |
|**exp** | **Long** | An integer timestamp, measured in the number of seconds since January 1 1970 UTC, indicating when this token will expire. |  [optional] |
|**ext** | **Map&lt;String, Object&gt;** | The data that the consent app set in &#x60;session.access_token&#x60; when it accepted the consent request. |  [optional] |
|**iat** | **Long** | An integer timestamp, measured in the number of seconds since January 1 1970 UTC, indicating when this token was originally issued. |  [optional] |
|**iss** | **String** | The URL of the authorization server that issued this token. |  [optional] |
|**nbf** | **Long** | An integer timestamp, measured in the number of seconds since January 1 1970 UTC, indicating when this token becomes valid. |  [optional] |
|**obfuscatedSubject** | **String** | The &#x60;sub&#x60; value of the issued ID token, set when the client uses the \&quot;pairwise\&quot; subject identifier algorithm. |  [optional] |
|**scope** | **String** | A space-separated list of the scopes associated with this token. |  [optional] |
|**sub** | **String** | The subject of the token, as defined in JWT [RFC7519]. Usually a machine-readable identifier of the resource owner who authorized this token. For the client credentials grant, it is the client ID. |  [optional] |
|**tokenType** | **String** | The type of the token: &#x60;DPoP&#x60; for a token bound to a DPoP key (RFC 9449), otherwise &#x60;Bearer&#x60;. Compare the value case-insensitively. |  [optional] |
|**tokenUse** | **String** | What the token is used as: &#x60;access_token&#x60; or &#x60;refresh_token&#x60;. |  [optional] |
|**username** | **String** | A human-readable identifier for the resource owner who authorized this token. It is set for tokens issued with the password grant. |  [optional] |



