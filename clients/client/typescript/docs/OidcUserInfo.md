# OidcUserInfo

The claims of the ID token issued with the access token. Claims such as `email` or `name` are present only if the consent app sets them in `session.id_token` when it accepts the consent request; they appear here as top-level claims. Ory Hydra returns these claims as the consent app set them and does not validate their format.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**acr** | **string** | Authentication Context Class Reference that the login app set when it accepted the login request. | [optional] [default to undefined]
**amr** | **Array&lt;string&gt;** | Authentication Methods References that the login app set when it accepted the login request. | [optional] [default to undefined]
**aud** | **Array&lt;string&gt;** | Audience of the claims: the OAuth 2.0 client ID the access token was issued to. | [optional] [default to undefined]
**auth_time** | **number** | Time at which the End-User authenticated, in seconds since the Unix epoch. | [optional] [default to undefined]
**birthdate** | **string** | The End-User\&#39;s birthday in the format &#x60;YYYY-MM-DD&#x60;, or &#x60;YYYY&#x60; if only the year is known. The year &#x60;0000&#x60; means that it is omitted. | [optional] [default to undefined]
**email** | **string** | The End-User\&#39;s preferred email address. Don\&#39;t rely on it being unique. | [optional] [default to undefined]
**email_verified** | **boolean** | True if the End-User\&#39;s email address was verified, otherwise false. | [optional] [default to undefined]
**family_name** | **string** | Surname(s) or last name(s) of the End-User. Note that in some cultures, people can have multiple family names or no family name; all can be present, with the names being separated by space characters. | [optional] [default to undefined]
**gender** | **string** | The End-User\&#39;s gender, for example &#x60;female&#x60; or &#x60;male&#x60;. | [optional] [default to undefined]
**given_name** | **string** | Given name(s) or first name(s) of the End-User. Note that in some cultures, people can have multiple given names; all can be present, with the names being separated by space characters. | [optional] [default to undefined]
**iat** | **number** | Time at which the ID token was issued, in seconds since the Unix epoch. | [optional] [default to undefined]
**iss** | **string** | Issuer of the claims. | [optional] [default to undefined]
**locale** | **string** | The End-User\&#39;s locale as a BCP 47 language tag, for example &#x60;en-US&#x60; or &#x60;fr-CA&#x60;. | [optional] [default to undefined]
**middle_name** | **string** | Middle name(s) of the End-User. Note that in some cultures, people can have multiple middle names; all can be present, with the names being separated by space characters. Also note that in some cultures, middle names are not used. | [optional] [default to undefined]
**name** | **string** | End-User\&#39;s full name in displayable form including all name parts, possibly including titles and suffixes, ordered according to the End-User\&#39;s locale and preferences. | [optional] [default to undefined]
**nickname** | **string** | Casual name of the End-User that may or may not be the same as the given_name. For instance, a nickname value of Mike might be returned alongside a given_name value of Michael. | [optional] [default to undefined]
**phone_number** | **string** | The End-User\&#39;s preferred telephone number, recommended in E.164 format, for example &#x60;+14255551212&#x60;. | [optional] [default to undefined]
**phone_number_verified** | **boolean** | True if the End-User\&#39;s phone number was verified, otherwise false. | [optional] [default to undefined]
**picture** | **string** | The URL of an image file with the End-User\&#39;s profile picture. | [optional] [default to undefined]
**preferred_username** | **string** | A shorthand name by which the End-User wishes to be referred to, such as &#x60;janedoe&#x60; or &#x60;j.doe&#x60;. It is not necessarily unique. | [optional] [default to undefined]
**profile** | **string** | URL of the End-User\&#39;s profile page. The contents of this Web page SHOULD be about the End-User. | [optional] [default to undefined]
**rat** | **number** | Time at which the authorization was requested, in seconds since the Unix epoch. | [optional] [default to undefined]
**sub** | **string** | Identifier for the End-User at the issuer. | [optional] [default to undefined]
**updated_at** | **number** | The time the End-User\&#39;s information was last updated, in seconds since the Unix epoch. | [optional] [default to undefined]
**website** | **string** | URL of the End-User\&#39;s Web page or blog. This Web page SHOULD contain information published by the End-User or an organization that the End-User is affiliated with. | [optional] [default to undefined]
**zoneinfo** | **string** | The End-User\&#39;s time zone from the IANA time zone database, for example &#x60;Europe/Paris&#x60; or &#x60;America/Los_Angeles&#x60;. | [optional] [default to undefined]

## Example

```typescript
import { OidcUserInfo } from '@ory/client';

const instance: OidcUserInfo = {
    acr,
    amr,
    aud,
    auth_time,
    birthdate,
    email,
    email_verified,
    family_name,
    gender,
    given_name,
    iat,
    iss,
    locale,
    middle_name,
    name,
    nickname,
    phone_number,
    phone_number_verified,
    picture,
    preferred_username,
    profile,
    rat,
    sub,
    updated_at,
    website,
    zoneinfo,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
