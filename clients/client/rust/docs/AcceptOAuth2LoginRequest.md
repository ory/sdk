# AcceptOAuth2LoginRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**acr** | Option<**String**> | The Authentication Context Class Reference value of this login, which Ory sets as the `acr` claim of the ID token. Use it to express, for example, that the end-user authenticated with two-factor authentication. Ory doesn't check it against the requested `acr_values`. | [optional]
**amr** | Option<**Vec<String>**> | The Authentication Methods References values of this authentication session: the methods the end-user used to authenticate. For example, if `acr` indicates two-factor authentication, `amr` can express that the end-user used a password and a one-time code. | [optional]
**context** | Option<[**serde_json::Value**](.md)> |  | [optional]
**extend_session_lifespan** | Option<**bool**> | Extend OAuth2 login session lifespan  If true and `skip` is true, Ory extends the existing login session and its cookie to `remember_for` seconds from now, or to the authentication session lifespan if `remember_for` is `0`. Use it, for example, to keep `prompt=none` requests working. If `skip` is false, Ory ignores this field. | [optional]
**force_subject_identifier** | Option<**String**> | The subject identifier that clients with `subject_type: pairwise` receive in the ID token and from the userinfo endpoint, instead of the one Ory computes with the [pairwise identifier algorithm](https://openid.net/specs/openid-connect-core-1_0.html#PairwiseAlg). Access tokens and token introspection keep the real subject. Ory ignores this field for other clients.  Send the same value on every login of this end-user to this client, including when `skip` is true. Otherwise, the end-user's `sub` changes and `id_token_hint` checks can fail. | [optional]
**identity_provider_session_id** | Option<**String**> | The ID of the end-user's session at the identity provider (Ory Kratos). If Ory is configured with the Ory Kratos admin URL, which is always the case in Ory Network, Ory ends this session when the login session ends through OpenID Connect logout or when you revoke the login session by `sid`. Ory stores it only when `skip` is false. | [optional]
**remember** | Option<**bool**> | If true, Ory remembers the login session in a browser cookie. The next authorization request from this browser then returns a login request with `skip` set to true. If false, Ory doesn't set the cookie and ends a login session that the browser already has. Ory ignores this field when `skip` is true. | [optional]
**remember_for** | Option<**i64**> | How long, in seconds, Ory remembers the login session when `remember` is true. If `0`, Ory uses the authentication session lifespan (`ttl.authentication_session`, 30 days by default). Larger values are reduced to that lifespan. When `skip` is true, Ory uses this value only if `extend_session_lifespan` is true. | [optional]
**subject** | **String** | The user ID of the end-user that authenticated. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


