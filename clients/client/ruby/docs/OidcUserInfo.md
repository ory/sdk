# OryClient::OidcUserInfo

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **acr** | **String** | Authentication Context Class Reference that the login app set when it accepted the login request. | [optional] |
| **amr** | **Array&lt;String&gt;** | Authentication Methods References that the login app set when it accepted the login request. | [optional] |
| **aud** | **Array&lt;String&gt;** | Audience of the claims: the OAuth 2.0 client ID the access token was issued to. | [optional] |
| **auth_time** | **Integer** | Time at which the End-User authenticated, in seconds since the Unix epoch. | [optional] |
| **birthdate** | **String** | The End-User&#39;s birthday in the format &#x60;YYYY-MM-DD&#x60;, or &#x60;YYYY&#x60; if only the year is known. The year &#x60;0000&#x60; means that it is omitted. | [optional] |
| **email** | **String** | The End-User&#39;s preferred email address. Don&#39;t rely on it being unique. | [optional] |
| **email_verified** | **Boolean** | True if the End-User&#39;s email address was verified, otherwise false. | [optional] |
| **family_name** | **String** | Surname(s) or last name(s) of the End-User. Note that in some cultures, people can have multiple family names or no family name; all can be present, with the names being separated by space characters. | [optional] |
| **gender** | **String** | The End-User&#39;s gender, for example &#x60;female&#x60; or &#x60;male&#x60;. | [optional] |
| **given_name** | **String** | Given name(s) or first name(s) of the End-User. Note that in some cultures, people can have multiple given names; all can be present, with the names being separated by space characters. | [optional] |
| **iat** | **Integer** | Time at which the ID token was issued, in seconds since the Unix epoch. | [optional] |
| **iss** | **String** | Issuer of the claims. | [optional] |
| **locale** | **String** | The End-User&#39;s locale as a BCP 47 language tag, for example &#x60;en-US&#x60; or &#x60;fr-CA&#x60;. | [optional] |
| **middle_name** | **String** | Middle name(s) of the End-User. Note that in some cultures, people can have multiple middle names; all can be present, with the names being separated by space characters. Also note that in some cultures, middle names are not used. | [optional] |
| **name** | **String** | End-User&#39;s full name in displayable form including all name parts, possibly including titles and suffixes, ordered according to the End-User&#39;s locale and preferences. | [optional] |
| **nickname** | **String** | Casual name of the End-User that may or may not be the same as the given_name. For instance, a nickname value of Mike might be returned alongside a given_name value of Michael. | [optional] |
| **phone_number** | **String** | The End-User&#39;s preferred telephone number, recommended in E.164 format, for example &#x60;+14255551212&#x60;. | [optional] |
| **phone_number_verified** | **Boolean** | True if the End-User&#39;s phone number was verified, otherwise false. | [optional] |
| **picture** | **String** | The URL of an image file with the End-User&#39;s profile picture. | [optional] |
| **preferred_username** | **String** | A shorthand name by which the End-User wishes to be referred to, such as &#x60;janedoe&#x60; or &#x60;j.doe&#x60;. It is not necessarily unique. | [optional] |
| **profile** | **String** | URL of the End-User&#39;s profile page. The contents of this Web page SHOULD be about the End-User. | [optional] |
| **rat** | **Integer** | Time at which the authorization was requested, in seconds since the Unix epoch. | [optional] |
| **sub** | **String** | Identifier for the End-User at the issuer. | [optional] |
| **updated_at** | **Integer** | The time the End-User&#39;s information was last updated, in seconds since the Unix epoch. | [optional] |
| **website** | **String** | URL of the End-User&#39;s Web page or blog. This Web page SHOULD contain information published by the End-User or an organization that the End-User is affiliated with. | [optional] |
| **zoneinfo** | **String** | The End-User&#39;s time zone from the IANA time zone database, for example &#x60;Europe/Paris&#x60; or &#x60;America/Los_Angeles&#x60;. | [optional] |

## Example

```ruby
require 'ory-client'

instance = OryClient::OidcUserInfo.new(
  acr: aal2,
  amr: [&quot;password&quot;,&quot;totp&quot;],
  aud: [&quot;f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c&quot;],
  auth_time: 1796724900,
  birthdate: 1990-04-23,
  email: jane.doe@example.com,
  email_verified: true,
  family_name: Doe,
  gender: female,
  given_name: Jane,
  iat: 1796724930,
  iss: https://{slug}.projects.oryapis.com,
  locale: en-US,
  middle_name: Marie,
  name: Jane Doe,
  nickname: Janie,
  phone_number: +14255551212,
  phone_number_verified: true,
  picture: https://app.example.com/users/jane.doe/avatar.png,
  preferred_username: jane.doe,
  profile: https://app.example.com/users/jane.doe,
  rat: 1796724890,
  sub: d7ef54b1-ec15-46e6-bccb-524b82c035e6,
  updated_at: 1796638530,
  website: https://jane.example.com,
  zoneinfo: Europe/Berlin
)
```

