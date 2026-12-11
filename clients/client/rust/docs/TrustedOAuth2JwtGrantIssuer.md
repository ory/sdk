# TrustedOAuth2JwtGrantIssuer

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**allow_any_subject** | Option<**bool**> | Whether JWT assertions from this issuer may have any subject. | [optional]
**created_at** | Option<**String**> | The time when the trust relationship was created. | [optional]
**expires_at** | Option<**String**> | The time when the trust relationship expires. Ory rejects JWT assertions that rely on it after this time. | [optional]
**id** | Option<**String**> | The ID of the trust relationship. | [optional]
**issuer** | Option<**String**> | The issuer of the JWT assertions, matched against their `iss` claim. | [optional]
**public_key** | Option<[**models::TrustedOAuth2JwtGrantJsonWebKey**](trustedOAuth2JwtGrantJsonWebKey.md)> |  | [optional]
**scope** | Option<**Vec<String>**> | The scopes that JWT assertions from this issuer may request. A token request for a scope that none of these values allows fails with `invalid_scope`. | [optional]
**subject** | Option<**String**> | The subject of the JWT assertions, matched against their `sub` claim. It is empty when `allow_any_subject` is true. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


