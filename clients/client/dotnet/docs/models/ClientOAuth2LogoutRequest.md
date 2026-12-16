# Ory.Client.Model.ClientOAuth2LogoutRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Challenge** | **string** | The logout challenge. Use it to get, accept, or reject the logout request. | [optional] 
**VarClient** | [**ClientOAuth2Client**](ClientOAuth2Client.md) |  | [optional] 
**ExpiresAt** | **DateTime** | The time after which the logout request can no longer be accepted or rejected. | [optional] 
**RequestUrl** | **string** | The path and query of the original logout request. | [optional] 
**RequestedAt** | **DateTime** | The time at which the logout was requested. | [optional] 
**RpInitiated** | **bool** | True if a client started the logout and identified itself with an &#x60;id_token_hint&#x60;. False if the end-user opened the logout URL without one. | [optional] 
**Sid** | **string** | The ID of the login session to log out. | [optional] 
**Subject** | **string** | The user ID of the end-user whose logout was requested. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

