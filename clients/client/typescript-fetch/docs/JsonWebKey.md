
# JsonWebKey


## Properties

Name | Type
------------ | -------------
`alg` | string
`crv` | string
`d` | string
`dp` | string
`dq` | string
`e` | string
`k` | string
`kid` | string
`kty` | string
`n` | string
`p` | string
`q` | string
`qi` | string
`use` | string
`x` | string
`x5c` | Array&lt;string&gt;
`x5t` | string
`x5tS256` | string
`x5u` | string
`y` | string

## Example

```typescript
import type { JsonWebKey } from '@ory/client-fetch'

// TODO: Update the object below with actual values
const example = {
  "alg": RS256,
  "crv": P-256,
  "d": null,
  "dp": null,
  "dq": null,
  "e": AQAB,
  "k": null,
  "kid": b2b6c3f1-6e0a-4c4f-8a43-1f8c2d9e7a15,
  "kty": RSA,
  "n": vTqrxUyQPl_20aqf5kXHwDZrel-KovIp8s7ewJod2EXHl8tWlRB3_Rem34KwBfqlKQGp1nqah-51H4Jzruqe0cFP58hPEIt6WqrvnmJCXxnNuIB53iX_uUUXXHDHBeaPCSRoNJzNysjoJ30TIUsKBiirhBa7f235PXbKiHducLevV6PcKxJ5cY8zO286qJLBWSPm-OIevwqsIsSIH44Qtm9sioFikhkbLwoqwWORGAY0nl6XvVOlhADdLjBSqSAeT1FPuCDCnXwzCDR8N9IFB_IjdStFkC-rVt2K5BYfPd0c3yFp_vHR15eRd0zJ8XQ7woBC8Vnsac6Et1pKS59pX6256DPWu8UDdEOolKAPgcd_g2NpA76cAaF_jcT80j9KrEzw8Tv0nJBGesuCjPNjGs_KzdkWTUXt23Hn9QJsdc1MZuaW0iqXBepHYfYoqNelzVte117t4BwVp0kUM6we0IqyXClaZgOI8S-WDBw2_Ovdm8e5NmhYAblEVoygcX8Y46oH6bKiaCQfKCFDMcRgChme7AoE1yZZYsPbaG_3IjPrC4LBMHQw8rM9dWjJ8ImjicvZ1pAm0dx-KHCP3y5PVKrxBDf1zSOsBRkOSjB8TPODnJMz6-jd5hTtZxpZPwPoIdCanTZ3ZD6uRBpTmDwtpRGm63UQs1m5FWPwb0T2IF0,
  "p": null,
  "q": null,
  "qi": null,
  "use": sig,
  "x": f83OJ3D2xF1Bg8vub9tLe1gHMzV76e8Tus9uPHvRVEU,
  "x5c": ["MIIFDTCCAvWgAwIBAgIUczZEJwAiXxL9BB9a6QlUbE4qS9EwDQYJKoZIhvcNAQELBQAwFjEUMBIGA1UEAwwLRXhhbXBsZSBBcHAwHhcNMjYxMjA4MTg0NDM5WhcNMjcxMjA4MTg0NDM5WjAWMRQwEgYDVQQDDAtFeGFtcGxlIEFwcDCCAiIwDQYJKoZIhvcNAQEBBQADggIPADCCAgoCggIBAL06q8VMkD5f9tGqn+ZFx8A2a3pfiqLyKfLO3sCaHdhFx5fLVpUQd/0Xpt+CsAX6pSkBqdZ6mofudR+Cc67qntHBT+fITxCLelqq755iQl8ZzbiAed4l/7lFF1xwxwXmjwkkaDSczcrI6Cd9EyFLCgYoq4QWu39t+T12yoh3bnC3r1ej3CsSeXGPMztvOqiSwVkj5vjiHr8KrCLEiB+OELZvbIqBYpIZGy8KKsFjkRgGNJ5el71TpYQA3S4wUqkgHk9RT7ggwp18Mwg0fDfSBQfyI3UrRZAvq1bdiuQWHz3dHN8haf7x0deXkXdMyfF0O8KAQvFZ7GnOhLdaSkufaV+tuegz1rvFA3RDqJSgD4HHf4NjaQO+nAGhf43E/NI/SqxM8PE79JyQRnrLgozzYxrPys3ZFk1F7dtx5/UCbHXNTGbmltIqlwXqR2H2KKjXpc1bXtde7eAcFadJFDOsHtCKslwpWmYDiPEvlgwcNvzr3ZvHuTZoWAG5RFaMoHF/GOOqB+myomgkHyghQzHEYAoZnuwKBNcmWWLD22hv9yIz6wuCwTB0MPKzPXVoyfCJo4nL2daQJtHcfihwj98uT1Sq8QQ39c0jrAUZDkowfEzzg5yTM+vo3eYU7WcaWT8D6CHQmp02d2Q+rkQaU5g8LaURput1ELNZuRVj8G9E9iBdAgMBAAGjUzBRMB0GA1UdDgQWBBTbYqi4gTHISJmN9WScBwngOu5+iTAfBgNVHSMEGDAWgBTbYqi4gTHISJmN9WScBwngOu5+iTAPBgNVHRMBAf8EBTADAQH/MA0GCSqGSIb3DQEBCwUAA4ICAQBRvmM3vsGWGxZtOw16XYXxkCXEeLwdDInQoUtFDUC1H/rAZ+bIK5VsD9XRTINwP91Ii2VrFsP3NkKVuQS6f4aJLdWn6w5Gz1ECkhYCxibs8B0IwZZTJ74wPhYVupwokHlY+b+ZoFY+xBuDwJxmjuk/HTiMpiUsziOvzqymG5M7D3flTpG0iF17/aqo2SosrU/Y7ehJEEyudJRJspscAOyyL0hmISJpAQsAdUkxzz5UH3lSd6lLLM0aeJJOxmdnXdZZwJuGpq8stUU/3ozhC1XqUVjB72WUgBtoB+3Bpl0fHClycp7nwrFrL3gpPcZFf4PoIYD/HfIyJ+Rvzw/wAUZpNKtQf7E7/lVtwINSn/KdmvLHuTSj3rWk1TNjfK3+gSK+mgEaiGPeAGZ3j/jqlZL83K9mDTCseQcFH9fZzhgGEwoFyz7pTqdJG0SQSjyzazaky2wI+8t6sEOO1GWjAK8KK74DmS96ULvhkRjpOyxJLTt3IA82DXYneIkD5hpgn7Xqd++XSS5PB0JUulBKTdoBngyLHfGdPbzCcokoGd2Yr024ucVhiB5UUXUoDQ0r+0LwqcXUEX4d4GQhj5QlOphiMwGG3Xk80CtpScIeb9CA7LHspCvzqlp/pl2rGszlHmcsRP476GuDANooXCAttvT9FPKXVJVWFFHd+wcM8z1t+A=="],
  "x5t": t3Jm_wH8qL7jiALBGyFbHT965R4,
  "x5tS256": v9Blqs4b95zKtejoZ_ZeShVdwGJalInW-rH-3miqTQ8,
  "x5u": https://app.example.com/.well-known/x509-chain.pem,
  "y": x_FEzRu9m36HLN_tue659LNpXW6pCyStikYjKIWI5a0,
} satisfies JsonWebKey

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as JsonWebKey
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


