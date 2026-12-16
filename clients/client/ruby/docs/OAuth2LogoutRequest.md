# OryClient::OAuth2LogoutRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **challenge** | **String** | The logout challenge. Use it to get, accept, or reject the logout request. | [optional] |
| **client** | [**OAuth2Client**](OAuth2Client.md) |  | [optional] |
| **expires_at** | **Time** | The time after which the logout request can no longer be accepted or rejected. | [optional] |
| **request_url** | **String** | The path and query of the original logout request. | [optional] |
| **requested_at** | **Time** | The time at which the logout was requested. | [optional] |
| **rp_initiated** | **Boolean** | True if a client started the logout and identified itself with an &#x60;id_token_hint&#x60;. False if the end-user opened the logout URL without one. | [optional] |
| **sid** | **String** | The ID of the login session to log out. | [optional] |
| **subject** | **String** | The user ID of the end-user whose logout was requested. | [optional] |

## Example

```ruby
require 'ory-client'

instance = OryClient::OAuth2LogoutRequest.new(
  challenge: KHlGmYy1En25m1UTuYwwdtIRFq8gHXcdxGDDH79POY220qMiZekUi_IvwVzl8pzK,
  client: null,
  expires_at: 2026-12-08T10:45:30Z,
  request_url: /oauth2/sessions/logout?id_token_hint&#x3D;eyJhbGciOiJSUzI1NiIsImtpZCI6ImIyYjZj…&amp;post_logout_redirect_uri&#x3D;https%3A%2F%2Fapp.example.com%2Flogout%2Fcallback&amp;state&#x3D;af0ifjsldkj,
  requested_at: 2026-12-08T10:15:30Z,
  rp_initiated: true,
  sid: 3f1b5d7e-9a2c-4b6d-8e0f-1a3c5e7b9d2f,
  subject: d7ef54b1-ec15-46e6-bccb-524b82c035e6
)
```

