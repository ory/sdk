# Ory.Client.Model.ClientTrustOAuth2JwtGrantIssuer
Trust OAuth2 JWT Bearer Grant Type Issuer Request Body

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ExpiresAt** | **DateTime** | The time when the trust relationship expires. Ory rejects JWT assertions that rely on it after this time. Ory rounds it to whole seconds. | 
**Issuer** | **string** | The issuer of the JWT assertions, matched against their &#x60;iss&#x60; claim. | 
**Jwk** | [**ClientJsonWebKey**](ClientJsonWebKey.md) |  | 
**Scope** | **List&lt;string&gt;** | The scopes that JWT assertions from this issuer may request. A token request for a scope that none of these values allows fails with &#x60;invalid_scope&#x60;. | 
**AllowAnySubject** | **bool** | Whether JWT assertions from this issuer may have any subject. Set either &#x60;subject&#x60; or &#x60;allow_any_subject&#x60;, but not both. | [optional] 
**Subject** | **string** | The subject of the JWT assertions, matched against their &#x60;sub&#x60; claim. Set either &#x60;subject&#x60; or &#x60;allow_any_subject&#x60;, but not both. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

