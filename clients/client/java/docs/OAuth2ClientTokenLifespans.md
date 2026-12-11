

# OAuth2ClientTokenLifespans

Lifespans of different token types issued for this OAuth 2.0 Client. A lifespan that is `null` uses the server-wide lifespan of that token type.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**authorizationCodeGrantAccessTokenLifespan** | **String** | A duration such as &#x60;1h30m&#x60;, &#x60;45m&#x60;, or &#x60;500ms&#x60;, using the units &#x60;ns&#x60;, &#x60;us&#x60;, &#x60;ms&#x60;, &#x60;s&#x60;, &#x60;m&#x60;, and &#x60;h&#x60;. Ory returns &#x60;null&#x60; for a lifespan that uses the server-wide value. |  [optional] |
|**authorizationCodeGrantIdTokenLifespan** | **String** | A duration such as &#x60;1h30m&#x60;, &#x60;45m&#x60;, or &#x60;500ms&#x60;, using the units &#x60;ns&#x60;, &#x60;us&#x60;, &#x60;ms&#x60;, &#x60;s&#x60;, &#x60;m&#x60;, and &#x60;h&#x60;. Ory returns &#x60;null&#x60; for a lifespan that uses the server-wide value. |  [optional] |
|**authorizationCodeGrantRefreshTokenLifespan** | **String** | A duration such as &#x60;1h30m&#x60;, &#x60;45m&#x60;, or &#x60;500ms&#x60;, using the units &#x60;ns&#x60;, &#x60;us&#x60;, &#x60;ms&#x60;, &#x60;s&#x60;, &#x60;m&#x60;, and &#x60;h&#x60;. Ory returns &#x60;null&#x60; for a lifespan that uses the server-wide value. |  [optional] |
|**clientCredentialsGrantAccessTokenLifespan** | **String** | A duration such as &#x60;1h30m&#x60;, &#x60;45m&#x60;, or &#x60;500ms&#x60;, using the units &#x60;ns&#x60;, &#x60;us&#x60;, &#x60;ms&#x60;, &#x60;s&#x60;, &#x60;m&#x60;, and &#x60;h&#x60;. Ory returns &#x60;null&#x60; for a lifespan that uses the server-wide value. |  [optional] |
|**deviceAuthorizationGrantAccessTokenLifespan** | **String** | A duration such as &#x60;1h30m&#x60;, &#x60;45m&#x60;, or &#x60;500ms&#x60;, using the units &#x60;ns&#x60;, &#x60;us&#x60;, &#x60;ms&#x60;, &#x60;s&#x60;, &#x60;m&#x60;, and &#x60;h&#x60;. Ory returns &#x60;null&#x60; for a lifespan that uses the server-wide value. |  [optional] |
|**deviceAuthorizationGrantIdTokenLifespan** | **String** | A duration such as &#x60;1h30m&#x60;, &#x60;45m&#x60;, or &#x60;500ms&#x60;, using the units &#x60;ns&#x60;, &#x60;us&#x60;, &#x60;ms&#x60;, &#x60;s&#x60;, &#x60;m&#x60;, and &#x60;h&#x60;. Ory returns &#x60;null&#x60; for a lifespan that uses the server-wide value. |  [optional] |
|**deviceAuthorizationGrantRefreshTokenLifespan** | **String** | A duration such as &#x60;1h30m&#x60;, &#x60;45m&#x60;, or &#x60;500ms&#x60;, using the units &#x60;ns&#x60;, &#x60;us&#x60;, &#x60;ms&#x60;, &#x60;s&#x60;, &#x60;m&#x60;, and &#x60;h&#x60;. Ory returns &#x60;null&#x60; for a lifespan that uses the server-wide value. |  [optional] |
|**implicitGrantAccessTokenLifespan** | **String** | A duration such as &#x60;1h30m&#x60;, &#x60;45m&#x60;, or &#x60;500ms&#x60;, using the units &#x60;ns&#x60;, &#x60;us&#x60;, &#x60;ms&#x60;, &#x60;s&#x60;, &#x60;m&#x60;, and &#x60;h&#x60;. Ory returns &#x60;null&#x60; for a lifespan that uses the server-wide value. |  [optional] |
|**implicitGrantIdTokenLifespan** | **String** | A duration such as &#x60;1h30m&#x60;, &#x60;45m&#x60;, or &#x60;500ms&#x60;, using the units &#x60;ns&#x60;, &#x60;us&#x60;, &#x60;ms&#x60;, &#x60;s&#x60;, &#x60;m&#x60;, and &#x60;h&#x60;. Ory returns &#x60;null&#x60; for a lifespan that uses the server-wide value. |  [optional] |
|**jwtBearerGrantAccessTokenLifespan** | **String** | A duration such as &#x60;1h30m&#x60;, &#x60;45m&#x60;, or &#x60;500ms&#x60;, using the units &#x60;ns&#x60;, &#x60;us&#x60;, &#x60;ms&#x60;, &#x60;s&#x60;, &#x60;m&#x60;, and &#x60;h&#x60;. Ory returns &#x60;null&#x60; for a lifespan that uses the server-wide value. |  [optional] |
|**refreshTokenGrantAccessTokenLifespan** | **String** | A duration such as &#x60;1h30m&#x60;, &#x60;45m&#x60;, or &#x60;500ms&#x60;, using the units &#x60;ns&#x60;, &#x60;us&#x60;, &#x60;ms&#x60;, &#x60;s&#x60;, &#x60;m&#x60;, and &#x60;h&#x60;. Ory returns &#x60;null&#x60; for a lifespan that uses the server-wide value. |  [optional] |
|**refreshTokenGrantIdTokenLifespan** | **String** | A duration such as &#x60;1h30m&#x60;, &#x60;45m&#x60;, or &#x60;500ms&#x60;, using the units &#x60;ns&#x60;, &#x60;us&#x60;, &#x60;ms&#x60;, &#x60;s&#x60;, &#x60;m&#x60;, and &#x60;h&#x60;. Ory returns &#x60;null&#x60; for a lifespan that uses the server-wide value. |  [optional] |
|**refreshTokenGrantRefreshTokenLifespan** | **String** | A duration such as &#x60;1h30m&#x60;, &#x60;45m&#x60;, or &#x60;500ms&#x60;, using the units &#x60;ns&#x60;, &#x60;us&#x60;, &#x60;ms&#x60;, &#x60;s&#x60;, &#x60;m&#x60;, and &#x60;h&#x60;. Ory returns &#x60;null&#x60; for a lifespan that uses the server-wide value. |  [optional] |



