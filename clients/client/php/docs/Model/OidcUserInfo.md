# # OidcUserInfo

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**acr** | **string** | Authentication Context Class Reference that the login app set when it accepted the login request. | [optional]
**amr** | **string[]** | Authentication Methods References that the login app set when it accepted the login request. | [optional]
**aud** | **string[]** | Audience of the claims: the OAuth 2.0 client ID the access token was issued to. | [optional]
**authTime** | **int** | Time at which the End-User authenticated, in seconds since the Unix epoch. | [optional]
**birthdate** | **string** | The End-User&#39;s birthday in the format &#x60;YYYY-MM-DD&#x60;, or &#x60;YYYY&#x60; if only the year is known. The year &#x60;0000&#x60; means that it is omitted. | [optional]
**email** | **string** | The End-User&#39;s preferred email address. Don&#39;t rely on it being unique. | [optional]
**emailVerified** | **bool** | True if the End-User&#39;s email address was verified, otherwise false. | [optional]
**familyName** | **string** | Surname(s) or last name(s) of the End-User. Note that in some cultures, people can have multiple family names or no family name; all can be present, with the names being separated by space characters. | [optional]
**gender** | **string** | The End-User&#39;s gender, for example &#x60;female&#x60; or &#x60;male&#x60;. | [optional]
**givenName** | **string** | Given name(s) or first name(s) of the End-User. Note that in some cultures, people can have multiple given names; all can be present, with the names being separated by space characters. | [optional]
**iat** | **int** | Time at which the ID token was issued, in seconds since the Unix epoch. | [optional]
**iss** | **string** | Issuer of the claims. | [optional]
**locale** | **string** | The End-User&#39;s locale as a BCP 47 language tag, for example &#x60;en-US&#x60; or &#x60;fr-CA&#x60;. | [optional]
**middleName** | **string** | Middle name(s) of the End-User. Note that in some cultures, people can have multiple middle names; all can be present, with the names being separated by space characters. Also note that in some cultures, middle names are not used. | [optional]
**name** | **string** | End-User&#39;s full name in displayable form including all name parts, possibly including titles and suffixes, ordered according to the End-User&#39;s locale and preferences. | [optional]
**nickname** | **string** | Casual name of the End-User that may or may not be the same as the given_name. For instance, a nickname value of Mike might be returned alongside a given_name value of Michael. | [optional]
**phoneNumber** | **string** | The End-User&#39;s preferred telephone number, recommended in E.164 format, for example &#x60;+14255551212&#x60;. | [optional]
**phoneNumberVerified** | **bool** | True if the End-User&#39;s phone number was verified, otherwise false. | [optional]
**picture** | **string** | The URL of an image file with the End-User&#39;s profile picture. | [optional]
**preferredUsername** | **string** | A shorthand name by which the End-User wishes to be referred to, such as &#x60;janedoe&#x60; or &#x60;j.doe&#x60;. It is not necessarily unique. | [optional]
**profile** | **string** | URL of the End-User&#39;s profile page. The contents of this Web page SHOULD be about the End-User. | [optional]
**rat** | **int** | Time at which the authorization was requested, in seconds since the Unix epoch. | [optional]
**sub** | **string** | Identifier for the End-User at the issuer. | [optional]
**updatedAt** | **int** | The time the End-User&#39;s information was last updated, in seconds since the Unix epoch. | [optional]
**website** | **string** | URL of the End-User&#39;s Web page or blog. This Web page SHOULD contain information published by the End-User or an organization that the End-User is affiliated with. | [optional]
**zoneinfo** | **string** | The End-User&#39;s time zone from the IANA time zone database, for example &#x60;Europe/Paris&#x60; or &#x60;America/Los_Angeles&#x60;. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
