# IntrospectedOAuth2Token

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**active** | **bool** | Whether the presented token is currently active. The specifics of a token's \"active\" state will vary depending on the implementation of the authorization server and the information it keeps about its tokens, but a \"true\" value return for the \"active\" property will generally indicate that a given token has been issued by this authorization server, has not been revoked by the resource owner, and is within its given time window of validity (e.g., after its issuance time and before its expiration time). | 
**aud** | Option<**Vec<String>**> | The token's intended audiences. | [optional]
**client_id** | Option<**String**> | The ID of the OAuth 2.0 client that requested this token. | [optional]
**cnf** | Option<[**models::IntrospectedOAuth2TokenConfirmation**](introspectedOAuth2TokenConfirmation.md)> |  | [optional]
**exp** | Option<**i64**> | An integer timestamp, measured in the number of seconds since January 1 1970 UTC, indicating when this token will expire. | [optional]
**ext** | Option<[**std::collections::HashMap<String, serde_json::Value>**](serde_json::Value.md)> | The data that the consent app set in `session.access_token` when it accepted the consent request. | [optional]
**iat** | Option<**i64**> | An integer timestamp, measured in the number of seconds since January 1 1970 UTC, indicating when this token was originally issued. | [optional]
**iss** | Option<**String**> | The URL of the authorization server that issued this token. | [optional]
**nbf** | Option<**i64**> | An integer timestamp, measured in the number of seconds since January 1 1970 UTC, indicating when this token becomes valid. | [optional]
**obfuscated_subject** | Option<**String**> | The `sub` value of the issued ID token, set when the client uses the \"pairwise\" subject identifier algorithm. | [optional]
**scope** | Option<**String**> | A space-separated list of the scopes associated with this token. | [optional]
**sub** | Option<**String**> | The subject of the token, as defined in JWT [RFC7519]. Usually a machine-readable identifier of the resource owner who authorized this token. For the client credentials grant, it is the client ID. | [optional]
**token_type** | Option<**String**> | The type of the token: `DPoP` for a token bound to a DPoP key (RFC 9449), otherwise `Bearer`. Compare the value case-insensitively. | [optional]
**token_use** | Option<**String**> | What the token is used as: `access_token` or `refresh_token`. | [optional]
**username** | Option<**String**> | A human-readable identifier for the resource owner who authorized this token. It is set for tokens issued with the password grant. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


