# OidcUserInfo

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**acr** | Option<**String**> | Authentication Context Class Reference that the login app set when it accepted the login request. | [optional]
**amr** | Option<**Vec<String>**> | Authentication Methods References that the login app set when it accepted the login request. | [optional]
**aud** | Option<**Vec<String>**> | Audience of the claims: the OAuth 2.0 client ID the access token was issued to. | [optional]
**auth_time** | Option<**i64**> | Time at which the End-User authenticated, in seconds since the Unix epoch. | [optional]
**birthdate** | Option<**String**> | The End-User's birthday in the format `YYYY-MM-DD`, or `YYYY` if only the year is known. The year `0000` means that it is omitted. | [optional]
**email** | Option<**String**> | The End-User's preferred email address. Don't rely on it being unique. | [optional]
**email_verified** | Option<**bool**> | True if the End-User's email address was verified, otherwise false. | [optional]
**family_name** | Option<**String**> | Surname(s) or last name(s) of the End-User. Note that in some cultures, people can have multiple family names or no family name; all can be present, with the names being separated by space characters. | [optional]
**gender** | Option<**String**> | The End-User's gender, for example `female` or `male`. | [optional]
**given_name** | Option<**String**> | Given name(s) or first name(s) of the End-User. Note that in some cultures, people can have multiple given names; all can be present, with the names being separated by space characters. | [optional]
**iat** | Option<**i64**> | Time at which the ID token was issued, in seconds since the Unix epoch. | [optional]
**iss** | Option<**String**> | Issuer of the claims. | [optional]
**locale** | Option<**String**> | The End-User's locale as a BCP 47 language tag, for example `en-US` or `fr-CA`. | [optional]
**middle_name** | Option<**String**> | Middle name(s) of the End-User. Note that in some cultures, people can have multiple middle names; all can be present, with the names being separated by space characters. Also note that in some cultures, middle names are not used. | [optional]
**name** | Option<**String**> | End-User's full name in displayable form including all name parts, possibly including titles and suffixes, ordered according to the End-User's locale and preferences. | [optional]
**nickname** | Option<**String**> | Casual name of the End-User that may or may not be the same as the given_name. For instance, a nickname value of Mike might be returned alongside a given_name value of Michael. | [optional]
**phone_number** | Option<**String**> | The End-User's preferred telephone number, recommended in E.164 format, for example `+14255551212`. | [optional]
**phone_number_verified** | Option<**bool**> | True if the End-User's phone number was verified, otherwise false. | [optional]
**picture** | Option<**String**> | The URL of an image file with the End-User's profile picture. | [optional]
**preferred_username** | Option<**String**> | A shorthand name by which the End-User wishes to be referred to, such as `janedoe` or `j.doe`. It is not necessarily unique. | [optional]
**profile** | Option<**String**> | URL of the End-User's profile page. The contents of this Web page SHOULD be about the End-User. | [optional]
**rat** | Option<**i64**> | Time at which the authorization was requested, in seconds since the Unix epoch. | [optional]
**sub** | Option<**String**> | Identifier for the End-User at the issuer. | [optional]
**updated_at** | Option<**i64**> | The time the End-User's information was last updated, in seconds since the Unix epoch. | [optional]
**website** | Option<**String**> | URL of the End-User's Web page or blog. This Web page SHOULD contain information published by the End-User or an organization that the End-User is affiliated with. | [optional]
**zoneinfo** | Option<**String**> | The End-User's time zone from the IANA time zone database, for example `Europe/Paris` or `America/Los_Angeles`. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


