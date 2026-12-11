
# DeviceAuthorization

The response of the OAuth 2.0 device authorization endpoint.

## Properties

Name | Type
------------ | -------------
`device_code` | string
`expires_in` | number
`interval` | number
`user_code` | string
`verification_uri` | string
`verification_uri_complete` | string

## Example

```typescript
import type { DeviceAuthorization } from '@ory/client-fetch'

// TODO: Update the object below with actual values
const example = {
  "device_code": ory_dc_2CA78SQYK2WjMHCBr-7_DTjovrFm87fNDLvqp-ztUYg.XPZ_TUsr9JNvJhls1SB9GyE25QZcBTOT0566wWhAcaI,
  "expires_in": 600,
  "interval": 5,
  "user_code": kT7pGx3M,
  "verification_uri": https://{slug}.projects.oryapis.com/oauth2/device/verify,
  "verification_uri_complete": https://{slug}.projects.oryapis.com/oauth2/device/verify?user_code=kT7pGx3M,
} satisfies DeviceAuthorization

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as DeviceAuthorization
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


