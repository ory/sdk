# AcceptOAuth2ConsentRequestSession

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**access_token** | Option<[**serde_json::Value**](.md)> | Custom claims for the access token and for the tokens that later refresh grants issue. Token introspection returns them in `ext`. If the client uses JWT access tokens, the claims are part of the token, so anyone who has the token can read them. Don't put secrets here. | [optional]
**id_token** | Option<[**serde_json::Value**](.md)> | Custom claims for the OpenID Connect ID token and the userinfo response. Anyone who has the ID token can read them, so don't put secrets here. They can't override standard claims such as `sub`, `iss`, `aud`, `exp`, `acr`, and `amr`. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


