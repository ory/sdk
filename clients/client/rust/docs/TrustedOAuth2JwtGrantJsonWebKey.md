# TrustedOAuth2JwtGrantJsonWebKey

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kid** | Option<**String**> | The key ID of the trusted public key. It matches the `kid` header of the JWT assertions it verifies. | [optional]
**set** | Option<**String**> | The JSON Web Key Set that holds the trusted public key. It is always equal to `issuer`. Read the key with the `getJsonWebKey` operation. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


