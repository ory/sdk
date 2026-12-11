
# AcceptOAuth2ConsentRequestSession


## Properties

Name | Type
------------ | -------------
`access_token` | any
`id_token` | any

## Example

```typescript
import type { AcceptOAuth2ConsentRequestSession } from '@ory/client-fetch'

// TODO: Update the object below with actual values
const example = {
  "access_token": {"roles":["admin"]},
  "id_token": {"email":"jane.doe@example.com","email_verified":true,"name":"Jane Doe"},
} satisfies AcceptOAuth2ConsentRequestSession

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as AcceptOAuth2ConsentRequestSession
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


