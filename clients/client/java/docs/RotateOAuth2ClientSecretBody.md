

# RotateOAuth2ClientSecretBody

Rotate OAuth2 Client Secret Body

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**clientSecret** | **String** | The new client secret. Must be at least 6 bytes long, and no longer than 72 bytes when the server hashes secrets with bcrypt.  If omitted, the server generates a cryptographically random secret. Supply a value only when the secret has to match one already issued elsewhere, such as when replicating a client into a second environment. |  [optional] |



