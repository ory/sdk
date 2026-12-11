

# TrustOAuth2JwtGrantIssuer

Trust OAuth2 JWT Bearer Grant Type Issuer Request Body

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**allowAnySubject** | **Boolean** | Whether JWT assertions from this issuer may have any subject. Set either &#x60;subject&#x60; or &#x60;allow_any_subject&#x60;, but not both. |  [optional] |
|**expiresAt** | **OffsetDateTime** | The time when the trust relationship expires. Ory rejects JWT assertions that rely on it after this time. Ory rounds it to whole seconds. |  |
|**issuer** | **String** | The issuer of the JWT assertions, matched against their &#x60;iss&#x60; claim. |  |
|**jwk** | [**JsonWebKey**](JsonWebKey.md) |  |  |
|**scope** | **List&lt;String&gt;** | The scopes that JWT assertions from this issuer may request. A token request for a scope that none of these values allows fails with &#x60;invalid_scope&#x60;. |  |
|**subject** | **String** | The subject of the JWT assertions, matched against their &#x60;sub&#x60; claim. Set either &#x60;subject&#x60; or &#x60;allow_any_subject&#x60;, but not both. |  [optional] |



