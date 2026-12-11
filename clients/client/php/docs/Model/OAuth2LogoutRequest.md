# # OAuth2LogoutRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**challenge** | **string** | The logout challenge. Use it to get, accept, or reject the logout request. | [optional]
**client** | [**\Ory\Client\Model\OAuth2Client**](OAuth2Client.md) |  | [optional]
**expiresAt** | **\DateTime** | The time after which the logout request can no longer be accepted or rejected. | [optional]
**requestUrl** | **string** | The path and query of the original logout request. | [optional]
**requestedAt** | **\DateTime** | The time at which the logout was requested. | [optional]
**rpInitiated** | **bool** | True if a relying party (RP), also known as an OAuth 2.0 client, initiated the logout. | [optional]
**sid** | **string** | The ID of the login session to log out. | [optional]
**subject** | **string** | The user ID of the end-user whose logout was requested. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
