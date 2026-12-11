
# TrustedOAuth2JwtGrantJsonWebKey

OAuth2 JWT Bearer Grant Type Issuer Trusted JSON Web Key

## Properties

Name | Type
------------ | -------------
`kid` | string
`set` | string

## Example

```typescript
import type { TrustedOAuth2JwtGrantJsonWebKey } from '@ory/client-fetch'

// TODO: Update the object below with actual values
const example = {
  "kid": b2b6c3f1-6e0a-4c4f-8a43-1f8c2d9e7a15,
  "set": https://jwt-idp.example.com,
} satisfies TrustedOAuth2JwtGrantJsonWebKey

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as TrustedOAuth2JwtGrantJsonWebKey
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


