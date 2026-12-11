# TrustOAuth2JwtGrantIssuer

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**allow_any_subject** | Option<**bool**> | Whether JWT assertions from this issuer may have any subject. Set either `subject` or `allow_any_subject`, but not both. | [optional]
**expires_at** | **String** | The time when the trust relationship expires. Ory rejects JWT assertions that rely on it after this time. Ory rounds it to whole seconds. | 
**issuer** | **String** | The issuer of the JWT assertions, matched against their `iss` claim. | 
**jwk** | [**models::JsonWebKey**](jsonWebKey.md) |  | 
**scope** | **Vec<String>** | The scopes that JWT assertions from this issuer may request. A token request for a scope that none of these values allows fails with `invalid_scope`. | 
**subject** | Option<**String**> | The subject of the JWT assertions, matched against their `sub` claim. Set either `subject` or `allow_any_subject`, but not both. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


