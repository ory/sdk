# OAuth2LogoutRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**challenge** | Option<**String**> | The logout challenge. Use it to get, accept, or reject the logout request. | [optional]
**client** | Option<[**models::OAuth2Client**](oAuth2Client.md)> |  | [optional]
**expires_at** | Option<**String**> | The time after which the logout request can no longer be accepted or rejected. | [optional]
**request_url** | Option<**String**> | The path and query of the original logout request. | [optional]
**requested_at** | Option<**String**> | The time at which the logout was requested. | [optional]
**rp_initiated** | Option<**bool**> | True if a client started the logout and identified itself with an `id_token_hint`. False if the end-user opened the logout URL without one. | [optional]
**sid** | Option<**String**> | The ID of the login session to log out. | [optional]
**subject** | Option<**String**> | The user ID of the end-user whose logout was requested. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


