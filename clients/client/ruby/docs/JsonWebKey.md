# OryClient::JsonWebKey

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **alg** | **String** | The \&quot;alg\&quot; (algorithm) parameter identifies the algorithm intended for use with the key, as registered in the IANA \&quot;JSON Web Signature and Encryption Algorithms\&quot; registry established by [JWA](https://datatracker.ietf.org/doc/html/rfc7518). |  |
| **crv** | **String** | The curve of an EC key (&#x60;P-256&#x60;, &#x60;P-384&#x60;, or &#x60;P-521&#x60;) or of an OKP key (&#x60;Ed25519&#x60;). | [optional] |
| **d** | **String** | The private exponent of an RSA key, or the private key of an EC or OKP key, base64url-encoded. Present only in private keys. | [optional] |
| **dp** | **String** | The first factor CRT exponent of an RSA private key, base64url-encoded. | [optional] |
| **dq** | **String** | The second factor CRT exponent of an RSA private key, base64url-encoded. | [optional] |
| **e** | **String** | The exponent of an RSA public key, base64url-encoded. | [optional] |
| **k** | **String** | The secret of a symmetric (&#x60;oct&#x60;) key, base64url-encoded. | [optional] |
| **kid** | **String** | The \&quot;kid\&quot; (key ID) parameter is used to match a specific key.  This is used, for instance, to choose among a set of keys within a JWK Set during key rollover.  The structure of the \&quot;kid\&quot; value is unspecified.  When \&quot;kid\&quot; values are used within a JWK Set, different keys within the JWK Set SHOULD use distinct \&quot;kid\&quot; values.  (One example in which different keys might use the same \&quot;kid\&quot; value is if they have different \&quot;kty\&quot; (key type) values but are considered to be equivalent alternatives by the application using them.)  The \&quot;kid\&quot; value is a case-sensitive string. |  |
| **kty** | **String** | The \&quot;kty\&quot; (key type) parameter identifies the cryptographic algorithm family used with the key: \&quot;RSA\&quot;, \&quot;EC\&quot;, \&quot;OKP\&quot; (EdDSA), or \&quot;oct\&quot; (symmetric keys), as registered in the IANA \&quot;JSON Web Key Types\&quot; registry established by [JWA](https://datatracker.ietf.org/doc/html/rfc7518). The value is case-sensitive. |  |
| **n** | **String** | The modulus of an RSA public key, base64url-encoded. | [optional] |
| **p** | **String** | The first prime factor of an RSA private key, base64url-encoded. | [optional] |
| **q** | **String** | The second prime factor of an RSA private key, base64url-encoded. | [optional] |
| **qi** | **String** | The first CRT coefficient of an RSA private key, base64url-encoded. | [optional] |
| **use** | **String** | The \&quot;public key use\&quot; identifies the intended use of the public key. The \&quot;use\&quot; parameter is employed to indicate whether a public key is used for encrypting data or verifying the signature on data. Values are commonly \&quot;sig\&quot; (signature) or \&quot;enc\&quot; (encryption). |  |
| **x** | **String** | The x coordinate of an EC public key, or the public key of an OKP key, base64url-encoded. | [optional] |
| **x5c** | **Array&lt;String&gt;** | The \&quot;x5c\&quot; (X.509 certificate chain) parameter contains a chain of one or more PKIX certificates [RFC5280].  The certificate chain is represented as a JSON array of certificate value strings.  Each string in the array is a base64-encoded (Section 4 of [RFC4648] -- not base64url-encoded) DER [ITU.X690.1994] PKIX certificate value. The PKIX certificate containing the key value MUST be the first certificate. | [optional] |
| **x5t** | **String** | The base64url-encoded SHA-1 thumbprint of the X.509 certificate of the key. | [optional] |
| **x5t_s256** | **String** | The base64url-encoded SHA-256 thumbprint of the X.509 certificate of the key. | [optional] |
| **x5u** | **String** | The URL of the X.509 certificate chain of the key. | [optional] |
| **y** | **String** | The y coordinate of an EC public key, base64url-encoded. | [optional] |

## Example

```ruby
require 'ory-client'

instance = OryClient::JsonWebKey.new(
  alg: RS256,
  crv: P-256,
  d: null,
  dp: null,
  dq: null,
  e: AQAB,
  k: null,
  kid: b2b6c3f1-6e0a-4c4f-8a43-1f8c2d9e7a15,
  kty: RSA,
  n: vTqrxUyQPl_20aqf5kXHwDZrel-KovIp8s7ewJod2EXHl8tWlRB3_Rem34KwBfqlKQGp1nqah-51H4Jzruqe0cFP58hPEIt6WqrvnmJCXxnNuIB53iX_uUUXXHDHBeaPCSRoNJzNysjoJ30TIUsKBiirhBa7f235PXbKiHducLevV6PcKxJ5cY8zO286qJLBWSPm-OIevwqsIsSIH44Qtm9sioFikhkbLwoqwWORGAY0nl6XvVOlhADdLjBSqSAeT1FPuCDCnXwzCDR8N9IFB_IjdStFkC-rVt2K5BYfPd0c3yFp_vHR15eRd0zJ8XQ7woBC8Vnsac6Et1pKS59pX6256DPWu8UDdEOolKAPgcd_g2NpA76cAaF_jcT80j9KrEzw8Tv0nJBGesuCjPNjGs_KzdkWTUXt23Hn9QJsdc1MZuaW0iqXBepHYfYoqNelzVte117t4BwVp0kUM6we0IqyXClaZgOI8S-WDBw2_Ovdm8e5NmhYAblEVoygcX8Y46oH6bKiaCQfKCFDMcRgChme7AoE1yZZYsPbaG_3IjPrC4LBMHQw8rM9dWjJ8ImjicvZ1pAm0dx-KHCP3y5PVKrxBDf1zSOsBRkOSjB8TPODnJMz6-jd5hTtZxpZPwPoIdCanTZ3ZD6uRBpTmDwtpRGm63UQs1m5FWPwb0T2IF0,
  p: null,
  q: null,
  qi: null,
  use: sig,
  x: f83OJ3D2xF1Bg8vub9tLe1gHMzV76e8Tus9uPHvRVEU,
  x5c: [&quot;MIIFDTCCAvWgAwIBAgIUczZEJwAiXxL9BB9a6QlUbE4qS9EwDQYJKoZIhvcNAQELBQAwFjEUMBIGA1UEAwwLRXhhbXBsZSBBcHAwHhcNMjYxMjA4MTg0NDM5WhcNMjcxMjA4MTg0NDM5WjAWMRQwEgYDVQQDDAtFeGFtcGxlIEFwcDCCAiIwDQYJKoZIhvcNAQEBBQADggIPADCCAgoCggIBAL06q8VMkD5f9tGqn+ZFx8A2a3pfiqLyKfLO3sCaHdhFx5fLVpUQd/0Xpt+CsAX6pSkBqdZ6mofudR+Cc67qntHBT+fITxCLelqq755iQl8ZzbiAed4l/7lFF1xwxwXmjwkkaDSczcrI6Cd9EyFLCgYoq4QWu39t+T12yoh3bnC3r1ej3CsSeXGPMztvOqiSwVkj5vjiHr8KrCLEiB+OELZvbIqBYpIZGy8KKsFjkRgGNJ5el71TpYQA3S4wUqkgHk9RT7ggwp18Mwg0fDfSBQfyI3UrRZAvq1bdiuQWHz3dHN8haf7x0deXkXdMyfF0O8KAQvFZ7GnOhLdaSkufaV+tuegz1rvFA3RDqJSgD4HHf4NjaQO+nAGhf43E/NI/SqxM8PE79JyQRnrLgozzYxrPys3ZFk1F7dtx5/UCbHXNTGbmltIqlwXqR2H2KKjXpc1bXtde7eAcFadJFDOsHtCKslwpWmYDiPEvlgwcNvzr3ZvHuTZoWAG5RFaMoHF/GOOqB+myomgkHyghQzHEYAoZnuwKBNcmWWLD22hv9yIz6wuCwTB0MPKzPXVoyfCJo4nL2daQJtHcfihwj98uT1Sq8QQ39c0jrAUZDkowfEzzg5yTM+vo3eYU7WcaWT8D6CHQmp02d2Q+rkQaU5g8LaURput1ELNZuRVj8G9E9iBdAgMBAAGjUzBRMB0GA1UdDgQWBBTbYqi4gTHISJmN9WScBwngOu5+iTAfBgNVHSMEGDAWgBTbYqi4gTHISJmN9WScBwngOu5+iTAPBgNVHRMBAf8EBTADAQH/MA0GCSqGSIb3DQEBCwUAA4ICAQBRvmM3vsGWGxZtOw16XYXxkCXEeLwdDInQoUtFDUC1H/rAZ+bIK5VsD9XRTINwP91Ii2VrFsP3NkKVuQS6f4aJLdWn6w5Gz1ECkhYCxibs8B0IwZZTJ74wPhYVupwokHlY+b+ZoFY+xBuDwJxmjuk/HTiMpiUsziOvzqymG5M7D3flTpG0iF17/aqo2SosrU/Y7ehJEEyudJRJspscAOyyL0hmISJpAQsAdUkxzz5UH3lSd6lLLM0aeJJOxmdnXdZZwJuGpq8stUU/3ozhC1XqUVjB72WUgBtoB+3Bpl0fHClycp7nwrFrL3gpPcZFf4PoIYD/HfIyJ+Rvzw/wAUZpNKtQf7E7/lVtwINSn/KdmvLHuTSj3rWk1TNjfK3+gSK+mgEaiGPeAGZ3j/jqlZL83K9mDTCseQcFH9fZzhgGEwoFyz7pTqdJG0SQSjyzazaky2wI+8t6sEOO1GWjAK8KK74DmS96ULvhkRjpOyxJLTt3IA82DXYneIkD5hpgn7Xqd++XSS5PB0JUulBKTdoBngyLHfGdPbzCcokoGd2Yr024ucVhiB5UUXUoDQ0r+0LwqcXUEX4d4GQhj5QlOphiMwGG3Xk80CtpScIeb9CA7LHspCvzqlp/pl2rGszlHmcsRP476GuDANooXCAttvT9FPKXVJVWFFHd+wcM8z1t+A&#x3D;&#x3D;&quot;],
  x5t: t3Jm_wH8qL7jiALBGyFbHT965R4,
  x5t_s256: v9Blqs4b95zKtejoZ_ZeShVdwGJalInW-rH-3miqTQ8,
  x5u: https://app.example.com/.well-known/x509-chain.pem,
  y: x_FEzRu9m36HLN_tue659LNpXW6pCyStikYjKIWI5a0
)
```

