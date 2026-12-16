

# OAuth2LogoutRequest


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**challenge** | **String** | The logout challenge. Use it to get, accept, or reject the logout request. |  [optional] |
|**client** | [**OAuth2Client**](OAuth2Client.md) |  |  [optional] |
|**expiresAt** | **OffsetDateTime** | The time after which the logout request can no longer be accepted or rejected. |  [optional] |
|**requestUrl** | **String** | The path and query of the original logout request. |  [optional] |
|**requestedAt** | **OffsetDateTime** | The time at which the logout was requested. |  [optional] |
|**rpInitiated** | **Boolean** | True if a client started the logout and identified itself with an &#x60;id_token_hint&#x60;. False if the end-user opened the logout URL without one. |  [optional] |
|**sid** | **String** | The ID of the login session to log out. |  [optional] |
|**subject** | **String** | The user ID of the end-user whose logout was requested. |  [optional] |



