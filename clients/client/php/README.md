# ory/client-php

# Introduction
Documentation for all public and administrative Ory APIs. Administrative APIs can only be accessed
with a valid Personal Access Token. Public APIs are mostly used in browsers.

## SDKs
This document describes the APIs available in the Ory Network. The APIs are available as SDKs for the following languages:

| Language       | Download SDK                                                     | Documentation                                                                        |
| -------------- | ---------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| Dart           | [pub.dev](https://pub.dev/packages/ory_client)                   | [README](https://github.com/ory/sdk/blob/master/clients/client/dart/README.md)       |
| .NET           | [nuget.org](https://www.nuget.org/packages/Ory.Client/)          | [README](https://github.com/ory/sdk/blob/master/clients/client/dotnet/README.md)     |
| Elixir         | [hex.pm](https://hex.pm/packages/ory_client)                     | [README](https://github.com/ory/sdk/blob/master/clients/client/elixir/README.md)     |
| Go             | [github.com](https://github.com/ory/client-go)                   | [README](https://github.com/ory/sdk/blob/master/clients/client/go/README.md)         |
| Java           | [maven.org](https://search.maven.org/artifact/sh.ory/ory-client) | [README](https://github.com/ory/sdk/blob/master/clients/client/java/README.md)       |
| JavaScript     | [npmjs.com](https://www.npmjs.com/package/@ory/client)           | [README](https://github.com/ory/sdk/blob/master/clients/client/typescript/README.md) |
| JavaScript (With fetch) | [npmjs.com](https://www.npmjs.com/package/@ory/client-fetch)           | [README](https://github.com/ory/sdk/blob/master/clients/client/typescript-fetch/README.md) | 
| PHP            | [packagist.org](https://packagist.org/packages/ory/client)       | [README](https://github.com/ory/sdk/blob/master/clients/client/php/README.md)        |
| Python         | [pypi.org](https://pypi.org/project/ory-client/)                 | [README](https://github.com/ory/sdk/blob/master/clients/client/python/README.md)     |
| Ruby           | [rubygems.org](https://rubygems.org/gems/ory-client)             | [README](https://github.com/ory/sdk/blob/master/clients/client/ruby/README.md)       |
| Rust           | [crates.io](https://crates.io/crates/ory-client)                 | [README](https://github.com/ory/sdk/blob/master/clients/client/rust/README.md)       |



## Installation & Usage

### Requirements

PHP 8.1 and later.

### Composer

To install the bindings via [Composer](https://getcomposer.org/), add the following to `composer.json`:

```json
{
  "repositories": [
    {
      "type": "vcs",
      "url": "https://github.com/ory/client-php.git"
    }
  ],
  "require": {
    "ory/client-php": "*@dev"
  }
}
```

Then run `composer install`

### Manual Installation

Download the files and include `autoload.php`:

```php
<?php
require_once('/path/to/ory/client-php/vendor/autoload.php');
```

## Getting Started

Please follow the [installation procedure](#installation--usage) and then run the following:

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



// Configure Bearer authorization: oryAccessToken
$config = Ory\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Ory\Client\Api\ApiKeysApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$batchCreateImportedApiKeysRequest = new \Ory\Client\Model\BatchCreateImportedApiKeysRequest(); // \Ory\Client\Model\BatchCreateImportedApiKeysRequest | BatchCreateImportedApiKeysRequest imports multiple external API keys in one request. The maximum batch size is 1000 keys.

try {
    $result = $apiInstance->adminBatchCreateImportedApiKeys($batchCreateImportedApiKeysRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ApiKeysApi->adminBatchCreateImportedApiKeys: ', $e->getMessage(), PHP_EOL;
}

```

## API Endpoints

All URIs are relative to *https://playground.projects.oryapis.com*

Class | Method | HTTP request | Description
------------ | ------------- | ------------- | -------------
*ApiKeysApi* | [**adminBatchCreateImportedApiKeys**](docs/Api/ApiKeysApi.md#adminbatchcreateimportedapikeys) | **POST** /v2alpha1/admin/importedApiKeys:batchCreate | Batch Import API Keys
*ApiKeysApi* | [**adminBatchVerifyApiKeys**](docs/Api/ApiKeysApi.md#adminbatchverifyapikeys) | **POST** /v2alpha1/admin/apiKeys:batchVerify | Batch Verify API Keys
*ApiKeysApi* | [**adminDeleteImportedApiKey**](docs/Api/ApiKeysApi.md#admindeleteimportedapikey) | **DELETE** /v2alpha1/admin/importedApiKeys/{key_id} | Delete Imported API Key
*ApiKeysApi* | [**adminDeriveToken**](docs/Api/ApiKeysApi.md#adminderivetoken) | **POST** /v2alpha1/admin/apiKeys:derive | Derive Token
*ApiKeysApi* | [**adminGetImportedApiKey**](docs/Api/ApiKeysApi.md#admingetimportedapikey) | **GET** /v2alpha1/admin/importedApiKeys/{key_id} | Get Imported API Key
*ApiKeysApi* | [**adminGetIssuedApiKey**](docs/Api/ApiKeysApi.md#admingetissuedapikey) | **GET** /v2alpha1/admin/issuedApiKeys/{key_id} | Get Issued API Key
*ApiKeysApi* | [**adminImportApiKey**](docs/Api/ApiKeysApi.md#adminimportapikey) | **POST** /v2alpha1/admin/importedApiKeys | Import API Key
*ApiKeysApi* | [**adminIssueApiKey**](docs/Api/ApiKeysApi.md#adminissueapikey) | **POST** /v2alpha1/admin/issuedApiKeys | Issue API Key
*ApiKeysApi* | [**adminListImportedApiKeys**](docs/Api/ApiKeysApi.md#adminlistimportedapikeys) | **GET** /v2alpha1/admin/importedApiKeys | List Imported API Keys
*ApiKeysApi* | [**adminListIssuedApiKeys**](docs/Api/ApiKeysApi.md#adminlistissuedapikeys) | **GET** /v2alpha1/admin/issuedApiKeys | List Issued API Keys
*ApiKeysApi* | [**adminRevokeImportedApiKey**](docs/Api/ApiKeysApi.md#adminrevokeimportedapikey) | **POST** /v2alpha1/admin/importedApiKeys/{key_id}:revoke | Revoke Imported API Key
*ApiKeysApi* | [**adminRevokeIssuedApiKey**](docs/Api/ApiKeysApi.md#adminrevokeissuedapikey) | **POST** /v2alpha1/admin/issuedApiKeys/{key_id}:revoke | Revoke Issued API Key
*ApiKeysApi* | [**adminRotateIssuedApiKey**](docs/Api/ApiKeysApi.md#adminrotateissuedapikey) | **POST** /v2alpha1/admin/issuedApiKeys/{key_id}:rotate | Rotate Issued API Key
*ApiKeysApi* | [**adminUpdateImportedApiKey**](docs/Api/ApiKeysApi.md#adminupdateimportedapikey) | **PATCH** /v2alpha1/admin/importedApiKeys/{key_id} | Update Imported API Key
*ApiKeysApi* | [**adminUpdateIssuedApiKey**](docs/Api/ApiKeysApi.md#adminupdateissuedapikey) | **PATCH** /v2alpha1/admin/issuedApiKeys/{key_id} | Update Issued API Key
*ApiKeysApi* | [**adminVerifyApiKey**](docs/Api/ApiKeysApi.md#adminverifyapikey) | **POST** /v2alpha1/admin/apiKeys:verify | Verify API Key
*ApiKeysApi* | [**getJwks**](docs/Api/ApiKeysApi.md#getjwks) | **GET** /v2alpha1/derivedKeys/jwks.json | Get JWKS
*ApiKeysApi* | [**revokeApiKey**](docs/Api/ApiKeysApi.md#revokeapikey) | **POST** /v2alpha1/apiKeys:selfRevoke | Revoke API Key (self-service)
*CourierApi* | [**getCourierMessage**](docs/Api/CourierApi.md#getcouriermessage) | **GET** /admin/courier/messages/{id} | Get a Message
*CourierApi* | [**listCourierMessages**](docs/Api/CourierApi.md#listcouriermessages) | **GET** /admin/courier/messages | List Messages
*ElementsApi* | [**getConfiguration**](docs/Api/ElementsApi.md#getconfiguration) | **GET** /elements/configuration | Get Ory Elements configuration
*EventsApi* | [**createEventStream**](docs/Api/EventsApi.md#createeventstream) | **POST** /projects/{project_id}/eventstreams | Create an event stream for your project.
*EventsApi* | [**deleteEventStream**](docs/Api/EventsApi.md#deleteeventstream) | **DELETE** /projects/{project_id}/eventstreams/{event_stream_id} | Remove an event stream from a project
*EventsApi* | [**listEventStreams**](docs/Api/EventsApi.md#listeventstreams) | **GET** /projects/{project_id}/eventstreams | List all event streams for the project. This endpoint is not paginated.
*EventsApi* | [**setEventStream**](docs/Api/EventsApi.md#seteventstream) | **PUT** /projects/{project_id}/eventstreams/{event_stream_id} | Update an event stream for a project.
*FrontendApi* | [**createBrowserLoginFlow**](docs/Api/FrontendApi.md#createbrowserloginflow) | **GET** /self-service/login/browser | Create Login Flow for Browsers
*FrontendApi* | [**createBrowserLogoutFlow**](docs/Api/FrontendApi.md#createbrowserlogoutflow) | **GET** /self-service/logout/browser | Create a Logout URL for Browsers
*FrontendApi* | [**createBrowserRecoveryFlow**](docs/Api/FrontendApi.md#createbrowserrecoveryflow) | **GET** /self-service/recovery/browser | Create Recovery Flow for Browsers
*FrontendApi* | [**createBrowserRegistrationFlow**](docs/Api/FrontendApi.md#createbrowserregistrationflow) | **GET** /self-service/registration/browser | Create Registration Flow for Browsers
*FrontendApi* | [**createBrowserSettingsFlow**](docs/Api/FrontendApi.md#createbrowsersettingsflow) | **GET** /self-service/settings/browser | Create Settings Flow for Browsers
*FrontendApi* | [**createBrowserVerificationFlow**](docs/Api/FrontendApi.md#createbrowserverificationflow) | **GET** /self-service/verification/browser | Create Verification Flow for Browser Clients
*FrontendApi* | [**createFedcmFlow**](docs/Api/FrontendApi.md#createfedcmflow) | **GET** /self-service/fed-cm/parameters | Get FedCM Parameters
*FrontendApi* | [**createIdPInitiatedSamlBrowserLoginFlow**](docs/Api/FrontendApi.md#createidpinitiatedsamlbrowserloginflow) | **GET** /self-service/methods/saml/idp-initiated/{provider} | Complete IdP-Initiated SAML Login for Browsers
*FrontendApi* | [**createNativeLoginFlow**](docs/Api/FrontendApi.md#createnativeloginflow) | **GET** /self-service/login/api | Create Login Flow for Native Apps
*FrontendApi* | [**createNativeRecoveryFlow**](docs/Api/FrontendApi.md#createnativerecoveryflow) | **GET** /self-service/recovery/api | Create Recovery Flow for Native Apps
*FrontendApi* | [**createNativeRegistrationFlow**](docs/Api/FrontendApi.md#createnativeregistrationflow) | **GET** /self-service/registration/api | Create Registration Flow for Native Apps
*FrontendApi* | [**createNativeSettingsFlow**](docs/Api/FrontendApi.md#createnativesettingsflow) | **GET** /self-service/settings/api | Create Settings Flow for Native Apps
*FrontendApi* | [**createNativeVerificationFlow**](docs/Api/FrontendApi.md#createnativeverificationflow) | **GET** /self-service/verification/api | Create Verification Flow for Native Apps
*FrontendApi* | [**deleteTestLoginFlow**](docs/Api/FrontendApi.md#deletetestloginflow) | **DELETE** /self-service/login/test | Delete a test OIDC login flow
*FrontendApi* | [**disableMyOtherSessions**](docs/Api/FrontendApi.md#disablemyothersessions) | **DELETE** /sessions | Disable my other sessions
*FrontendApi* | [**disableMySession**](docs/Api/FrontendApi.md#disablemysession) | **DELETE** /sessions/{id} | Disable one of my sessions
*FrontendApi* | [**exchangeSessionToken**](docs/Api/FrontendApi.md#exchangesessiontoken) | **GET** /sessions/token-exchange | Exchange Session Token
*FrontendApi* | [**getFlowError**](docs/Api/FrontendApi.md#getflowerror) | **GET** /self-service/errors | Get User-Flow Errors
*FrontendApi* | [**getLoginFlow**](docs/Api/FrontendApi.md#getloginflow) | **GET** /self-service/login/flows | Get Login Flow
*FrontendApi* | [**getRecoveryFlow**](docs/Api/FrontendApi.md#getrecoveryflow) | **GET** /self-service/recovery/flows | Get Recovery Flow
*FrontendApi* | [**getRegistrationFlow**](docs/Api/FrontendApi.md#getregistrationflow) | **GET** /self-service/registration/flows | Get Registration Flow
*FrontendApi* | [**getSamlAuthnRequestForm**](docs/Api/FrontendApi.md#getsamlauthnrequestform) | **GET** /self-service/methods/saml/authn-request | Get the Native SAML AuthnRequest Form
*FrontendApi* | [**getSamlMetadata**](docs/Api/FrontendApi.md#getsamlmetadata) | **GET** /self-service/methods/saml/metadata | Get SAML SP Metadata
*FrontendApi* | [**getSamlProviderMetadata**](docs/Api/FrontendApi.md#getsamlprovidermetadata) | **GET** /self-service/methods/saml/metadata/{provider} | Get Per-Connection SAML SP Metadata
*FrontendApi* | [**getSettingsFlow**](docs/Api/FrontendApi.md#getsettingsflow) | **GET** /self-service/settings/flows | Get Settings Flow
*FrontendApi* | [**getVerificationFlow**](docs/Api/FrontendApi.md#getverificationflow) | **GET** /self-service/verification/flows | Get Verification Flow
*FrontendApi* | [**getWebAuthnJavaScript**](docs/Api/FrontendApi.md#getwebauthnjavascript) | **GET** /.well-known/ory/webauthn.js | Get WebAuthn JavaScript
*FrontendApi* | [**getWebAuthnRelatedOrigins**](docs/Api/FrontendApi.md#getwebauthnrelatedorigins) | **GET** /.well-known/webauthn | Get WebAuthn Related Origins
*FrontendApi* | [**getWellKnownChangePassword**](docs/Api/FrontendApi.md#getwellknownchangepassword) | **GET** /.well-known/change-password | Change Password URL
*FrontendApi* | [**initSamlLogin**](docs/Api/FrontendApi.md#initsamllogin) | **GET** /self-service/methods/saml/init/{provider} | Initiate Native SAML Sign-In
*FrontendApi* | [**initSamlLoginRequest**](docs/Api/FrontendApi.md#initsamlloginrequest) | **POST** /self-service/methods/saml/init/{provider} | Initiate Native SAML Sign-In (Direct POST)
*FrontendApi* | [**listMySessions**](docs/Api/FrontendApi.md#listmysessions) | **GET** /sessions | Get My Active Sessions
*FrontendApi* | [**performNativeLogout**](docs/Api/FrontendApi.md#performnativelogout) | **DELETE** /self-service/logout/api | Perform Logout for Native Apps
*FrontendApi* | [**submitSamlAssertion**](docs/Api/FrontendApi.md#submitsamlassertion) | **POST** /self-service/methods/saml/acs/{provider} | Native SAML Assertion Consumer Service (ACS)
*FrontendApi* | [**toSession**](docs/Api/FrontendApi.md#tosession) | **GET** /sessions/whoami | Check Who the Current HTTP Session Belongs To
*FrontendApi* | [**updateFedcmFlow**](docs/Api/FrontendApi.md#updatefedcmflow) | **POST** /self-service/fed-cm/token | Submit a FedCM token
*FrontendApi* | [**updateLoginFlow**](docs/Api/FrontendApi.md#updateloginflow) | **POST** /self-service/login | Submit a Login Flow
*FrontendApi* | [**updateLogoutFlow**](docs/Api/FrontendApi.md#updatelogoutflow) | **GET** /self-service/logout | Update Logout Flow
*FrontendApi* | [**updateRecoveryFlow**](docs/Api/FrontendApi.md#updaterecoveryflow) | **POST** /self-service/recovery | Update Recovery Flow
*FrontendApi* | [**updateRegistrationFlow**](docs/Api/FrontendApi.md#updateregistrationflow) | **POST** /self-service/registration | Update Registration Flow
*FrontendApi* | [**updateSettingsFlow**](docs/Api/FrontendApi.md#updatesettingsflow) | **POST** /self-service/settings | Complete Settings Flow
*FrontendApi* | [**updateVerificationFlow**](docs/Api/FrontendApi.md#updateverificationflow) | **POST** /self-service/verification | Complete Verification Flow
*IdentityApi* | [**batchPatchIdentities**](docs/Api/IdentityApi.md#batchpatchidentities) | **PATCH** /admin/identities | Create multiple identities
*IdentityApi* | [**createIdentity**](docs/Api/IdentityApi.md#createidentity) | **POST** /admin/identities | Create an Identity
*IdentityApi* | [**createRecoveryCodeForIdentity**](docs/Api/IdentityApi.md#createrecoverycodeforidentity) | **POST** /admin/recovery/code | Create a Recovery Code
*IdentityApi* | [**createRecoveryLinkForIdentity**](docs/Api/IdentityApi.md#createrecoverylinkforidentity) | **POST** /admin/recovery/link | Create a Recovery Link
*IdentityApi* | [**createTestLoginFlow**](docs/Api/IdentityApi.md#createtestloginflow) | **POST** /admin/test-login-flows | Create a test OIDC login flow
*IdentityApi* | [**deleteIdentity**](docs/Api/IdentityApi.md#deleteidentity) | **DELETE** /admin/identities/{id} | Delete an Identity
*IdentityApi* | [**deleteIdentityCredentials**](docs/Api/IdentityApi.md#deleteidentitycredentials) | **DELETE** /admin/identities/{id}/credentials/{type} | Delete a credential for a specific identity
*IdentityApi* | [**deleteIdentitySessions**](docs/Api/IdentityApi.md#deleteidentitysessions) | **DELETE** /admin/identities/{id}/sessions | Delete &amp; Invalidate an Identity&#39;s Sessions
*IdentityApi* | [**disableSession**](docs/Api/IdentityApi.md#disablesession) | **DELETE** /admin/sessions/{id} | Deactivate a Session
*IdentityApi* | [**extendSession**](docs/Api/IdentityApi.md#extendsession) | **PATCH** /admin/sessions/{id}/extend | Extend a Session
*IdentityApi* | [**getIdentity**](docs/Api/IdentityApi.md#getidentity) | **GET** /admin/identities/{id} | Get an Identity
*IdentityApi* | [**getIdentityByExternalID**](docs/Api/IdentityApi.md#getidentitybyexternalid) | **GET** /admin/identities/by/external/{externalID} | Get an Identity by its External ID
*IdentityApi* | [**getIdentitySchema**](docs/Api/IdentityApi.md#getidentityschema) | **GET** /schemas/{id} | Get Identity JSON Schema
*IdentityApi* | [**getSession**](docs/Api/IdentityApi.md#getsession) | **GET** /admin/sessions/{id} | Get Session
*IdentityApi* | [**listIdentities**](docs/Api/IdentityApi.md#listidentities) | **GET** /admin/identities | List Identities
*IdentityApi* | [**listIdentitySchemas**](docs/Api/IdentityApi.md#listidentityschemas) | **GET** /schemas | Get all Identity Schemas
*IdentityApi* | [**listIdentitySessions**](docs/Api/IdentityApi.md#listidentitysessions) | **GET** /admin/identities/{id}/sessions | List an Identity&#39;s Sessions
*IdentityApi* | [**listSessions**](docs/Api/IdentityApi.md#listsessions) | **GET** /admin/sessions | List All Sessions
*IdentityApi* | [**manageSessions**](docs/Api/IdentityApi.md#managesessions) | **POST** /admin/sessions | Manage sessions in bulk
*IdentityApi* | [**patchIdentity**](docs/Api/IdentityApi.md#patchidentity) | **PATCH** /admin/identities/{id} | Patch an Identity
*IdentityApi* | [**updateIdentity**](docs/Api/IdentityApi.md#updateidentity) | **PUT** /admin/identities/{id} | Update an Identity
*JwkApi* | [**createJsonWebKeySet**](docs/Api/JwkApi.md#createjsonwebkeyset) | **POST** /admin/keys/{set} | Create JSON Web Key
*JwkApi* | [**deleteJsonWebKey**](docs/Api/JwkApi.md#deletejsonwebkey) | **DELETE** /admin/keys/{set}/{kid} | Delete JSON Web Key
*JwkApi* | [**deleteJsonWebKeySet**](docs/Api/JwkApi.md#deletejsonwebkeyset) | **DELETE** /admin/keys/{set} | Delete JSON Web Key Set
*JwkApi* | [**getJsonWebKey**](docs/Api/JwkApi.md#getjsonwebkey) | **GET** /admin/keys/{set}/{kid} | Get JSON Web Key
*JwkApi* | [**getJsonWebKeySet**](docs/Api/JwkApi.md#getjsonwebkeyset) | **GET** /admin/keys/{set} | Retrieve a JSON Web Key Set
*JwkApi* | [**setJsonWebKey**](docs/Api/JwkApi.md#setjsonwebkey) | **PUT** /admin/keys/{set}/{kid} | Set JSON Web Key
*JwkApi* | [**setJsonWebKeySet**](docs/Api/JwkApi.md#setjsonwebkeyset) | **PUT** /admin/keys/{set} | Create or Replace a JSON Web Key Set
*MetadataApi* | [**getVersion**](docs/Api/MetadataApi.md#getversion) | **GET** /version | Return Running Software Version.
*OAuth2Api* | [**acceptOAuth2ConsentRequest**](docs/Api/OAuth2Api.md#acceptoauth2consentrequest) | **PUT** /admin/oauth2/auth/requests/consent/accept | Accept OAuth 2.0 Consent Request
*OAuth2Api* | [**acceptOAuth2LoginRequest**](docs/Api/OAuth2Api.md#acceptoauth2loginrequest) | **PUT** /admin/oauth2/auth/requests/login/accept | Accept OAuth 2.0 Login Request
*OAuth2Api* | [**acceptOAuth2LogoutRequest**](docs/Api/OAuth2Api.md#acceptoauth2logoutrequest) | **PUT** /admin/oauth2/auth/requests/logout/accept | Accept OAuth 2.0 Session Logout Request
*OAuth2Api* | [**acceptUserCodeRequest**](docs/Api/OAuth2Api.md#acceptusercoderequest) | **PUT** /admin/oauth2/auth/requests/device/accept | Accept OAuth 2.0 Device User Code Request
*OAuth2Api* | [**createOAuth2Client**](docs/Api/OAuth2Api.md#createoauth2client) | **POST** /admin/clients | Create OAuth 2.0 Client
*OAuth2Api* | [**deleteOAuth2Client**](docs/Api/OAuth2Api.md#deleteoauth2client) | **DELETE** /admin/clients/{id} | Delete OAuth 2.0 Client
*OAuth2Api* | [**deleteOAuth2Token**](docs/Api/OAuth2Api.md#deleteoauth2token) | **DELETE** /admin/oauth2/tokens | Delete All Access Tokens of an OAuth 2.0 Client
*OAuth2Api* | [**deleteRotatedOAuth2ClientSecrets**](docs/Api/OAuth2Api.md#deleterotatedoauth2clientsecrets) | **DELETE** /admin/clients/{id}/secrets/rotate | Delete Rotated OAuth 2.0 Client Secrets
*OAuth2Api* | [**deleteTrustedOAuth2JwtGrantIssuer**](docs/Api/OAuth2Api.md#deletetrustedoauth2jwtgrantissuer) | **DELETE** /admin/trust/grants/jwt-bearer/issuers/{id} | Delete Trusted OAuth2 JWT Bearer Grant Type Issuer
*OAuth2Api* | [**getOAuth2Client**](docs/Api/OAuth2Api.md#getoauth2client) | **GET** /admin/clients/{id} | Get an OAuth 2.0 Client
*OAuth2Api* | [**getOAuth2ConsentRequest**](docs/Api/OAuth2Api.md#getoauth2consentrequest) | **GET** /admin/oauth2/auth/requests/consent | Get OAuth 2.0 Consent Request
*OAuth2Api* | [**getOAuth2LoginRequest**](docs/Api/OAuth2Api.md#getoauth2loginrequest) | **GET** /admin/oauth2/auth/requests/login | Get OAuth 2.0 Login Request
*OAuth2Api* | [**getOAuth2LogoutRequest**](docs/Api/OAuth2Api.md#getoauth2logoutrequest) | **GET** /admin/oauth2/auth/requests/logout | Get OAuth 2.0 Session Logout Request
*OAuth2Api* | [**getTrustedOAuth2JwtGrantIssuer**](docs/Api/OAuth2Api.md#gettrustedoauth2jwtgrantissuer) | **GET** /admin/trust/grants/jwt-bearer/issuers/{id} | Get Trusted OAuth2 JWT Bearer Grant Type Issuer
*OAuth2Api* | [**introspectOAuth2Token**](docs/Api/OAuth2Api.md#introspectoauth2token) | **POST** /admin/oauth2/introspect | Introspect OAuth2 Access and Refresh Tokens
*OAuth2Api* | [**listOAuth2Clients**](docs/Api/OAuth2Api.md#listoauth2clients) | **GET** /admin/clients | List OAuth 2.0 Clients
*OAuth2Api* | [**listOAuth2ConsentSessions**](docs/Api/OAuth2Api.md#listoauth2consentsessions) | **GET** /admin/oauth2/auth/sessions/consent | List OAuth 2.0 Consent Sessions of a Subject
*OAuth2Api* | [**listTrustedOAuth2JwtGrantIssuers**](docs/Api/OAuth2Api.md#listtrustedoauth2jwtgrantissuers) | **GET** /admin/trust/grants/jwt-bearer/issuers | List Trusted OAuth2 JWT Bearer Grant Type Issuers
*OAuth2Api* | [**oAuth2Authorize**](docs/Api/OAuth2Api.md#oauth2authorize) | **GET** /oauth2/auth | OAuth 2.0 Authorize Endpoint
*OAuth2Api* | [**oAuth2DeviceFlow**](docs/Api/OAuth2Api.md#oauth2deviceflow) | **POST** /oauth2/device/auth | OAuth 2.0 Device Authorization Endpoint
*OAuth2Api* | [**oauth2TokenExchange**](docs/Api/OAuth2Api.md#oauth2tokenexchange) | **POST** /oauth2/token | The OAuth 2.0 Token Endpoint
*OAuth2Api* | [**patchOAuth2Client**](docs/Api/OAuth2Api.md#patchoauth2client) | **PATCH** /admin/clients/{id} | Patch OAuth 2.0 Client
*OAuth2Api* | [**performOAuth2DeviceVerificationFlow**](docs/Api/OAuth2Api.md#performoauth2deviceverificationflow) | **GET** /oauth2/device/verify | OAuth 2.0 Device Verification Endpoint
*OAuth2Api* | [**rejectOAuth2ConsentRequest**](docs/Api/OAuth2Api.md#rejectoauth2consentrequest) | **PUT** /admin/oauth2/auth/requests/consent/reject | Reject OAuth 2.0 Consent Request
*OAuth2Api* | [**rejectOAuth2LoginRequest**](docs/Api/OAuth2Api.md#rejectoauth2loginrequest) | **PUT** /admin/oauth2/auth/requests/login/reject | Reject OAuth 2.0 Login Request
*OAuth2Api* | [**rejectOAuth2LogoutRequest**](docs/Api/OAuth2Api.md#rejectoauth2logoutrequest) | **PUT** /admin/oauth2/auth/requests/logout/reject | Reject OAuth 2.0 Session Logout Request
*OAuth2Api* | [**revokeOAuth2ConsentSessions**](docs/Api/OAuth2Api.md#revokeoauth2consentsessions) | **DELETE** /admin/oauth2/auth/sessions/consent | Revoke OAuth 2.0 Consent Sessions of a Subject
*OAuth2Api* | [**revokeOAuth2LoginSessions**](docs/Api/OAuth2Api.md#revokeoauth2loginsessions) | **DELETE** /admin/oauth2/auth/sessions/login | Revoke OAuth 2.0 Login Sessions by Subject or Session ID
*OAuth2Api* | [**revokeOAuth2Token**](docs/Api/OAuth2Api.md#revokeoauth2token) | **POST** /oauth2/revoke | Revoke OAuth 2.0 Access or Refresh Token
*OAuth2Api* | [**rotateOAuth2ClientSecret**](docs/Api/OAuth2Api.md#rotateoauth2clientsecret) | **POST** /admin/clients/{id}/secrets/rotate | Rotate OAuth 2.0 Client Secret
*OAuth2Api* | [**setOAuth2Client**](docs/Api/OAuth2Api.md#setoauth2client) | **PUT** /admin/clients/{id} | Set OAuth 2.0 Client
*OAuth2Api* | [**setOAuth2ClientLifespans**](docs/Api/OAuth2Api.md#setoauth2clientlifespans) | **PUT** /admin/clients/{id}/lifespans | Set OAuth 2.0 Client Token Lifespans
*OAuth2Api* | [**trustOAuth2JwtGrantIssuer**](docs/Api/OAuth2Api.md#trustoauth2jwtgrantissuer) | **POST** /admin/trust/grants/jwt-bearer/issuers | Trust OAuth2 JWT Bearer Grant Type Issuer
*OidcApi* | [**createOidcDynamicClient**](docs/Api/OidcApi.md#createoidcdynamicclient) | **POST** /oauth2/register | Register OAuth 2.0 Client using OpenID Connect Dynamic Client Registration
*OidcApi* | [**createVerifiableCredential**](docs/Api/OidcApi.md#createverifiablecredential) | **POST** /credentials | Issues a Verifiable Credential
*OidcApi* | [**deleteOidcDynamicClient**](docs/Api/OidcApi.md#deleteoidcdynamicclient) | **DELETE** /oauth2/register/{id} | Delete OAuth 2.0 Client using OpenID Connect Dynamic Client Registration
*OidcApi* | [**getOidcDynamicClient**](docs/Api/OidcApi.md#getoidcdynamicclient) | **GET** /oauth2/register/{id} | Get OAuth 2.0 Client using OpenID Connect Dynamic Client Registration
*OidcApi* | [**getOidcUserInfo**](docs/Api/OidcApi.md#getoidcuserinfo) | **GET** /userinfo | OpenID Connect Userinfo
*OidcApi* | [**revokeOidcSession**](docs/Api/OidcApi.md#revokeoidcsession) | **GET** /oauth2/sessions/logout | OpenID Connect Front- and Back-channel Enabled Logout
*OidcApi* | [**setOidcDynamicClient**](docs/Api/OidcApi.md#setoidcdynamicclient) | **PUT** /oauth2/register/{id} | Set OAuth 2.0 Client using OpenID Connect Dynamic Client Registration
*PermissionApi* | [**batchCheckPermission**](docs/Api/PermissionApi.md#batchcheckpermission) | **POST** /relation-tuples/batch/check | Batch check permissions
*PermissionApi* | [**checkPermission**](docs/Api/PermissionApi.md#checkpermission) | **GET** /relation-tuples/check/openapi | Check a permission
*PermissionApi* | [**checkPermissionOrError**](docs/Api/PermissionApi.md#checkpermissionorerror) | **GET** /relation-tuples/check | Check a permission
*PermissionApi* | [**expandPermissions**](docs/Api/PermissionApi.md#expandpermissions) | **GET** /relation-tuples/expand | Expand a Relationship into permissions.
*PermissionApi* | [**postCheckPermission**](docs/Api/PermissionApi.md#postcheckpermission) | **POST** /relation-tuples/check/openapi | Check a permission
*PermissionApi* | [**postCheckPermissionOrError**](docs/Api/PermissionApi.md#postcheckpermissionorerror) | **POST** /relation-tuples/check | Check a permission
*ProjectApi* | [**createOrganization**](docs/Api/ProjectApi.md#createorganization) | **POST** /projects/{project_id}/organizations | Create an Enterprise SSO Organization
*ProjectApi* | [**createOrganizationOnboardingPortalLink**](docs/Api/ProjectApi.md#createorganizationonboardingportallink) | **POST** /projects/{project_id}/organizations/{organization_id}/onboarding-portal-links | Create organization onboarding portal link
*ProjectApi* | [**createProject**](docs/Api/ProjectApi.md#createproject) | **POST** /projects | Create a Project
*ProjectApi* | [**createProjectApiKey**](docs/Api/ProjectApi.md#createprojectapikey) | **POST** /projects/{project}/tokens | Create project API key
*ProjectApi* | [**deleteOrganization**](docs/Api/ProjectApi.md#deleteorganization) | **DELETE** /projects/{project_id}/organizations/{organization_id} | Delete Enterprise SSO Organization
*ProjectApi* | [**deleteOrganizationOnboardingPortalLink**](docs/Api/ProjectApi.md#deleteorganizationonboardingportallink) | **DELETE** /projects/{project_id}/organizations/{organization_id}/onboarding-portal-links/{onboarding_portal_link_id} | Delete an organization onboarding portal link
*ProjectApi* | [**deleteProjectApiKey**](docs/Api/ProjectApi.md#deleteprojectapikey) | **DELETE** /projects/{project}/tokens/{token_id} | Delete project API key
*ProjectApi* | [**getOrganization**](docs/Api/ProjectApi.md#getorganization) | **GET** /projects/{project_id}/organizations/{organization_id} | Get Enterprise SSO Organization by ID
*ProjectApi* | [**getOrganizationOnboardingPortalLinks**](docs/Api/ProjectApi.md#getorganizationonboardingportallinks) | **GET** /projects/{project_id}/organizations/{organization_id}/onboarding-portal-links | Get the organization onboarding portal links
*ProjectApi* | [**getProject**](docs/Api/ProjectApi.md#getproject) | **GET** /projects/{project_id} | Get an Ory Network Project Configuration
*ProjectApi* | [**getProjectMembers**](docs/Api/ProjectApi.md#getprojectmembers) | **GET** /projects/{project}/members | Get all members associated with this project
*ProjectApi* | [**listOrganizations**](docs/Api/ProjectApi.md#listorganizations) | **GET** /projects/{project_id}/organizations | List all Enterprise SSO organizations
*ProjectApi* | [**listProjectApiKeys**](docs/Api/ProjectApi.md#listprojectapikeys) | **GET** /projects/{project}/tokens | List a project&#39;s API keys
*ProjectApi* | [**listProjects**](docs/Api/ProjectApi.md#listprojects) | **GET** /projects | List All Projects
*ProjectApi* | [**patchProject**](docs/Api/ProjectApi.md#patchproject) | **PATCH** /projects/{project_id} | Patch an Ory Network Project Configuration
*ProjectApi* | [**patchProjectWithRevision**](docs/Api/ProjectApi.md#patchprojectwithrevision) | **PATCH** /projects/{project_id}/revision/{revision_id} | Patch an Ory Network Project Configuration based on a revision ID
*ProjectApi* | [**purgeProject**](docs/Api/ProjectApi.md#purgeproject) | **DELETE** /projects/{project_id} | Irrecoverably purge a project
*ProjectApi* | [**removeProjectMember**](docs/Api/ProjectApi.md#removeprojectmember) | **DELETE** /projects/{project}/members/{member} | Remove a member associated with this project
*ProjectApi* | [**setProject**](docs/Api/ProjectApi.md#setproject) | **PUT** /projects/{project_id} | Update an Ory Network Project Configuration
*ProjectApi* | [**updateOrganization**](docs/Api/ProjectApi.md#updateorganization) | **PUT** /projects/{project_id}/organizations/{organization_id} | Update an Enterprise SSO Organization
*ProjectApi* | [**updateOrganizationOnboardingPortalLink**](docs/Api/ProjectApi.md#updateorganizationonboardingportallink) | **POST** /projects/{project_id}/organizations/{organization_id}/onboarding-portal-links/{onboarding_portal_link_id} | Update organization onboarding portal link
*ProjectApi* | [**validateOpl**](docs/Api/ProjectApi.md#validateopl) | **POST** /projects/{project_id}/opl/validate | Validate an Ory Permission Language document
*RelationshipApi* | [**checkOplSyntax**](docs/Api/RelationshipApi.md#checkoplsyntax) | **POST** /opl/syntax/check | Check the syntax of an OPL file
*RelationshipApi* | [**createRelationship**](docs/Api/RelationshipApi.md#createrelationship) | **PUT** /admin/relation-tuples | Create a Relationship
*RelationshipApi* | [**deleteRelationships**](docs/Api/RelationshipApi.md#deleterelationships) | **DELETE** /admin/relation-tuples | Delete Relationships
*RelationshipApi* | [**getRelationships**](docs/Api/RelationshipApi.md#getrelationships) | **GET** /relation-tuples | Query relationships
*RelationshipApi* | [**listRelationshipNamespaces**](docs/Api/RelationshipApi.md#listrelationshipnamespaces) | **GET** /namespaces | Query namespaces
*RelationshipApi* | [**patchRelationships**](docs/Api/RelationshipApi.md#patchrelationships) | **PATCH** /admin/relation-tuples | Patch Multiple Relationships
*WellknownApi* | [**discoverJsonWebKeys**](docs/Api/WellknownApi.md#discoverjsonwebkeys) | **GET** /.well-known/jwks.json | Discover Well-Known JSON Web Keys
*WellknownApi* | [**discoverOidcConfiguration**](docs/Api/WellknownApi.md#discoveroidcconfiguration) | **GET** /.well-known/openid-configuration | OpenID Connect Discovery
*WorkspaceApi* | [**createWorkspace**](docs/Api/WorkspaceApi.md#createworkspace) | **POST** /workspaces | Create a new workspace
*WorkspaceApi* | [**createWorkspaceApiKey**](docs/Api/WorkspaceApi.md#createworkspaceapikey) | **POST** /workspaces/{workspace}/tokens | Create workspace API key
*WorkspaceApi* | [**deleteWorkspaceApiKey**](docs/Api/WorkspaceApi.md#deleteworkspaceapikey) | **DELETE** /workspaces/{workspace}/tokens/{token_id} | Delete workspace API key
*WorkspaceApi* | [**getWorkspace**](docs/Api/WorkspaceApi.md#getworkspace) | **GET** /workspaces/{workspace} | Get a workspace
*WorkspaceApi* | [**listWorkspaceApiKeys**](docs/Api/WorkspaceApi.md#listworkspaceapikeys) | **GET** /workspaces/{workspace}/tokens | List a workspace&#39;s API keys
*WorkspaceApi* | [**listWorkspaceProjects**](docs/Api/WorkspaceApi.md#listworkspaceprojects) | **GET** /workspaces/{workspace}/projects | List all projects of a workspace
*WorkspaceApi* | [**listWorkspaces**](docs/Api/WorkspaceApi.md#listworkspaces) | **GET** /workspaces | List workspaces the user is a member of
*WorkspaceApi* | [**updateWorkspace**](docs/Api/WorkspaceApi.md#updateworkspace) | **PUT** /workspaces/{workspace} | Update an workspace

## Models

- [AcceptDeviceUserCodeRequest](docs/Model/AcceptDeviceUserCodeRequest.md)
- [AcceptOAuth2ConsentRequest](docs/Model/AcceptOAuth2ConsentRequest.md)
- [AcceptOAuth2ConsentRequestSession](docs/Model/AcceptOAuth2ConsentRequestSession.md)
- [AcceptOAuth2LoginRequest](docs/Model/AcceptOAuth2LoginRequest.md)
- [AccountExperienceColors](docs/Model/AccountExperienceColors.md)
- [AccountExperienceConfiguration](docs/Model/AccountExperienceConfiguration.md)
- [AddProjectToWorkspaceBody](docs/Model/AddProjectToWorkspaceBody.md)
- [AddWorkspaceOrganizationDomainBody](docs/Model/AddWorkspaceOrganizationDomainBody.md)
- [AdminIdentityImportCredentialsLookupSecret](docs/Model/AdminIdentityImportCredentialsLookupSecret.md)
- [AdminIdentityImportCredentialsLookupSecretConfig](docs/Model/AdminIdentityImportCredentialsLookupSecretConfig.md)
- [AdminRevokeImportedApiKeyBody](docs/Model/AdminRevokeImportedApiKeyBody.md)
- [AdminRevokeIssuedApiKeyBody](docs/Model/AdminRevokeIssuedApiKeyBody.md)
- [AdminRotateIssuedApiKeyBody](docs/Model/AdminRotateIssuedApiKeyBody.md)
- [AdminUpdateImportedApiKeyRequest](docs/Model/AdminUpdateImportedApiKeyRequest.md)
- [AdminUpdateIssuedApiKeyRequest](docs/Model/AdminUpdateIssuedApiKeyRequest.md)
- [AiAssistantSessionToken](docs/Model/AiAssistantSessionToken.md)
- [Any](docs/Model/Any.md)
- [Attribute](docs/Model/Attribute.md)
- [AttributeFilter](docs/Model/AttributeFilter.md)
- [AttributesCountDatapoint](docs/Model/AttributesCountDatapoint.md)
- [AuthenticatorAssuranceLevel](docs/Model/AuthenticatorAssuranceLevel.md)
- [BasicOrganization](docs/Model/BasicOrganization.md)
- [BatchCheckPermissionBody](docs/Model/BatchCheckPermissionBody.md)
- [BatchCheckPermissionResult](docs/Model/BatchCheckPermissionResult.md)
- [BatchCreateImportedApiKeysErrorCode](docs/Model/BatchCreateImportedApiKeysErrorCode.md)
- [BatchCreateImportedApiKeysRequest](docs/Model/BatchCreateImportedApiKeysRequest.md)
- [BatchCreateImportedApiKeysResponse](docs/Model/BatchCreateImportedApiKeysResponse.md)
- [BatchCreateImportedApiKeysResult](docs/Model/BatchCreateImportedApiKeysResult.md)
- [BatchPatchIdentitiesResponse](docs/Model/BatchPatchIdentitiesResponse.md)
- [BatchVerifyApiKeysRequest](docs/Model/BatchVerifyApiKeysRequest.md)
- [BatchVerifyApiKeysResponse](docs/Model/BatchVerifyApiKeysResponse.md)
- [BillingPeriodBucket](docs/Model/BillingPeriodBucket.md)
- [CheckOplSyntaxResult](docs/Model/CheckOplSyntaxResult.md)
- [CheckPermissionResult](docs/Model/CheckPermissionResult.md)
- [CheckPermissionResultWithError](docs/Model/CheckPermissionResultWithError.md)
- [CloudAccount](docs/Model/CloudAccount.md)
- [ContinueWith](docs/Model/ContinueWith.md)
- [ContinueWithDeviceAuthnPinEntryUi](docs/Model/ContinueWithDeviceAuthnPinEntryUi.md)
- [ContinueWithDeviceAuthnPinEntryUiData](docs/Model/ContinueWithDeviceAuthnPinEntryUiData.md)
- [ContinueWithRecoveryUi](docs/Model/ContinueWithRecoveryUi.md)
- [ContinueWithRecoveryUiFlow](docs/Model/ContinueWithRecoveryUiFlow.md)
- [ContinueWithRedirectBrowserTo](docs/Model/ContinueWithRedirectBrowserTo.md)
- [ContinueWithSetOrySessionToken](docs/Model/ContinueWithSetOrySessionToken.md)
- [ContinueWithSettingsUi](docs/Model/ContinueWithSettingsUi.md)
- [ContinueWithSettingsUiFlow](docs/Model/ContinueWithSettingsUiFlow.md)
- [ContinueWithVerificationUi](docs/Model/ContinueWithVerificationUi.md)
- [ContinueWithVerificationUiFlow](docs/Model/ContinueWithVerificationUiFlow.md)
- [CourierMessageStatus](docs/Model/CourierMessageStatus.md)
- [CourierMessageType](docs/Model/CourierMessageType.md)
- [CreateCustomDomainBody](docs/Model/CreateCustomDomainBody.md)
- [CreateEventStreamBody](docs/Model/CreateEventStreamBody.md)
- [CreateFedcmFlowResponse](docs/Model/CreateFedcmFlowResponse.md)
- [CreateIdentityBody](docs/Model/CreateIdentityBody.md)
- [CreateInviteResponse](docs/Model/CreateInviteResponse.md)
- [CreateJsonWebKeySet](docs/Model/CreateJsonWebKeySet.md)
- [CreateOnboardingLinkResponse](docs/Model/CreateOnboardingLinkResponse.md)
- [CreateOrganizationOnboardingPortalLinkBody](docs/Model/CreateOrganizationOnboardingPortalLinkBody.md)
- [CreateProjectApiKeyBody](docs/Model/CreateProjectApiKeyBody.md)
- [CreateProjectBody](docs/Model/CreateProjectBody.md)
- [CreateProjectBranding](docs/Model/CreateProjectBranding.md)
- [CreateProjectMemberInviteBody](docs/Model/CreateProjectMemberInviteBody.md)
- [CreateProjectNormalizedPayload](docs/Model/CreateProjectNormalizedPayload.md)
- [CreateRecoveryCodeForIdentityBody](docs/Model/CreateRecoveryCodeForIdentityBody.md)
- [CreateRecoveryLinkForIdentityBody](docs/Model/CreateRecoveryLinkForIdentityBody.md)
- [CreateRelationshipBody](docs/Model/CreateRelationshipBody.md)
- [CreateSubscriptionBody](docs/Model/CreateSubscriptionBody.md)
- [CreateSubscriptionCommon](docs/Model/CreateSubscriptionCommon.md)
- [CreateTestLoginFlowBody](docs/Model/CreateTestLoginFlowBody.md)
- [CreateTestLoginFlowFromOnboardingPortalLinkBody](docs/Model/CreateTestLoginFlowFromOnboardingPortalLinkBody.md)
- [CreateVerifiableCredentialRequestBody](docs/Model/CreateVerifiableCredentialRequestBody.md)
- [CreateWorkspaceApiKeyBody](docs/Model/CreateWorkspaceApiKeyBody.md)
- [CreateWorkspaceBody](docs/Model/CreateWorkspaceBody.md)
- [CreateWorkspaceContactBody](docs/Model/CreateWorkspaceContactBody.md)
- [CreateWorkspaceMemberInviteBody](docs/Model/CreateWorkspaceMemberInviteBody.md)
- [CreateWorkspaceOrganizationBody](docs/Model/CreateWorkspaceOrganizationBody.md)
- [CreateWorkspaceSubscriptionBody](docs/Model/CreateWorkspaceSubscriptionBody.md)
- [CredentialSupportedDraft00](docs/Model/CredentialSupportedDraft00.md)
- [CustomDomain](docs/Model/CustomDomain.md)
- [CustomerPortalAvailability](docs/Model/CustomerPortalAvailability.md)
- [DeleteMySessionsCount](docs/Model/DeleteMySessionsCount.md)
- [DeriveTokenRequest](docs/Model/DeriveTokenRequest.md)
- [DeriveTokenResponse](docs/Model/DeriveTokenResponse.md)
- [DeviceAuthnAndroidAuthorizationList](docs/Model/DeviceAuthnAndroidAuthorizationList.md)
- [DeviceAuthnAndroidKeyDescription](docs/Model/DeviceAuthnAndroidKeyDescription.md)
- [DeviceAuthnAndroidRootOfTrust](docs/Model/DeviceAuthnAndroidRootOfTrust.md)
- [DeviceAuthnAttestation](docs/Model/DeviceAuthnAttestation.md)
- [DeviceAuthnIOSAttStmt](docs/Model/DeviceAuthnIOSAttStmt.md)
- [DeviceAuthnIOSAttestation](docs/Model/DeviceAuthnIOSAttestation.md)
- [DeviceAuthnKey](docs/Model/DeviceAuthnKey.md)
- [DeviceAuthorization](docs/Model/DeviceAuthorization.md)
- [DeviceType](docs/Model/DeviceType.md)
- [DomainVerificationStatus](docs/Model/DomainVerificationStatus.md)
- [ElementsConfiguration](docs/Model/ElementsConfiguration.md)
- [EmailTemplateData](docs/Model/EmailTemplateData.md)
- [EmailTemplateDataBody](docs/Model/EmailTemplateDataBody.md)
- [ErrorAuthenticatorAssuranceLevelNotSatisfied](docs/Model/ErrorAuthenticatorAssuranceLevelNotSatisfied.md)
- [ErrorBrowserLocationChangeRequired](docs/Model/ErrorBrowserLocationChangeRequired.md)
- [ErrorFlowReplaced](docs/Model/ErrorFlowReplaced.md)
- [ErrorGeneric](docs/Model/ErrorGeneric.md)
- [ErrorOAuth2](docs/Model/ErrorOAuth2.md)
- [EventStream](docs/Model/EventStream.md)
- [ExpandedPermissionTree](docs/Model/ExpandedPermissionTree.md)
- [FeatureFlagsCatalogEntry](docs/Model/FeatureFlagsCatalogEntry.md)
- [FeatureOverrideRecord](docs/Model/FeatureOverrideRecord.md)
- [FlowError](docs/Model/FlowError.md)
- [FrontdeskAuditEvent](docs/Model/FrontdeskAuditEvent.md)
- [FrontdeskChangeResult](docs/Model/FrontdeskChangeResult.md)
- [FrontdeskCreateOverridesBody](docs/Model/FrontdeskCreateOverridesBody.md)
- [FrontdeskEffectiveFeature](docs/Model/FrontdeskEffectiveFeature.md)
- [FrontdeskEffectiveFeatures](docs/Model/FrontdeskEffectiveFeatures.md)
- [FrontdeskEndOverrideBody](docs/Model/FrontdeskEndOverrideBody.md)
- [FrontdeskOverrideInput](docs/Model/FrontdeskOverrideInput.md)
- [FrontdeskOverrideValue](docs/Model/FrontdeskOverrideValue.md)
- [FrontdeskProject](docs/Model/FrontdeskProject.md)
- [FrontdeskReleaseOrganizationDomainBody](docs/Model/FrontdeskReleaseOrganizationDomainBody.md)
- [FrontdeskReplaceOverrideBody](docs/Model/FrontdeskReplaceOverrideBody.md)
- [FrontdeskSearchHit](docs/Model/FrontdeskSearchHit.md)
- [FrontdeskSubscription](docs/Model/FrontdeskSubscription.md)
- [FrontdeskSubscriptionDetails](docs/Model/FrontdeskSubscriptionDetails.md)
- [FrontdeskWorkspace](docs/Model/FrontdeskWorkspace.md)
- [GenericError](docs/Model/GenericError.md)
- [GenericErrorContent](docs/Model/GenericErrorContent.md)
- [GenericOIDCProvider](docs/Model/GenericOIDCProvider.md)
- [GenericUsage](docs/Model/GenericUsage.md)
- [GetAttributesCount](docs/Model/GetAttributesCount.md)
- [GetJWKSResponse](docs/Model/GetJWKSResponse.md)
- [GetJWKSResponseJwks](docs/Model/GetJWKSResponseJwks.md)
- [GetJWKSResponseJwksKeysInner](docs/Model/GetJWKSResponseJwksKeysInner.md)
- [GetManagedIdentitySchemaLocation](docs/Model/GetManagedIdentitySchemaLocation.md)
- [GetMetricsCount](docs/Model/GetMetricsCount.md)
- [GetMetricsEventAttributes](docs/Model/GetMetricsEventAttributes.md)
- [GetMetricsEventTypes](docs/Model/GetMetricsEventTypes.md)
- [GetOrganizationResponse](docs/Model/GetOrganizationResponse.md)
- [GetOrganizationsByHostnameResponse](docs/Model/GetOrganizationsByHostnameResponse.md)
- [GetProjectEvents](docs/Model/GetProjectEvents.md)
- [GetProjectEventsBody](docs/Model/GetProjectEventsBody.md)
- [GetProjectMetrics](docs/Model/GetProjectMetrics.md)
- [GetSessionActivity](docs/Model/GetSessionActivity.md)
- [GetVersion200Response](docs/Model/GetVersion200Response.md)
- [HealthNotReadyStatus](docs/Model/HealthNotReadyStatus.md)
- [HealthStatus](docs/Model/HealthStatus.md)
- [IPRestriction](docs/Model/IPRestriction.md)
- [Identity](docs/Model/Identity.md)
- [IdentityCredentials](docs/Model/IdentityCredentials.md)
- [IdentityCredentialsCode](docs/Model/IdentityCredentialsCode.md)
- [IdentityCredentialsCodeAddress](docs/Model/IdentityCredentialsCodeAddress.md)
- [IdentityCredentialsLookupSecretCode](docs/Model/IdentityCredentialsLookupSecretCode.md)
- [IdentityCredentialsOidc](docs/Model/IdentityCredentialsOidc.md)
- [IdentityCredentialsOidcProvider](docs/Model/IdentityCredentialsOidcProvider.md)
- [IdentityCredentialsPassword](docs/Model/IdentityCredentialsPassword.md)
- [IdentityCredentialsWebAuthn](docs/Model/IdentityCredentialsWebAuthn.md)
- [IdentityCredentialsWebAuthnAttestation](docs/Model/IdentityCredentialsWebAuthnAttestation.md)
- [IdentityCredentialsWebAuthnAuthenticator](docs/Model/IdentityCredentialsWebAuthnAuthenticator.md)
- [IdentityCredentialsWebAuthnFlags](docs/Model/IdentityCredentialsWebAuthnFlags.md)
- [IdentityPatch](docs/Model/IdentityPatch.md)
- [IdentityPatchResponse](docs/Model/IdentityPatchResponse.md)
- [IdentitySchemaContainer](docs/Model/IdentitySchemaContainer.md)
- [IdentitySchemaPreset](docs/Model/IdentitySchemaPreset.md)
- [IdentityWithCredentials](docs/Model/IdentityWithCredentials.md)
- [IdentityWithCredentialsOidc](docs/Model/IdentityWithCredentialsOidc.md)
- [IdentityWithCredentialsOidcConfig](docs/Model/IdentityWithCredentialsOidcConfig.md)
- [IdentityWithCredentialsOidcConfigProvider](docs/Model/IdentityWithCredentialsOidcConfigProvider.md)
- [IdentityWithCredentialsPasskey](docs/Model/IdentityWithCredentialsPasskey.md)
- [IdentityWithCredentialsPasskeyConfig](docs/Model/IdentityWithCredentialsPasskeyConfig.md)
- [IdentityWithCredentialsPassword](docs/Model/IdentityWithCredentialsPassword.md)
- [IdentityWithCredentialsPasswordConfig](docs/Model/IdentityWithCredentialsPasswordConfig.md)
- [IdentityWithCredentialsSaml](docs/Model/IdentityWithCredentialsSaml.md)
- [IdentityWithCredentialsSamlConfig](docs/Model/IdentityWithCredentialsSamlConfig.md)
- [IdentityWithCredentialsSamlConfigProvider](docs/Model/IdentityWithCredentialsSamlConfigProvider.md)
- [IdentityWithCredentialsTotp](docs/Model/IdentityWithCredentialsTotp.md)
- [IdentityWithCredentialsTotpConfig](docs/Model/IdentityWithCredentialsTotpConfig.md)
- [IdentityWithCredentialsWebAuthn](docs/Model/IdentityWithCredentialsWebAuthn.md)
- [IdentityWithCredentialsWebAuthnConfig](docs/Model/IdentityWithCredentialsWebAuthnConfig.md)
- [ImportApiKeyRequest](docs/Model/ImportApiKeyRequest.md)
- [ImportedApiKey](docs/Model/ImportedApiKey.md)
- [InternalGetProjectBrandingBody](docs/Model/InternalGetProjectBrandingBody.md)
- [InternalIsAXWelcomeScreenEnabledForProjectBody](docs/Model/InternalIsAXWelcomeScreenEnabledForProjectBody.md)
- [InternalIsOwnerForProjectBySlug](docs/Model/InternalIsOwnerForProjectBySlug.md)
- [InternalIsOwnerForProjectBySlugBody](docs/Model/InternalIsOwnerForProjectBySlugBody.md)
- [IntrospectedOAuth2Token](docs/Model/IntrospectedOAuth2Token.md)
- [IntrospectedOAuth2TokenConfirmation](docs/Model/IntrospectedOAuth2TokenConfirmation.md)
- [InviteTokenBody](docs/Model/InviteTokenBody.md)
- [Invoice](docs/Model/Invoice.md)
- [InvoiceDataV1](docs/Model/InvoiceDataV1.md)
- [IsOwnerForProjectBySlug](docs/Model/IsOwnerForProjectBySlug.md)
- [IssueApiKeyRequest](docs/Model/IssueApiKeyRequest.md)
- [IssueApiKeyResponse](docs/Model/IssueApiKeyResponse.md)
- [IssuedApiKey](docs/Model/IssuedApiKey.md)
- [JsonPatch](docs/Model/JsonPatch.md)
- [JsonWebKey](docs/Model/JsonWebKey.md)
- [JsonWebKeySet](docs/Model/JsonWebKeySet.md)
- [KetoNamespace](docs/Model/KetoNamespace.md)
- [KeyState](docs/Model/KeyState.md)
- [KeyStatus](docs/Model/KeyStatus.md)
- [KeyVisibility](docs/Model/KeyVisibility.md)
- [LineItemV1](docs/Model/LineItemV1.md)
- [ListEventStreams](docs/Model/ListEventStreams.md)
- [ListImportedApiKeysResponse](docs/Model/ListImportedApiKeysResponse.md)
- [ListInvoicesResponse](docs/Model/ListInvoicesResponse.md)
- [ListIssuedApiKeysResponse](docs/Model/ListIssuedApiKeysResponse.md)
- [ListOrganizationsResponse](docs/Model/ListOrganizationsResponse.md)
- [ListWorkspaceContacts](docs/Model/ListWorkspaceContacts.md)
- [ListWorkspaceProjects](docs/Model/ListWorkspaceProjects.md)
- [ListWorkspaces](docs/Model/ListWorkspaces.md)
- [LoginFlow](docs/Model/LoginFlow.md)
- [LoginFlowState](docs/Model/LoginFlowState.md)
- [LoginFlowTestContext](docs/Model/LoginFlowTestContext.md)
- [LoginFlowTestDebugPayload](docs/Model/LoginFlowTestDebugPayload.md)
- [LoginFlowTestSchemaValidationError](docs/Model/LoginFlowTestSchemaValidationError.md)
- [LoginFlowTestStepError](docs/Model/LoginFlowTestStepError.md)
- [LogoutFlow](docs/Model/LogoutFlow.md)
- [LookupSecretUsage](docs/Model/LookupSecretUsage.md)
- [ManageSessionsBody](docs/Model/ManageSessionsBody.md)
- [ManageSessionsResponse](docs/Model/ManageSessionsResponse.md)
- [ManagedIdentitySchema](docs/Model/ManagedIdentitySchema.md)
- [ManagedIdentitySchemaValidationResult](docs/Model/ManagedIdentitySchemaValidationResult.md)
- [MemberInvite](docs/Model/MemberInvite.md)
- [Message](docs/Model/Message.md)
- [MessageDispatch](docs/Model/MessageDispatch.md)
- [MetricsDatapoint](docs/Model/MetricsDatapoint.md)
- [ModelNamespace](docs/Model/ModelNamespace.md)
- [NeedsPrivilegedSessionError](docs/Model/NeedsPrivilegedSessionError.md)
- [NormalizedProject](docs/Model/NormalizedProject.md)
- [NormalizedProjectRevision](docs/Model/NormalizedProjectRevision.md)
- [NormalizedProjectRevisionCourierChannel](docs/Model/NormalizedProjectRevisionCourierChannel.md)
- [NormalizedProjectRevisionHook](docs/Model/NormalizedProjectRevisionHook.md)
- [NormalizedProjectRevisionHookRule](docs/Model/NormalizedProjectRevisionHookRule.md)
- [NormalizedProjectRevisionIdentitySchema](docs/Model/NormalizedProjectRevisionIdentitySchema.md)
- [NormalizedProjectRevisionSAMLProvider](docs/Model/NormalizedProjectRevisionSAMLProvider.md)
- [NormalizedProjectRevisionScimClient](docs/Model/NormalizedProjectRevisionScimClient.md)
- [NormalizedProjectRevisionSessionRiskRule](docs/Model/NormalizedProjectRevisionSessionRiskRule.md)
- [NormalizedProjectRevisionThirdPartyProvider](docs/Model/NormalizedProjectRevisionThirdPartyProvider.md)
- [NormalizedProjectRevisionTokenizerTemplate](docs/Model/NormalizedProjectRevisionTokenizerTemplate.md)
- [NullValue](docs/Model/NullValue.md)
- [OAuth2Client](docs/Model/OAuth2Client.md)
- [OAuth2ClientTokenLifespans](docs/Model/OAuth2ClientTokenLifespans.md)
- [OAuth2ConsentRequest](docs/Model/OAuth2ConsentRequest.md)
- [OAuth2ConsentRequestOpenIDConnectContext](docs/Model/OAuth2ConsentRequestOpenIDConnectContext.md)
- [OAuth2ConsentSession](docs/Model/OAuth2ConsentSession.md)
- [OAuth2LoginRequest](docs/Model/OAuth2LoginRequest.md)
- [OAuth2LogoutRequest](docs/Model/OAuth2LogoutRequest.md)
- [OAuth2RedirectTo](docs/Model/OAuth2RedirectTo.md)
- [OAuth2TokenExchange](docs/Model/OAuth2TokenExchange.md)
- [OidcConfiguration](docs/Model/OidcConfiguration.md)
- [OidcUserInfo](docs/Model/OidcUserInfo.md)
- [OnboardingPortalLink](docs/Model/OnboardingPortalLink.md)
- [OnboardingPortalOrganization](docs/Model/OnboardingPortalOrganization.md)
- [OnboardingPortalTestLoginFlow](docs/Model/OnboardingPortalTestLoginFlow.md)
- [OplParseError](docs/Model/OplParseError.md)
- [OplSourcePosition](docs/Model/OplSourcePosition.md)
- [OplValidateResult](docs/Model/OplValidateResult.md)
- [Organization](docs/Model/Organization.md)
- [OrganizationBody](docs/Model/OrganizationBody.md)
- [OrganizationByHostname](docs/Model/OrganizationByHostname.md)
- [OrganizationOnboardingPortalLinksResponse](docs/Model/OrganizationOnboardingPortalLinksResponse.md)
- [PINConfig](docs/Model/PINConfig.md)
- [ParseError](docs/Model/ParseError.md)
- [PatchIdentitiesBody](docs/Model/PatchIdentitiesBody.md)
- [PatchWorkspaceContactBody](docs/Model/PatchWorkspaceContactBody.md)
- [PatchWorkspaceMemberBody](docs/Model/PatchWorkspaceMemberBody.md)
- [PerformNativeLogoutBody](docs/Model/PerformNativeLogoutBody.md)
- [PermissionsOnWorkspace](docs/Model/PermissionsOnWorkspace.md)
- [PlanDetails](docs/Model/PlanDetails.md)
- [PostCheckPermissionBody](docs/Model/PostCheckPermissionBody.md)
- [PostCheckPermissionOrErrorBody](docs/Model/PostCheckPermissionOrErrorBody.md)
- [Project](docs/Model/Project.md)
- [ProjectApiKey](docs/Model/ProjectApiKey.md)
- [ProjectBranding](docs/Model/ProjectBranding.md)
- [ProjectBrandingColors](docs/Model/ProjectBrandingColors.md)
- [ProjectBrandingTheme](docs/Model/ProjectBrandingTheme.md)
- [ProjectCors](docs/Model/ProjectCors.md)
- [ProjectEventsDatapoint](docs/Model/ProjectEventsDatapoint.md)
- [ProjectHost](docs/Model/ProjectHost.md)
- [ProjectMember](docs/Model/ProjectMember.md)
- [ProjectMetadata](docs/Model/ProjectMetadata.md)
- [ProjectServiceAccountExperience](docs/Model/ProjectServiceAccountExperience.md)
- [ProjectServiceIdentity](docs/Model/ProjectServiceIdentity.md)
- [ProjectServiceOAuth2](docs/Model/ProjectServiceOAuth2.md)
- [ProjectServicePermission](docs/Model/ProjectServicePermission.md)
- [ProjectServiceTalos](docs/Model/ProjectServiceTalos.md)
- [ProjectServices](docs/Model/ProjectServices.md)
- [Provider](docs/Model/Provider.md)
- [PublicMemberInvite](docs/Model/PublicMemberInvite.md)
- [QuotaUsage](docs/Model/QuotaUsage.md)
- [RateLimitPolicy](docs/Model/RateLimitPolicy.md)
- [RecoveryCodeForIdentity](docs/Model/RecoveryCodeForIdentity.md)
- [RecoveryFlow](docs/Model/RecoveryFlow.md)
- [RecoveryFlowState](docs/Model/RecoveryFlowState.md)
- [RecoveryIdentityAddress](docs/Model/RecoveryIdentityAddress.md)
- [RecoveryLinkForIdentity](docs/Model/RecoveryLinkForIdentity.md)
- [RegistrationFlow](docs/Model/RegistrationFlow.md)
- [RegistrationFlowState](docs/Model/RegistrationFlowState.md)
- [RejectOAuth2Request](docs/Model/RejectOAuth2Request.md)
- [RelationQuery](docs/Model/RelationQuery.md)
- [Relationship](docs/Model/Relationship.md)
- [RelationshipNamespaces](docs/Model/RelationshipNamespaces.md)
- [RelationshipPatch](docs/Model/RelationshipPatch.md)
- [Relationships](docs/Model/Relationships.md)
- [RevisionAccountExperienceCustomTranslation](docs/Model/RevisionAccountExperienceCustomTranslation.md)
- [RevocationReason](docs/Model/RevocationReason.md)
- [RotateIssuedApiKeyResponse](docs/Model/RotateIssuedApiKeyResponse.md)
- [RotateOAuth2ClientSecretBody](docs/Model/RotateOAuth2ClientSecretBody.md)
- [RotateTalosKeyBody](docs/Model/RotateTalosKeyBody.md)
- [SchemaPatch](docs/Model/SchemaPatch.md)
- [SelfRevokeApiKeyRequest](docs/Model/SelfRevokeApiKeyRequest.md)
- [SelfServiceFlowExpiredError](docs/Model/SelfServiceFlowExpiredError.md)
- [Session](docs/Model/Session.md)
- [SessionActivityDatapoint](docs/Model/SessionActivityDatapoint.md)
- [SessionAuthenticationMethod](docs/Model/SessionAuthenticationMethod.md)
- [SessionDevice](docs/Model/SessionDevice.md)
- [SetCustomDomainBody](docs/Model/SetCustomDomainBody.md)
- [SetEventStreamBody](docs/Model/SetEventStreamBody.md)
- [SetOrganizationFromOnboardingPortalLinkBody](docs/Model/SetOrganizationFromOnboardingPortalLinkBody.md)
- [SetProject](docs/Model/SetProject.md)
- [SetProjectBrandingThemeBody](docs/Model/SetProjectBrandingThemeBody.md)
- [SettingsFlow](docs/Model/SettingsFlow.md)
- [SettingsFlowState](docs/Model/SettingsFlowState.md)
- [SourcePosition](docs/Model/SourcePosition.md)
- [Status](docs/Model/Status.md)
- [SubjectSet](docs/Model/SubjectSet.md)
- [Subscription](docs/Model/Subscription.md)
- [SuccessfulCodeExchangeResponse](docs/Model/SuccessfulCodeExchangeResponse.md)
- [SuccessfulNativeLogin](docs/Model/SuccessfulNativeLogin.md)
- [SuccessfulNativeRegistration](docs/Model/SuccessfulNativeRegistration.md)
- [SuccessfulProjectUpdate](docs/Model/SuccessfulProjectUpdate.md)
- [TalosRetiredValue](docs/Model/TalosRetiredValue.md)
- [TaxLineItem](docs/Model/TaxLineItem.md)
- [TimeInterval](docs/Model/TimeInterval.md)
- [Token](docs/Model/Token.md)
- [TokenAlgorithm](docs/Model/TokenAlgorithm.md)
- [TokenPagination](docs/Model/TokenPagination.md)
- [TokenPaginationHeaders](docs/Model/TokenPaginationHeaders.md)
- [TrustOAuth2JwtGrantIssuer](docs/Model/TrustOAuth2JwtGrantIssuer.md)
- [TrustedOAuth2JwtGrantIssuer](docs/Model/TrustedOAuth2JwtGrantIssuer.md)
- [TrustedOAuth2JwtGrantJsonWebKey](docs/Model/TrustedOAuth2JwtGrantJsonWebKey.md)
- [UiContainer](docs/Model/UiContainer.md)
- [UiNode](docs/Model/UiNode.md)
- [UiNodeAnchorAttributes](docs/Model/UiNodeAnchorAttributes.md)
- [UiNodeAttributes](docs/Model/UiNodeAttributes.md)
- [UiNodeDivisionAttributes](docs/Model/UiNodeDivisionAttributes.md)
- [UiNodeImageAttributes](docs/Model/UiNodeImageAttributes.md)
- [UiNodeInputAttributes](docs/Model/UiNodeInputAttributes.md)
- [UiNodeInputAttributesOption](docs/Model/UiNodeInputAttributesOption.md)
- [UiNodeMeta](docs/Model/UiNodeMeta.md)
- [UiNodeScriptAttributes](docs/Model/UiNodeScriptAttributes.md)
- [UiNodeTextAttributes](docs/Model/UiNodeTextAttributes.md)
- [UiText](docs/Model/UiText.md)
- [UpdateFedcmFlowBody](docs/Model/UpdateFedcmFlowBody.md)
- [UpdateIdentityBody](docs/Model/UpdateIdentityBody.md)
- [UpdateLoginFlowBody](docs/Model/UpdateLoginFlowBody.md)
- [UpdateLoginFlowWithCodeMethod](docs/Model/UpdateLoginFlowWithCodeMethod.md)
- [UpdateLoginFlowWithDeviceAuthnMethod](docs/Model/UpdateLoginFlowWithDeviceAuthnMethod.md)
- [UpdateLoginFlowWithIdentifierFirstMethod](docs/Model/UpdateLoginFlowWithIdentifierFirstMethod.md)
- [UpdateLoginFlowWithLookupSecretMethod](docs/Model/UpdateLoginFlowWithLookupSecretMethod.md)
- [UpdateLoginFlowWithOidcMethod](docs/Model/UpdateLoginFlowWithOidcMethod.md)
- [UpdateLoginFlowWithPasskeyMethod](docs/Model/UpdateLoginFlowWithPasskeyMethod.md)
- [UpdateLoginFlowWithPasswordMethod](docs/Model/UpdateLoginFlowWithPasswordMethod.md)
- [UpdateLoginFlowWithSamlMethod](docs/Model/UpdateLoginFlowWithSamlMethod.md)
- [UpdateLoginFlowWithTotpMethod](docs/Model/UpdateLoginFlowWithTotpMethod.md)
- [UpdateLoginFlowWithWebAuthnMethod](docs/Model/UpdateLoginFlowWithWebAuthnMethod.md)
- [UpdateOrganizationOnboardingPortalLinkBody](docs/Model/UpdateOrganizationOnboardingPortalLinkBody.md)
- [UpdateRecoveryFlowBody](docs/Model/UpdateRecoveryFlowBody.md)
- [UpdateRecoveryFlowWithCodeMethod](docs/Model/UpdateRecoveryFlowWithCodeMethod.md)
- [UpdateRecoveryFlowWithLinkMethod](docs/Model/UpdateRecoveryFlowWithLinkMethod.md)
- [UpdateRegistrationFlowBody](docs/Model/UpdateRegistrationFlowBody.md)
- [UpdateRegistrationFlowWithCodeMethod](docs/Model/UpdateRegistrationFlowWithCodeMethod.md)
- [UpdateRegistrationFlowWithOidcMethod](docs/Model/UpdateRegistrationFlowWithOidcMethod.md)
- [UpdateRegistrationFlowWithPasskeyMethod](docs/Model/UpdateRegistrationFlowWithPasskeyMethod.md)
- [UpdateRegistrationFlowWithPasswordMethod](docs/Model/UpdateRegistrationFlowWithPasswordMethod.md)
- [UpdateRegistrationFlowWithProfileMethod](docs/Model/UpdateRegistrationFlowWithProfileMethod.md)
- [UpdateRegistrationFlowWithSamlMethod](docs/Model/UpdateRegistrationFlowWithSamlMethod.md)
- [UpdateRegistrationFlowWithWebAuthnMethod](docs/Model/UpdateRegistrationFlowWithWebAuthnMethod.md)
- [UpdateSettingsFlowBody](docs/Model/UpdateSettingsFlowBody.md)
- [UpdateSettingsFlowWithDeviceAuthnMethod](docs/Model/UpdateSettingsFlowWithDeviceAuthnMethod.md)
- [UpdateSettingsFlowWithDeviceAuthnMethodRegister](docs/Model/UpdateSettingsFlowWithDeviceAuthnMethodRegister.md)
- [UpdateSettingsFlowWithDeviceAuthnMethodRotateSecret](docs/Model/UpdateSettingsFlowWithDeviceAuthnMethodRotateSecret.md)
- [UpdateSettingsFlowWithLookupMethod](docs/Model/UpdateSettingsFlowWithLookupMethod.md)
- [UpdateSettingsFlowWithOidcMethod](docs/Model/UpdateSettingsFlowWithOidcMethod.md)
- [UpdateSettingsFlowWithPasskeyMethod](docs/Model/UpdateSettingsFlowWithPasskeyMethod.md)
- [UpdateSettingsFlowWithPasswordMethod](docs/Model/UpdateSettingsFlowWithPasswordMethod.md)
- [UpdateSettingsFlowWithProfileMethod](docs/Model/UpdateSettingsFlowWithProfileMethod.md)
- [UpdateSettingsFlowWithSamlMethod](docs/Model/UpdateSettingsFlowWithSamlMethod.md)
- [UpdateSettingsFlowWithTotpMethod](docs/Model/UpdateSettingsFlowWithTotpMethod.md)
- [UpdateSettingsFlowWithWebAuthnMethod](docs/Model/UpdateSettingsFlowWithWebAuthnMethod.md)
- [UpdateSubscriptionBody](docs/Model/UpdateSubscriptionBody.md)
- [UpdateVerificationFlowBody](docs/Model/UpdateVerificationFlowBody.md)
- [UpdateVerificationFlowWithCodeMethod](docs/Model/UpdateVerificationFlowWithCodeMethod.md)
- [UpdateVerificationFlowWithLinkMethod](docs/Model/UpdateVerificationFlowWithLinkMethod.md)
- [UpdateWorkspaceBody](docs/Model/UpdateWorkspaceBody.md)
- [UpdateWorkspaceOrganizationBody](docs/Model/UpdateWorkspaceOrganizationBody.md)
- [Usage](docs/Model/Usage.md)
- [UserVerification](docs/Model/UserVerification.md)
- [ValidateBaseURLRewriteRequest](docs/Model/ValidateBaseURLRewriteRequest.md)
- [ValidateBaseURLRewriteResponse](docs/Model/ValidateBaseURLRewriteResponse.md)
- [VerifiableCredentialPrimingResponse](docs/Model/VerifiableCredentialPrimingResponse.md)
- [VerifiableCredentialProof](docs/Model/VerifiableCredentialProof.md)
- [VerifiableCredentialResponse](docs/Model/VerifiableCredentialResponse.md)
- [VerifiableIdentityAddress](docs/Model/VerifiableIdentityAddress.md)
- [VerificationErrorCode](docs/Model/VerificationErrorCode.md)
- [VerificationFlow](docs/Model/VerificationFlow.md)
- [VerificationFlowState](docs/Model/VerificationFlowState.md)
- [VerifyApiKeyRequest](docs/Model/VerifyApiKeyRequest.md)
- [VerifyApiKeyResponse](docs/Model/VerifyApiKeyResponse.md)
- [Version](docs/Model/Version.md)
- [Warning](docs/Model/Warning.md)
- [WebAuthnRelatedOrigins](docs/Model/WebAuthnRelatedOrigins.md)
- [Workspace](docs/Model/Workspace.md)
- [WorkspaceApiKey](docs/Model/WorkspaceApiKey.md)
- [WorkspaceContact](docs/Model/WorkspaceContact.md)
- [WorkspaceContactRecipient](docs/Model/WorkspaceContactRecipient.md)
- [WorkspaceContactRecipientInput](docs/Model/WorkspaceContactRecipientInput.md)
- [WorkspaceOrganization](docs/Model/WorkspaceOrganization.md)

## Authorization

Authentication schemes defined for the API:
### basic

- **Type**: HTTP basic authentication

### bearer

- **Type**: Bearer authentication

### oauth2

- **Type**: `OAuth`
- **Flow**: `accessCode`
- **Authorization URL**: `oauth2/auth`
- **Scopes**: 
    - **offline**: A scope required when requesting refresh tokens (alias for `offline_access`)
    - **offline_access**: A scope required when requesting refresh tokens
    - **openid**: Request an OpenID Connect ID Token

### oryAccessToken

- **Type**: Bearer authentication

### oryWorkspaceApiKey

- **Type**: Bearer authentication

## Tests

To run the tests, use:

```bash
composer install
vendor/bin/phpunit
```

## Author

support@ory.sh

## About this package

This PHP package is automatically generated by the [OpenAPI Generator](https://openapi-generator.tech) project:

- API version: `v1.22.104`
    - Generator version: `7.17.0`
- Build package: `org.openapitools.codegen.languages.PhpClientCodegen`
