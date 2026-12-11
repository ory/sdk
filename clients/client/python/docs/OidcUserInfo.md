# OidcUserInfo

The claims of the ID token issued with the access token. Claims such as `email` or `name` are present only if the consent app sets them in `session.id_token` when it accepts the consent request; they appear here as top-level claims. Ory Hydra returns these claims as the consent app set them and does not validate their format.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**acr** | **str** | Authentication Context Class Reference that the login app set when it accepted the login request. | [optional] 
**amr** | **List[str]** | Authentication Methods References that the login app set when it accepted the login request. | [optional] 
**aud** | **List[str]** | Audience of the claims: the OAuth 2.0 client ID the access token was issued to. | [optional] 
**auth_time** | **int** | Time at which the End-User authenticated, in seconds since the Unix epoch. | [optional] 
**birthdate** | **str** | The End-User&#39;s birthday in the format &#x60;YYYY-MM-DD&#x60;, or &#x60;YYYY&#x60; if only the year is known. The year &#x60;0000&#x60; means that it is omitted. | [optional] 
**email** | **str** | The End-User&#39;s preferred email address. Don&#39;t rely on it being unique. | [optional] 
**email_verified** | **bool** | True if the End-User&#39;s email address was verified, otherwise false. | [optional] 
**family_name** | **str** | Surname(s) or last name(s) of the End-User. Note that in some cultures, people can have multiple family names or no family name; all can be present, with the names being separated by space characters. | [optional] 
**gender** | **str** | The End-User&#39;s gender, for example &#x60;female&#x60; or &#x60;male&#x60;. | [optional] 
**given_name** | **str** | Given name(s) or first name(s) of the End-User. Note that in some cultures, people can have multiple given names; all can be present, with the names being separated by space characters. | [optional] 
**iat** | **int** | Time at which the ID token was issued, in seconds since the Unix epoch. | [optional] 
**iss** | **str** | Issuer of the claims. | [optional] 
**locale** | **str** | The End-User&#39;s locale as a BCP 47 language tag, for example &#x60;en-US&#x60; or &#x60;fr-CA&#x60;. | [optional] 
**middle_name** | **str** | Middle name(s) of the End-User. Note that in some cultures, people can have multiple middle names; all can be present, with the names being separated by space characters. Also note that in some cultures, middle names are not used. | [optional] 
**name** | **str** | End-User&#39;s full name in displayable form including all name parts, possibly including titles and suffixes, ordered according to the End-User&#39;s locale and preferences. | [optional] 
**nickname** | **str** | Casual name of the End-User that may or may not be the same as the given_name. For instance, a nickname value of Mike might be returned alongside a given_name value of Michael. | [optional] 
**phone_number** | **str** | The End-User&#39;s preferred telephone number, recommended in E.164 format, for example &#x60;+14255551212&#x60;. | [optional] 
**phone_number_verified** | **bool** | True if the End-User&#39;s phone number was verified, otherwise false. | [optional] 
**picture** | **str** | The URL of an image file with the End-User&#39;s profile picture. | [optional] 
**preferred_username** | **str** | A shorthand name by which the End-User wishes to be referred to, such as &#x60;janedoe&#x60; or &#x60;j.doe&#x60;. It is not necessarily unique. | [optional] 
**profile** | **str** | URL of the End-User&#39;s profile page. The contents of this Web page SHOULD be about the End-User. | [optional] 
**rat** | **int** | Time at which the authorization was requested, in seconds since the Unix epoch. | [optional] 
**sub** | **str** | Identifier for the End-User at the issuer. | [optional] 
**updated_at** | **int** | The time the End-User&#39;s information was last updated, in seconds since the Unix epoch. | [optional] 
**website** | **str** | URL of the End-User&#39;s Web page or blog. This Web page SHOULD contain information published by the End-User or an organization that the End-User is affiliated with. | [optional] 
**zoneinfo** | **str** | The End-User&#39;s time zone from the IANA time zone database, for example &#x60;Europe/Paris&#x60; or &#x60;America/Los_Angeles&#x60;. | [optional] 

## Example

```python
from ory_client.models.oidc_user_info import OidcUserInfo

# TODO update the JSON string below
json = "{}"
# create an instance of OidcUserInfo from a JSON string
oidc_user_info_instance = OidcUserInfo.from_json(json)
# print the JSON string representation of the object
print(OidcUserInfo.to_json())

# convert the object into a dict
oidc_user_info_dict = oidc_user_info_instance.to_dict()
# create an instance of OidcUserInfo from a dict
oidc_user_info_from_dict = OidcUserInfo.from_dict(oidc_user_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


