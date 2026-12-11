

# TrustedOAuth2JwtGrantIssuer

OAuth2 JWT Bearer Grant Type Issuer Trust Relationship

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**allowAnySubject** | **Boolean** | Whether JWT assertions from this issuer may have any subject. |  [optional] |
|**createdAt** | **OffsetDateTime** | The time when the trust relationship was created. |  [optional] |
|**expiresAt** | **OffsetDateTime** | The time when the trust relationship expires. Ory rejects JWT assertions that rely on it after this time. |  [optional] |
|**id** | **String** | The ID of the trust relationship. |  [optional] |
|**issuer** | **String** | The issuer of the JWT assertions, matched against their &#x60;iss&#x60; claim. |  [optional] |
|**publicKey** | [**TrustedOAuth2JwtGrantJsonWebKey**](TrustedOAuth2JwtGrantJsonWebKey.md) |  |  [optional] |
|**scope** | **List&lt;String&gt;** | The scopes that JWT assertions from this issuer may request. A token request for a scope that none of these values allows fails with &#x60;invalid_scope&#x60;. |  [optional] |
|**subject** | **String** | The subject of the JWT assertions, matched against their &#x60;sub&#x60; claim. It is empty when &#x60;allow_any_subject&#x60; is true. |  [optional] |



