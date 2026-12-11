
# ErrorOAuth2

Error

## Properties

Name | Type
------------ | -------------
`error` | string
`error_debug` | string
`error_description` | string
`error_hint` | string
`status_code` | number

## Example

```typescript
import type { ErrorOAuth2 } from '@ory/client-fetch'

// TODO: Update the object below with actual values
const example = {
  "error": invalid_request,
  "error_debug": go-jose/go-jose: error in cryptographic primitive,
  "error_description": The request is missing a required parameter, includes an invalid parameter value, includes a parameter more than once, or is otherwise malformed. Request parameter 'grant_type' is missing,
  "error_hint": Request parameter 'grant_type' is missing,
  "status_code": 400,
} satisfies ErrorOAuth2

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as ErrorOAuth2
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


