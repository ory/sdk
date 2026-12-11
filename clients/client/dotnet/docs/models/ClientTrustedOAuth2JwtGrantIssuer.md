# Ory.Client.Model.ClientTrustedOAuth2JwtGrantIssuer
OAuth2 JWT Bearer Grant Type Issuer Trust Relationship

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AllowAnySubject** | **bool** | Whether JWT assertions from this issuer may have any subject. | [optional] 
**CreatedAt** | **DateTime** | The time when the trust relationship was created. | [optional] 
**ExpiresAt** | **DateTime** | The time when the trust relationship expires. Ory rejects JWT assertions that rely on it after this time. | [optional] 
**Id** | **string** | The ID of the trust relationship. | [optional] 
**Issuer** | **string** | The issuer of the JWT assertions, matched against their &#x60;iss&#x60; claim. | [optional] 
**PublicKey** | [**ClientTrustedOAuth2JwtGrantJsonWebKey**](ClientTrustedOAuth2JwtGrantJsonWebKey.md) |  | [optional] 
**Scope** | **List&lt;string&gt;** | The scopes that JWT assertions from this issuer may request. A token request for a scope that none of these values allows fails with &#x60;invalid_scope&#x60;. | [optional] 
**Subject** | **string** | The subject of the JWT assertions, matched against their &#x60;sub&#x60; claim. It is empty when &#x60;allow_any_subject&#x60; is true. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

