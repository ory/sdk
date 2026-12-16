# OryClient::ErrorOAuth2

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **error** | **String** | The error code. The OAuth 2.0 and OpenID Connect endpoints return these codes:  - &#x60;invalid_request&#x60;: A parameter is missing, invalid, or repeated, or the grant type is unknown. - &#x60;invalid_client&#x60;: Client authentication failed, for example because the client is unknown or its secret is wrong. - &#x60;invalid_grant&#x60;: The authorization code, refresh token, device code, or assertion is invalid, expired, revoked, or was issued to another client. - &#x60;unauthorized_client&#x60;: The client is not allowed to use the grant type. - &#x60;invalid_scope&#x60;: The client is not allowed to request a scope. - &#x60;invalid_target&#x60;: A requested resource is not allowed. - &#x60;access_denied&#x60;: The end-user or a webhook denied the request. - &#x60;scope_not_granted&#x60;: The authorization does not include a scope that the request needs, such as &#x60;offline_access&#x60; for a refresh. - &#x60;authorization_pending&#x60; and &#x60;expired_token&#x60;: The end-user has not finished the device authorization yet, or the device code expired. - &#x60;request_unauthorized&#x60;: The access token or other credentials are missing or invalid, or a login, consent, or logout challenge expired. - &#x60;server_error&#x60; and &#x60;temporarily_unavailable&#x60;: Ory could not handle the request. Retry it later.  The client endpoints return &#x60;invalid_client_metadata&#x60; and &#x60;invalid_redirect_uri&#x60; for invalid client settings. Some admin API errors carry a short message instead of a code, such as &#x60;Not Found&#x60; or &#x60;Unable to locate the resource&#x60;. | [optional] |
| **error_debug** | **String** | Ory includes debug information in &#x60;error_description&#x60; when it is configured to share debug messages with clients, and does not return this field. | [optional] |
| **error_description** | **String** | A human-readable description of the error. It can end with a hint about the cause. The wording can change, so don&#39;t parse it. | [optional] |
| **error_hint** | **String** | Ory includes the hint in &#x60;error_description&#x60; and does not return this field. | [optional] |
| **status_code** | **Integer** | Ory sends the status code as the HTTP response status and does not return this field. | [optional] |

## Example

```ruby
require 'ory-client'

instance = OryClient::ErrorOAuth2.new(
  error: invalid_request,
  error_debug: null,
  error_description: The request is missing a required parameter, includes an invalid parameter value, includes a parameter more than once, or is otherwise malformed. Request parameter &#39;grant_type&#39; is missing,
  error_hint: null,
  status_code: null
)
```

