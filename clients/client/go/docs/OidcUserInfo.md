# OidcUserInfo

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Acr** | Pointer to **string** | Authentication Context Class Reference that the login app set when it accepted the login request. | [optional] 
**Amr** | Pointer to **[]string** | Authentication Methods References that the login app set when it accepted the login request. | [optional] 
**Aud** | Pointer to **[]string** | Audience of the claims: the OAuth 2.0 client ID the access token was issued to. | [optional] 
**AuthTime** | Pointer to **int64** | Time at which the End-User authenticated, in seconds since the Unix epoch. | [optional] 
**Birthdate** | Pointer to **string** | The End-User&#39;s birthday in the format &#x60;YYYY-MM-DD&#x60;, or &#x60;YYYY&#x60; if only the year is known. The year &#x60;0000&#x60; means that it is omitted. | [optional] 
**Email** | Pointer to **string** | The End-User&#39;s preferred email address. Don&#39;t rely on it being unique. | [optional] 
**EmailVerified** | Pointer to **bool** | True if the End-User&#39;s email address was verified, otherwise false. | [optional] 
**FamilyName** | Pointer to **string** | Surname(s) or last name(s) of the End-User. Note that in some cultures, people can have multiple family names or no family name; all can be present, with the names being separated by space characters. | [optional] 
**Gender** | Pointer to **string** | The End-User&#39;s gender, for example &#x60;female&#x60; or &#x60;male&#x60;. | [optional] 
**GivenName** | Pointer to **string** | Given name(s) or first name(s) of the End-User. Note that in some cultures, people can have multiple given names; all can be present, with the names being separated by space characters. | [optional] 
**Iat** | Pointer to **int64** | Time at which the ID token was issued, in seconds since the Unix epoch. | [optional] 
**Iss** | Pointer to **string** | Issuer of the claims. | [optional] 
**Locale** | Pointer to **string** | The End-User&#39;s locale as a BCP 47 language tag, for example &#x60;en-US&#x60; or &#x60;fr-CA&#x60;. | [optional] 
**MiddleName** | Pointer to **string** | Middle name(s) of the End-User. Note that in some cultures, people can have multiple middle names; all can be present, with the names being separated by space characters. Also note that in some cultures, middle names are not used. | [optional] 
**Name** | Pointer to **string** | End-User&#39;s full name in displayable form including all name parts, possibly including titles and suffixes, ordered according to the End-User&#39;s locale and preferences. | [optional] 
**Nickname** | Pointer to **string** | Casual name of the End-User that may or may not be the same as the given_name. For instance, a nickname value of Mike might be returned alongside a given_name value of Michael. | [optional] 
**PhoneNumber** | Pointer to **string** | The End-User&#39;s preferred telephone number, recommended in E.164 format, for example &#x60;+14255551212&#x60;. | [optional] 
**PhoneNumberVerified** | Pointer to **bool** | True if the End-User&#39;s phone number was verified, otherwise false. | [optional] 
**Picture** | Pointer to **string** | The URL of an image file with the End-User&#39;s profile picture. | [optional] 
**PreferredUsername** | Pointer to **string** | A shorthand name by which the End-User wishes to be referred to, such as &#x60;janedoe&#x60; or &#x60;j.doe&#x60;. It is not necessarily unique. | [optional] 
**Profile** | Pointer to **string** | URL of the End-User&#39;s profile page. The contents of this Web page SHOULD be about the End-User. | [optional] 
**Rat** | Pointer to **int64** | Time at which the authorization was requested, in seconds since the Unix epoch. | [optional] 
**Sub** | Pointer to **string** | Identifier for the End-User at the issuer. | [optional] 
**UpdatedAt** | Pointer to **int64** | The time the End-User&#39;s information was last updated, in seconds since the Unix epoch. | [optional] 
**Website** | Pointer to **string** | URL of the End-User&#39;s Web page or blog. This Web page SHOULD contain information published by the End-User or an organization that the End-User is affiliated with. | [optional] 
**Zoneinfo** | Pointer to **string** | The End-User&#39;s time zone from the IANA time zone database, for example &#x60;Europe/Paris&#x60; or &#x60;America/Los_Angeles&#x60;. | [optional] 

## Methods

### NewOidcUserInfo

`func NewOidcUserInfo() *OidcUserInfo`

NewOidcUserInfo instantiates a new OidcUserInfo object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewOidcUserInfoWithDefaults

`func NewOidcUserInfoWithDefaults() *OidcUserInfo`

NewOidcUserInfoWithDefaults instantiates a new OidcUserInfo object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAcr

`func (o *OidcUserInfo) GetAcr() string`

GetAcr returns the Acr field if non-nil, zero value otherwise.

### GetAcrOk

`func (o *OidcUserInfo) GetAcrOk() (*string, bool)`

GetAcrOk returns a tuple with the Acr field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAcr

`func (o *OidcUserInfo) SetAcr(v string)`

SetAcr sets Acr field to given value.

### HasAcr

`func (o *OidcUserInfo) HasAcr() bool`

HasAcr returns a boolean if a field has been set.

### GetAmr

`func (o *OidcUserInfo) GetAmr() []string`

GetAmr returns the Amr field if non-nil, zero value otherwise.

### GetAmrOk

`func (o *OidcUserInfo) GetAmrOk() (*[]string, bool)`

GetAmrOk returns a tuple with the Amr field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAmr

`func (o *OidcUserInfo) SetAmr(v []string)`

SetAmr sets Amr field to given value.

### HasAmr

`func (o *OidcUserInfo) HasAmr() bool`

HasAmr returns a boolean if a field has been set.

### GetAud

`func (o *OidcUserInfo) GetAud() []string`

GetAud returns the Aud field if non-nil, zero value otherwise.

### GetAudOk

`func (o *OidcUserInfo) GetAudOk() (*[]string, bool)`

GetAudOk returns a tuple with the Aud field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAud

`func (o *OidcUserInfo) SetAud(v []string)`

SetAud sets Aud field to given value.

### HasAud

`func (o *OidcUserInfo) HasAud() bool`

HasAud returns a boolean if a field has been set.

### GetAuthTime

`func (o *OidcUserInfo) GetAuthTime() int64`

GetAuthTime returns the AuthTime field if non-nil, zero value otherwise.

### GetAuthTimeOk

`func (o *OidcUserInfo) GetAuthTimeOk() (*int64, bool)`

GetAuthTimeOk returns a tuple with the AuthTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthTime

`func (o *OidcUserInfo) SetAuthTime(v int64)`

SetAuthTime sets AuthTime field to given value.

### HasAuthTime

`func (o *OidcUserInfo) HasAuthTime() bool`

HasAuthTime returns a boolean if a field has been set.

### GetBirthdate

`func (o *OidcUserInfo) GetBirthdate() string`

GetBirthdate returns the Birthdate field if non-nil, zero value otherwise.

### GetBirthdateOk

`func (o *OidcUserInfo) GetBirthdateOk() (*string, bool)`

GetBirthdateOk returns a tuple with the Birthdate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBirthdate

`func (o *OidcUserInfo) SetBirthdate(v string)`

SetBirthdate sets Birthdate field to given value.

### HasBirthdate

`func (o *OidcUserInfo) HasBirthdate() bool`

HasBirthdate returns a boolean if a field has been set.

### GetEmail

`func (o *OidcUserInfo) GetEmail() string`

GetEmail returns the Email field if non-nil, zero value otherwise.

### GetEmailOk

`func (o *OidcUserInfo) GetEmailOk() (*string, bool)`

GetEmailOk returns a tuple with the Email field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmail

`func (o *OidcUserInfo) SetEmail(v string)`

SetEmail sets Email field to given value.

### HasEmail

`func (o *OidcUserInfo) HasEmail() bool`

HasEmail returns a boolean if a field has been set.

### GetEmailVerified

`func (o *OidcUserInfo) GetEmailVerified() bool`

GetEmailVerified returns the EmailVerified field if non-nil, zero value otherwise.

### GetEmailVerifiedOk

`func (o *OidcUserInfo) GetEmailVerifiedOk() (*bool, bool)`

GetEmailVerifiedOk returns a tuple with the EmailVerified field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmailVerified

`func (o *OidcUserInfo) SetEmailVerified(v bool)`

SetEmailVerified sets EmailVerified field to given value.

### HasEmailVerified

`func (o *OidcUserInfo) HasEmailVerified() bool`

HasEmailVerified returns a boolean if a field has been set.

### GetFamilyName

`func (o *OidcUserInfo) GetFamilyName() string`

GetFamilyName returns the FamilyName field if non-nil, zero value otherwise.

### GetFamilyNameOk

`func (o *OidcUserInfo) GetFamilyNameOk() (*string, bool)`

GetFamilyNameOk returns a tuple with the FamilyName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFamilyName

`func (o *OidcUserInfo) SetFamilyName(v string)`

SetFamilyName sets FamilyName field to given value.

### HasFamilyName

`func (o *OidcUserInfo) HasFamilyName() bool`

HasFamilyName returns a boolean if a field has been set.

### GetGender

`func (o *OidcUserInfo) GetGender() string`

GetGender returns the Gender field if non-nil, zero value otherwise.

### GetGenderOk

`func (o *OidcUserInfo) GetGenderOk() (*string, bool)`

GetGenderOk returns a tuple with the Gender field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGender

`func (o *OidcUserInfo) SetGender(v string)`

SetGender sets Gender field to given value.

### HasGender

`func (o *OidcUserInfo) HasGender() bool`

HasGender returns a boolean if a field has been set.

### GetGivenName

`func (o *OidcUserInfo) GetGivenName() string`

GetGivenName returns the GivenName field if non-nil, zero value otherwise.

### GetGivenNameOk

`func (o *OidcUserInfo) GetGivenNameOk() (*string, bool)`

GetGivenNameOk returns a tuple with the GivenName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGivenName

`func (o *OidcUserInfo) SetGivenName(v string)`

SetGivenName sets GivenName field to given value.

### HasGivenName

`func (o *OidcUserInfo) HasGivenName() bool`

HasGivenName returns a boolean if a field has been set.

### GetIat

`func (o *OidcUserInfo) GetIat() int64`

GetIat returns the Iat field if non-nil, zero value otherwise.

### GetIatOk

`func (o *OidcUserInfo) GetIatOk() (*int64, bool)`

GetIatOk returns a tuple with the Iat field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIat

`func (o *OidcUserInfo) SetIat(v int64)`

SetIat sets Iat field to given value.

### HasIat

`func (o *OidcUserInfo) HasIat() bool`

HasIat returns a boolean if a field has been set.

### GetIss

`func (o *OidcUserInfo) GetIss() string`

GetIss returns the Iss field if non-nil, zero value otherwise.

### GetIssOk

`func (o *OidcUserInfo) GetIssOk() (*string, bool)`

GetIssOk returns a tuple with the Iss field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIss

`func (o *OidcUserInfo) SetIss(v string)`

SetIss sets Iss field to given value.

### HasIss

`func (o *OidcUserInfo) HasIss() bool`

HasIss returns a boolean if a field has been set.

### GetLocale

`func (o *OidcUserInfo) GetLocale() string`

GetLocale returns the Locale field if non-nil, zero value otherwise.

### GetLocaleOk

`func (o *OidcUserInfo) GetLocaleOk() (*string, bool)`

GetLocaleOk returns a tuple with the Locale field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocale

`func (o *OidcUserInfo) SetLocale(v string)`

SetLocale sets Locale field to given value.

### HasLocale

`func (o *OidcUserInfo) HasLocale() bool`

HasLocale returns a boolean if a field has been set.

### GetMiddleName

`func (o *OidcUserInfo) GetMiddleName() string`

GetMiddleName returns the MiddleName field if non-nil, zero value otherwise.

### GetMiddleNameOk

`func (o *OidcUserInfo) GetMiddleNameOk() (*string, bool)`

GetMiddleNameOk returns a tuple with the MiddleName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMiddleName

`func (o *OidcUserInfo) SetMiddleName(v string)`

SetMiddleName sets MiddleName field to given value.

### HasMiddleName

`func (o *OidcUserInfo) HasMiddleName() bool`

HasMiddleName returns a boolean if a field has been set.

### GetName

`func (o *OidcUserInfo) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *OidcUserInfo) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *OidcUserInfo) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *OidcUserInfo) HasName() bool`

HasName returns a boolean if a field has been set.

### GetNickname

`func (o *OidcUserInfo) GetNickname() string`

GetNickname returns the Nickname field if non-nil, zero value otherwise.

### GetNicknameOk

`func (o *OidcUserInfo) GetNicknameOk() (*string, bool)`

GetNicknameOk returns a tuple with the Nickname field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNickname

`func (o *OidcUserInfo) SetNickname(v string)`

SetNickname sets Nickname field to given value.

### HasNickname

`func (o *OidcUserInfo) HasNickname() bool`

HasNickname returns a boolean if a field has been set.

### GetPhoneNumber

`func (o *OidcUserInfo) GetPhoneNumber() string`

GetPhoneNumber returns the PhoneNumber field if non-nil, zero value otherwise.

### GetPhoneNumberOk

`func (o *OidcUserInfo) GetPhoneNumberOk() (*string, bool)`

GetPhoneNumberOk returns a tuple with the PhoneNumber field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPhoneNumber

`func (o *OidcUserInfo) SetPhoneNumber(v string)`

SetPhoneNumber sets PhoneNumber field to given value.

### HasPhoneNumber

`func (o *OidcUserInfo) HasPhoneNumber() bool`

HasPhoneNumber returns a boolean if a field has been set.

### GetPhoneNumberVerified

`func (o *OidcUserInfo) GetPhoneNumberVerified() bool`

GetPhoneNumberVerified returns the PhoneNumberVerified field if non-nil, zero value otherwise.

### GetPhoneNumberVerifiedOk

`func (o *OidcUserInfo) GetPhoneNumberVerifiedOk() (*bool, bool)`

GetPhoneNumberVerifiedOk returns a tuple with the PhoneNumberVerified field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPhoneNumberVerified

`func (o *OidcUserInfo) SetPhoneNumberVerified(v bool)`

SetPhoneNumberVerified sets PhoneNumberVerified field to given value.

### HasPhoneNumberVerified

`func (o *OidcUserInfo) HasPhoneNumberVerified() bool`

HasPhoneNumberVerified returns a boolean if a field has been set.

### GetPicture

`func (o *OidcUserInfo) GetPicture() string`

GetPicture returns the Picture field if non-nil, zero value otherwise.

### GetPictureOk

`func (o *OidcUserInfo) GetPictureOk() (*string, bool)`

GetPictureOk returns a tuple with the Picture field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPicture

`func (o *OidcUserInfo) SetPicture(v string)`

SetPicture sets Picture field to given value.

### HasPicture

`func (o *OidcUserInfo) HasPicture() bool`

HasPicture returns a boolean if a field has been set.

### GetPreferredUsername

`func (o *OidcUserInfo) GetPreferredUsername() string`

GetPreferredUsername returns the PreferredUsername field if non-nil, zero value otherwise.

### GetPreferredUsernameOk

`func (o *OidcUserInfo) GetPreferredUsernameOk() (*string, bool)`

GetPreferredUsernameOk returns a tuple with the PreferredUsername field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreferredUsername

`func (o *OidcUserInfo) SetPreferredUsername(v string)`

SetPreferredUsername sets PreferredUsername field to given value.

### HasPreferredUsername

`func (o *OidcUserInfo) HasPreferredUsername() bool`

HasPreferredUsername returns a boolean if a field has been set.

### GetProfile

`func (o *OidcUserInfo) GetProfile() string`

GetProfile returns the Profile field if non-nil, zero value otherwise.

### GetProfileOk

`func (o *OidcUserInfo) GetProfileOk() (*string, bool)`

GetProfileOk returns a tuple with the Profile field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProfile

`func (o *OidcUserInfo) SetProfile(v string)`

SetProfile sets Profile field to given value.

### HasProfile

`func (o *OidcUserInfo) HasProfile() bool`

HasProfile returns a boolean if a field has been set.

### GetRat

`func (o *OidcUserInfo) GetRat() int64`

GetRat returns the Rat field if non-nil, zero value otherwise.

### GetRatOk

`func (o *OidcUserInfo) GetRatOk() (*int64, bool)`

GetRatOk returns a tuple with the Rat field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRat

`func (o *OidcUserInfo) SetRat(v int64)`

SetRat sets Rat field to given value.

### HasRat

`func (o *OidcUserInfo) HasRat() bool`

HasRat returns a boolean if a field has been set.

### GetSub

`func (o *OidcUserInfo) GetSub() string`

GetSub returns the Sub field if non-nil, zero value otherwise.

### GetSubOk

`func (o *OidcUserInfo) GetSubOk() (*string, bool)`

GetSubOk returns a tuple with the Sub field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSub

`func (o *OidcUserInfo) SetSub(v string)`

SetSub sets Sub field to given value.

### HasSub

`func (o *OidcUserInfo) HasSub() bool`

HasSub returns a boolean if a field has been set.

### GetUpdatedAt

`func (o *OidcUserInfo) GetUpdatedAt() int64`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *OidcUserInfo) GetUpdatedAtOk() (*int64, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *OidcUserInfo) SetUpdatedAt(v int64)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *OidcUserInfo) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.

### GetWebsite

`func (o *OidcUserInfo) GetWebsite() string`

GetWebsite returns the Website field if non-nil, zero value otherwise.

### GetWebsiteOk

`func (o *OidcUserInfo) GetWebsiteOk() (*string, bool)`

GetWebsiteOk returns a tuple with the Website field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebsite

`func (o *OidcUserInfo) SetWebsite(v string)`

SetWebsite sets Website field to given value.

### HasWebsite

`func (o *OidcUserInfo) HasWebsite() bool`

HasWebsite returns a boolean if a field has been set.

### GetZoneinfo

`func (o *OidcUserInfo) GetZoneinfo() string`

GetZoneinfo returns the Zoneinfo field if non-nil, zero value otherwise.

### GetZoneinfoOk

`func (o *OidcUserInfo) GetZoneinfoOk() (*string, bool)`

GetZoneinfoOk returns a tuple with the Zoneinfo field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetZoneinfo

`func (o *OidcUserInfo) SetZoneinfo(v string)`

SetZoneinfo sets Zoneinfo field to given value.

### HasZoneinfo

`func (o *OidcUserInfo) HasZoneinfo() bool`

HasZoneinfo returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


