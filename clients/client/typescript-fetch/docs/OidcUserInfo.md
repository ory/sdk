
# OidcUserInfo

The claims of the ID token issued with the access token. Claims such as `email` or `name` are present only if the consent app sets them in `session.id_token` when it accepts the consent request; they appear here as top-level claims. Ory Hydra returns these claims as the consent app set them and does not validate their format.

## Properties

Name | Type
------------ | -------------
`acr` | string
`amr` | Array&lt;string&gt;
`aud` | Array&lt;string&gt;
`auth_time` | number
`birthdate` | string
`email` | string
`email_verified` | boolean
`family_name` | string
`gender` | string
`given_name` | string
`iat` | number
`iss` | string
`locale` | string
`middle_name` | string
`name` | string
`nickname` | string
`phone_number` | string
`phone_number_verified` | boolean
`picture` | string
`preferred_username` | string
`profile` | string
`rat` | number
`sub` | string
`updated_at` | number
`website` | string
`zoneinfo` | string

## Example

```typescript
import type { OidcUserInfo } from '@ory/client-fetch'

// TODO: Update the object below with actual values
const example = {
  "acr": aal2,
  "amr": ["password","totp"],
  "aud": ["f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c"],
  "auth_time": 1796724900,
  "birthdate": 1990-04-23,
  "email": jane.doe@example.com,
  "email_verified": true,
  "family_name": Doe,
  "gender": female,
  "given_name": Jane,
  "iat": 1796724930,
  "iss": https://{slug}.projects.oryapis.com,
  "locale": en-US,
  "middle_name": Marie,
  "name": Jane Doe,
  "nickname": Janie,
  "phone_number": +14255551212,
  "phone_number_verified": true,
  "picture": https://app.example.com/users/jane.doe/avatar.png,
  "preferred_username": jane.doe,
  "profile": https://app.example.com/users/jane.doe,
  "rat": 1796724890,
  "sub": d7ef54b1-ec15-46e6-bccb-524b82c035e6,
  "updated_at": 1796638530,
  "website": https://jane.example.com,
  "zoneinfo": Europe/Berlin,
} satisfies OidcUserInfo

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as OidcUserInfo
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


