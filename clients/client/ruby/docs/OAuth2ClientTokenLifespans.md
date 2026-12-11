# OryClient::OAuth2ClientTokenLifespans

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **authorization_code_grant_access_token_lifespan** | **String** | A duration such as &#x60;1h30m&#x60;, &#x60;45m&#x60;, or &#x60;500ms&#x60;, using the units &#x60;ns&#x60;, &#x60;us&#x60;, &#x60;ms&#x60;, &#x60;s&#x60;, &#x60;m&#x60;, and &#x60;h&#x60;. Ory returns &#x60;null&#x60; for a lifespan that uses the server-wide value. | [optional] |
| **authorization_code_grant_id_token_lifespan** | **String** | A duration such as &#x60;1h30m&#x60;, &#x60;45m&#x60;, or &#x60;500ms&#x60;, using the units &#x60;ns&#x60;, &#x60;us&#x60;, &#x60;ms&#x60;, &#x60;s&#x60;, &#x60;m&#x60;, and &#x60;h&#x60;. Ory returns &#x60;null&#x60; for a lifespan that uses the server-wide value. | [optional] |
| **authorization_code_grant_refresh_token_lifespan** | **String** | A duration such as &#x60;1h30m&#x60;, &#x60;45m&#x60;, or &#x60;500ms&#x60;, using the units &#x60;ns&#x60;, &#x60;us&#x60;, &#x60;ms&#x60;, &#x60;s&#x60;, &#x60;m&#x60;, and &#x60;h&#x60;. Ory returns &#x60;null&#x60; for a lifespan that uses the server-wide value. | [optional] |
| **client_credentials_grant_access_token_lifespan** | **String** | A duration such as &#x60;1h30m&#x60;, &#x60;45m&#x60;, or &#x60;500ms&#x60;, using the units &#x60;ns&#x60;, &#x60;us&#x60;, &#x60;ms&#x60;, &#x60;s&#x60;, &#x60;m&#x60;, and &#x60;h&#x60;. Ory returns &#x60;null&#x60; for a lifespan that uses the server-wide value. | [optional] |
| **device_authorization_grant_access_token_lifespan** | **String** | A duration such as &#x60;1h30m&#x60;, &#x60;45m&#x60;, or &#x60;500ms&#x60;, using the units &#x60;ns&#x60;, &#x60;us&#x60;, &#x60;ms&#x60;, &#x60;s&#x60;, &#x60;m&#x60;, and &#x60;h&#x60;. Ory returns &#x60;null&#x60; for a lifespan that uses the server-wide value. | [optional] |
| **device_authorization_grant_id_token_lifespan** | **String** | A duration such as &#x60;1h30m&#x60;, &#x60;45m&#x60;, or &#x60;500ms&#x60;, using the units &#x60;ns&#x60;, &#x60;us&#x60;, &#x60;ms&#x60;, &#x60;s&#x60;, &#x60;m&#x60;, and &#x60;h&#x60;. Ory returns &#x60;null&#x60; for a lifespan that uses the server-wide value. | [optional] |
| **device_authorization_grant_refresh_token_lifespan** | **String** | A duration such as &#x60;1h30m&#x60;, &#x60;45m&#x60;, or &#x60;500ms&#x60;, using the units &#x60;ns&#x60;, &#x60;us&#x60;, &#x60;ms&#x60;, &#x60;s&#x60;, &#x60;m&#x60;, and &#x60;h&#x60;. Ory returns &#x60;null&#x60; for a lifespan that uses the server-wide value. | [optional] |
| **implicit_grant_access_token_lifespan** | **String** | A duration such as &#x60;1h30m&#x60;, &#x60;45m&#x60;, or &#x60;500ms&#x60;, using the units &#x60;ns&#x60;, &#x60;us&#x60;, &#x60;ms&#x60;, &#x60;s&#x60;, &#x60;m&#x60;, and &#x60;h&#x60;. Ory returns &#x60;null&#x60; for a lifespan that uses the server-wide value. | [optional] |
| **implicit_grant_id_token_lifespan** | **String** | A duration such as &#x60;1h30m&#x60;, &#x60;45m&#x60;, or &#x60;500ms&#x60;, using the units &#x60;ns&#x60;, &#x60;us&#x60;, &#x60;ms&#x60;, &#x60;s&#x60;, &#x60;m&#x60;, and &#x60;h&#x60;. Ory returns &#x60;null&#x60; for a lifespan that uses the server-wide value. | [optional] |
| **jwt_bearer_grant_access_token_lifespan** | **String** | A duration such as &#x60;1h30m&#x60;, &#x60;45m&#x60;, or &#x60;500ms&#x60;, using the units &#x60;ns&#x60;, &#x60;us&#x60;, &#x60;ms&#x60;, &#x60;s&#x60;, &#x60;m&#x60;, and &#x60;h&#x60;. Ory returns &#x60;null&#x60; for a lifespan that uses the server-wide value. | [optional] |
| **refresh_token_grant_access_token_lifespan** | **String** | A duration such as &#x60;1h30m&#x60;, &#x60;45m&#x60;, or &#x60;500ms&#x60;, using the units &#x60;ns&#x60;, &#x60;us&#x60;, &#x60;ms&#x60;, &#x60;s&#x60;, &#x60;m&#x60;, and &#x60;h&#x60;. Ory returns &#x60;null&#x60; for a lifespan that uses the server-wide value. | [optional] |
| **refresh_token_grant_id_token_lifespan** | **String** | A duration such as &#x60;1h30m&#x60;, &#x60;45m&#x60;, or &#x60;500ms&#x60;, using the units &#x60;ns&#x60;, &#x60;us&#x60;, &#x60;ms&#x60;, &#x60;s&#x60;, &#x60;m&#x60;, and &#x60;h&#x60;. Ory returns &#x60;null&#x60; for a lifespan that uses the server-wide value. | [optional] |
| **refresh_token_grant_refresh_token_lifespan** | **String** | A duration such as &#x60;1h30m&#x60;, &#x60;45m&#x60;, or &#x60;500ms&#x60;, using the units &#x60;ns&#x60;, &#x60;us&#x60;, &#x60;ms&#x60;, &#x60;s&#x60;, &#x60;m&#x60;, and &#x60;h&#x60;. Ory returns &#x60;null&#x60; for a lifespan that uses the server-wide value. | [optional] |

## Example

```ruby
require 'ory-client'

instance = OryClient::OAuth2ClientTokenLifespans.new(
  authorization_code_grant_access_token_lifespan: 1h0m0s,
  authorization_code_grant_id_token_lifespan: 1h0m0s,
  authorization_code_grant_refresh_token_lifespan: 1h0m0s,
  client_credentials_grant_access_token_lifespan: 1h0m0s,
  device_authorization_grant_access_token_lifespan: 1h0m0s,
  device_authorization_grant_id_token_lifespan: 1h0m0s,
  device_authorization_grant_refresh_token_lifespan: 1h0m0s,
  implicit_grant_access_token_lifespan: 1h0m0s,
  implicit_grant_id_token_lifespan: 1h0m0s,
  jwt_bearer_grant_access_token_lifespan: 1h0m0s,
  refresh_token_grant_access_token_lifespan: 1h0m0s,
  refresh_token_grant_id_token_lifespan: 1h0m0s,
  refresh_token_grant_refresh_token_lifespan: 1h0m0s
)
```

