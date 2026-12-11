# Ory.Client.Model.ClientAcceptOAuth2ConsentRequestSession

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AccessToken** | **Object** | Custom claims for the access token and for the tokens that later refresh grants issue. Token introspection returns them in &#x60;ext&#x60;. If the client uses JWT access tokens, the claims are part of the token, so anyone who has the token can read them. Don&#39;t put secrets here. | [optional] 
**IdToken** | **Object** | Custom claims for the OpenID Connect ID token and the userinfo response. Anyone who has the ID token can read them, so don&#39;t put secrets here. They can&#39;t override standard claims such as &#x60;sub&#x60;, &#x60;iss&#x60;, &#x60;aud&#x60;, &#x60;exp&#x60;, &#x60;acr&#x60;, and &#x60;amr&#x60;. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

