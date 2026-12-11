
# OAuth2ConsentRequestOpenIDConnectContext


## Properties

Name | Type
------------ | -------------
`acr_values` | Array&lt;string&gt;
`display` | string
`id_token_hint_claims` | { [key: string]: any; }
`login_hint` | string
`ui_locales` | Array&lt;string&gt;

## Example

```typescript
import type { OAuth2ConsentRequestOpenIDConnectContext } from '@ory/client-fetch'

// TODO: Update the object below with actual values
const example = {
  "acr_values": ["aal2"],
  "display": page,
  "id_token_hint_claims": {"aud":["f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c"],"auth_time":1796724900,"exp":1796728530,"iat":1796724930,"iss":"https://{slug}.projects.oryapis.com","jti":"6b1f3a52-0c9e-4d27-b8a4-3e5f7c9d1b20","rat":1796724890,"sid":"3f1b5d7e-9a2c-4b6d-8e0f-1a3c5e7b9d2f","sub":"d7ef54b1-ec15-46e6-bccb-524b82c035e6"},
  "login_hint": jane.doe@example.com,
  "ui_locales": ["fr-CA","fr","en"],
} satisfies OAuth2ConsentRequestOpenIDConnectContext

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as OAuth2ConsentRequestOpenIDConnectContext
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


