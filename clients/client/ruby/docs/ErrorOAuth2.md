# OryClient::ErrorOAuth2

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **error** | **String** | Error  The error code, for example one of the codes defined in RFC 6749 Section 5.2. | [optional] |
| **error_debug** | **String** | Error Debug Information  Ory includes debug information in &#x60;error_description&#x60; when it is configured to share debug messages with clients, and does not return this field. | [optional] |
| **error_description** | **String** | Error Description  A human-readable description of the error, followed by a hint that helps identify its cause. | [optional] |
| **error_hint** | **String** | Error Hint  Helps the user identify the error cause. Ory includes the hint in &#x60;error_description&#x60; and does not return this field. | [optional] |
| **status_code** | **Integer** | HTTP Status Code  Ory sends the status code as the HTTP response status and does not return this field. | [optional] |

## Example

```ruby
require 'ory-client'

instance = OryClient::ErrorOAuth2.new(
  error: invalid_request,
  error_debug: go-jose/go-jose: error in cryptographic primitive,
  error_description: The request is missing a required parameter, includes an invalid parameter value, includes a parameter more than once, or is otherwise malformed. Request parameter &#39;grant_type&#39; is missing,
  error_hint: Request parameter &#39;grant_type&#39; is missing,
  status_code: 400
)
```

