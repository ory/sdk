# # TrustedOAuth2JwtGrantIssuer

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**allowAnySubject** | **bool** | Whether JWT assertions from this issuer may have any subject. | [optional]
**createdAt** | **\DateTime** | The time when the trust relationship was created. | [optional]
**expiresAt** | **\DateTime** | The time when the trust relationship expires. Ory rejects JWT assertions that rely on it after this time. | [optional]
**id** | **string** | The ID of the trust relationship. | [optional]
**issuer** | **string** | The issuer of the JWT assertions, matched against their &#x60;iss&#x60; claim. | [optional]
**publicKey** | [**\Ory\Client\Model\TrustedOAuth2JwtGrantJsonWebKey**](TrustedOAuth2JwtGrantJsonWebKey.md) |  | [optional]
**scope** | **string[]** | The scopes that JWT assertions from this issuer may request. A token request for a scope that none of these values allows fails with &#x60;invalid_scope&#x60;. | [optional]
**subject** | **string** | The subject of the JWT assertions, matched against their &#x60;sub&#x60; claim. It is empty when &#x60;allow_any_subject&#x60; is true. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
