# FrontendApi

All URIs are relative to *https://playground.projects.oryapis.com*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**createBrowserLoginFlow**](FrontendApi.md#createbrowserloginflow) | **GET** /self-service/login/browser | Create Login Flow for Browsers |
| [**createBrowserLogoutFlow**](FrontendApi.md#createbrowserlogoutflow) | **GET** /self-service/logout/browser | Create a Logout URL for Browsers |
| [**createBrowserRecoveryFlow**](FrontendApi.md#createbrowserrecoveryflow) | **GET** /self-service/recovery/browser | Create Recovery Flow for Browsers |
| [**createBrowserRegistrationFlow**](FrontendApi.md#createbrowserregistrationflow) | **GET** /self-service/registration/browser | Create Registration Flow for Browsers |
| [**createBrowserSettingsFlow**](FrontendApi.md#createbrowsersettingsflow) | **GET** /self-service/settings/browser | Create Settings Flow for Browsers |
| [**createBrowserVerificationFlow**](FrontendApi.md#createbrowserverificationflow) | **GET** /self-service/verification/browser | Create Verification Flow for Browser Clients |
| [**createFedcmFlow**](FrontendApi.md#createfedcmflow) | **GET** /self-service/fed-cm/parameters | Get FedCM Parameters |
| [**createIdPInitiatedSamlBrowserLoginFlow**](FrontendApi.md#createidpinitiatedsamlbrowserloginflow) | **GET** /self-service/methods/saml/idp-initiated/{provider} | Complete IdP-Initiated SAML Login for Browsers |
| [**createNativeLoginFlow**](FrontendApi.md#createnativeloginflow) | **GET** /self-service/login/api | Create Login Flow for Native Apps |
| [**createNativeRecoveryFlow**](FrontendApi.md#createnativerecoveryflow) | **GET** /self-service/recovery/api | Create Recovery Flow for Native Apps |
| [**createNativeRegistrationFlow**](FrontendApi.md#createnativeregistrationflow) | **GET** /self-service/registration/api | Create Registration Flow for Native Apps |
| [**createNativeSettingsFlow**](FrontendApi.md#createnativesettingsflow) | **GET** /self-service/settings/api | Create Settings Flow for Native Apps |
| [**createNativeVerificationFlow**](FrontendApi.md#createnativeverificationflow) | **GET** /self-service/verification/api | Create Verification Flow for Native Apps |
| [**deleteTestLoginFlow**](FrontendApi.md#deletetestloginflow) | **DELETE** /self-service/login/test | Delete a test OIDC login flow |
| [**disableMyOtherSessions**](FrontendApi.md#disablemyothersessions) | **DELETE** /sessions | Disable my other sessions |
| [**disableMySession**](FrontendApi.md#disablemysession) | **DELETE** /sessions/{id} | Disable one of my sessions |
| [**exchangeSessionToken**](FrontendApi.md#exchangesessiontoken) | **GET** /sessions/token-exchange | Exchange Session Token |
| [**getFlowError**](FrontendApi.md#getflowerror) | **GET** /self-service/errors | Get User-Flow Errors |
| [**getLoginFlow**](FrontendApi.md#getloginflow) | **GET** /self-service/login/flows | Get Login Flow |
| [**getRecoveryFlow**](FrontendApi.md#getrecoveryflow) | **GET** /self-service/recovery/flows | Get Recovery Flow |
| [**getRegistrationFlow**](FrontendApi.md#getregistrationflow) | **GET** /self-service/registration/flows | Get Registration Flow |
| [**getSamlAuthnRequestForm**](FrontendApi.md#getsamlauthnrequestform) | **GET** /self-service/methods/saml/authn-request | Get the Native SAML AuthnRequest Form |
| [**getSamlMetadata**](FrontendApi.md#getsamlmetadata) | **GET** /self-service/methods/saml/metadata | Get SAML SP Metadata |
| [**getSamlProviderMetadata**](FrontendApi.md#getsamlprovidermetadata) | **GET** /self-service/methods/saml/metadata/{provider} | Get Per-Connection SAML SP Metadata |
| [**getSettingsFlow**](FrontendApi.md#getsettingsflow) | **GET** /self-service/settings/flows | Get Settings Flow |
| [**getVerificationFlow**](FrontendApi.md#getverificationflow) | **GET** /self-service/verification/flows | Get Verification Flow |
| [**getWebAuthnJavaScript**](FrontendApi.md#getwebauthnjavascript) | **GET** /.well-known/ory/webauthn.js | Get WebAuthn JavaScript |
| [**getWebAuthnRelatedOrigins**](FrontendApi.md#getwebauthnrelatedorigins) | **GET** /.well-known/webauthn | Get WebAuthn Related Origins |
| [**getWellKnownChangePassword**](FrontendApi.md#getwellknownchangepassword) | **GET** /.well-known/change-password | Change Password URL |
| [**initSamlLogin**](FrontendApi.md#initsamllogin) | **GET** /self-service/methods/saml/init/{provider} | Initiate Native SAML Sign-In |
| [**initSamlLoginRequest**](FrontendApi.md#initsamlloginrequest) | **POST** /self-service/methods/saml/init/{provider} | Initiate Native SAML Sign-In (Direct POST) |
| [**listMySessions**](FrontendApi.md#listmysessions) | **GET** /sessions | Get My Active Sessions |
| [**performNativeLogout**](FrontendApi.md#performnativelogout) | **DELETE** /self-service/logout/api | Perform Logout for Native Apps |
| [**submitSamlAssertion**](FrontendApi.md#submitsamlassertion) | **POST** /self-service/methods/saml/acs/{provider} | Native SAML Assertion Consumer Service (ACS) |
| [**toSession**](FrontendApi.md#tosession) | **GET** /sessions/whoami | Check Who the Current HTTP Session Belongs To |
| [**updateFedcmFlow**](FrontendApi.md#updatefedcmflow) | **POST** /self-service/fed-cm/token | Submit a FedCM token |
| [**updateLoginFlow**](FrontendApi.md#updateloginflow) | **POST** /self-service/login | Submit a Login Flow |
| [**updateLogoutFlow**](FrontendApi.md#updatelogoutflow) | **GET** /self-service/logout | Update Logout Flow |
| [**updateRecoveryFlow**](FrontendApi.md#updaterecoveryflow) | **POST** /self-service/recovery | Update Recovery Flow |
| [**updateRegistrationFlow**](FrontendApi.md#updateregistrationflow) | **POST** /self-service/registration | Update Registration Flow |
| [**updateSettingsFlow**](FrontendApi.md#updatesettingsflow) | **POST** /self-service/settings | Complete Settings Flow |
| [**updateVerificationFlow**](FrontendApi.md#updateverificationflow) | **POST** /self-service/verification | Complete Verification Flow |



## createBrowserLoginFlow

> LoginFlow createBrowserLoginFlow(refresh, aal, returnTo, cookie, loginChallenge, organization, via, identitySchema)

Create Login Flow for Browsers

This endpoint initializes a browser-based user login flow. This endpoint will set the appropriate cookies and anti-CSRF measures required for browser-based flows.  If this endpoint is opened as a link in the browser, it will be redirected to &#x60;selfservice.flows.login.ui_url&#x60; with the flow ID set as the query parameter &#x60;?flow&#x3D;&#x60;. If a valid user session exists already, the browser will be redirected to &#x60;urls.default_redirect_url&#x60; unless the query parameter &#x60;?refresh&#x3D;true&#x60; was set.  If this endpoint is called via an AJAX request, the response contains the flow without a redirect. In the case of an error, the &#x60;error.id&#x60; of the JSON response body can be one of:  - &#x60;session_already_available&#x60;: The user is already signed in. - &#x60;session_aal1_required&#x60;: Multi-factor auth (e.g. 2fa) was requested but the user has no session yet. - &#x60;session_aal2_enrollment_required&#x60;: Second-factor auth is required but the identity has no second factor enrolled. Follow &#x60;redirect_browser_to&#x60; to the settings flow to enroll one. - &#x60;security_csrf_violation&#x60;: Unable to fetch the flow because a CSRF violation occurred. - &#x60;security_identity_mismatch&#x60;: The requested &#x60;?return_to&#x60; address is not allowed to be used. Adjust this in the configuration!  The optional query parameter login_challenge is set when using Kratos with Hydra in an OAuth2 flow. See the oauth2_provider.url configuration option.  This endpoint is NOT INTENDED for clients that do not have a browser (Chrome, Firefox, ...) as cookies are needed.  More information can be found at [Ory Kratos User Login](https://www.ory.com/docs/kratos/self-service/flows/user-login) and [User Registration Documentation](https://www.ory.com/docs/kratos/self-service/flows/user-registration).

### Example

```ts
import {
  Configuration,
  FrontendApi,
} from '@ory/client-fetch';
import type { CreateBrowserLoginFlowRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const api = new FrontendApi();

  const body = {
    // boolean | Refresh a login session  If set to true, this will refresh an existing login session by asking the user to sign in again. This will reset the authenticated_at time of the session. (optional)
    refresh: true,
    // string | Request a Specific AuthenticationMethod Assurance Level  Use this parameter to upgrade an existing session\'s authenticator assurance level (AAL). This allows you to ask for multi-factor authentication. When an identity sign in using e.g. username+password, the AAL is 1. If you wish to \"upgrade\" the session\'s security by asking the user to perform TOTP / WebAuth/ ... you would set this to \"aal2\". (optional)
    aal: aal_example,
    // string | The URL to return the browser to after the flow was completed. (optional)
    returnTo: returnTo_example,
    // string | HTTP Cookies  When using the SDK in a browser app, on the server side you must include the HTTP Cookie Header sent by the client to your server here. This ensures that CSRF and session cookies are respected. (optional)
    cookie: cookie_example,
    // string | An optional Hydra login challenge. If present, Kratos will cooperate with Ory Hydra to act as an OAuth2 identity provider.  The value for this parameter comes from `login_challenge` URL Query parameter sent to your application (e.g. `/login?login_challenge=abcde`). (optional)
    loginChallenge: loginChallenge_example,
    // string | An optional organization ID that should be used for logging this user in. This parameter is only effective in the Ory Network. (optional)
    organization: organization_example,
    // string | Via should contain the identity\'s credential the code should be sent to. Only relevant in aal2 flows.  DEPRECATED: This field is deprecated. Please remove it from your requests. The user will now see a choice of MFA credentials to choose from to perform the second factor instead. (optional)
    via: via_example,
    // string | An optional identity schema to use for the login flow. (optional)
    identitySchema: identitySchema_example,
  } satisfies CreateBrowserLoginFlowRequest;

  try {
    const data = await api.createBrowserLoginFlow(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **refresh** | `boolean` | Refresh a login session  If set to true, this will refresh an existing login session by asking the user to sign in again. This will reset the authenticated_at time of the session. | [Optional] [Defaults to `undefined`] |
| **aal** | `string` | Request a Specific AuthenticationMethod Assurance Level  Use this parameter to upgrade an existing session\&#39;s authenticator assurance level (AAL). This allows you to ask for multi-factor authentication. When an identity sign in using e.g. username+password, the AAL is 1. If you wish to \&quot;upgrade\&quot; the session\&#39;s security by asking the user to perform TOTP / WebAuth/ ... you would set this to \&quot;aal2\&quot;. | [Optional] [Defaults to `undefined`] |
| **returnTo** | `string` | The URL to return the browser to after the flow was completed. | [Optional] [Defaults to `undefined`] |
| **cookie** | `string` | HTTP Cookies  When using the SDK in a browser app, on the server side you must include the HTTP Cookie Header sent by the client to your server here. This ensures that CSRF and session cookies are respected. | [Optional] [Defaults to `undefined`] |
| **loginChallenge** | `string` | An optional Hydra login challenge. If present, Kratos will cooperate with Ory Hydra to act as an OAuth2 identity provider.  The value for this parameter comes from &#x60;login_challenge&#x60; URL Query parameter sent to your application (e.g. &#x60;/login?login_challenge&#x3D;abcde&#x60;). | [Optional] [Defaults to `undefined`] |
| **organization** | `string` | An optional organization ID that should be used for logging this user in. This parameter is only effective in the Ory Network. | [Optional] [Defaults to `undefined`] |
| **via** | `string` | Via should contain the identity\&#39;s credential the code should be sent to. Only relevant in aal2 flows.  DEPRECATED: This field is deprecated. Please remove it from your requests. The user will now see a choice of MFA credentials to choose from to perform the second factor instead. | [Optional] [Defaults to `undefined`] |
| **identitySchema** | `string` | An optional identity schema to use for the login flow. | [Optional] [Defaults to `undefined`] |

### Return type

[**LoginFlow**](LoginFlow.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Login Flow |  -  |
| **303** | Empty responses are sent when, for example, resources are deleted. The HTTP status code for empty responses is typically 201. |  -  |
| **400** | JSON API Error Response |  -  |
| **403** | JSON API Error Response |  -  |
| **0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## createBrowserLogoutFlow

> LogoutFlow createBrowserLogoutFlow(cookie, returnTo)

Create a Logout URL for Browsers

This endpoint initializes a browser-based user logout flow and a URL which can be used to log out the user.  This endpoint is NOT INTENDED for API clients and only works with browsers (Chrome, Firefox, ...). For API clients you can call the &#x60;/self-service/logout/api&#x60; URL directly with the Ory Session Token.  The URL is only valid for the currently signed in user. If no user is signed in, this endpoint returns a 401 error.  When calling this endpoint from a backend, please ensure to properly forward the HTTP cookies.

### Example

```ts
import {
  Configuration,
  FrontendApi,
} from '@ory/client-fetch';
import type { CreateBrowserLogoutFlowRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const api = new FrontendApi();

  const body = {
    // string | HTTP Cookies  If you call this endpoint from a backend, please include the original Cookie header in the request. (optional)
    cookie: cookie_example,
    // string | Return to URL  The URL to which the browser should be redirected to after the logout has been performed. (optional)
    returnTo: returnTo_example,
  } satisfies CreateBrowserLogoutFlowRequest;

  try {
    const data = await api.createBrowserLogoutFlow(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **cookie** | `string` | HTTP Cookies  If you call this endpoint from a backend, please include the original Cookie header in the request. | [Optional] [Defaults to `undefined`] |
| **returnTo** | `string` | Return to URL  The URL to which the browser should be redirected to after the logout has been performed. | [Optional] [Defaults to `undefined`] |

### Return type

[**LogoutFlow**](LogoutFlow.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Logout Flow |  -  |
| **400** | JSON API Error Response |  -  |
| **401** | JSON API Error Response |  -  |
| **500** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## createBrowserRecoveryFlow

> RecoveryFlow createBrowserRecoveryFlow(returnTo, skipSettings)

Create Recovery Flow for Browsers

This endpoint initializes a browser-based account recovery flow. Once initialized, the browser will be redirected to &#x60;selfservice.flows.recovery.ui_url&#x60; with the flow ID set as the query parameter &#x60;?flow&#x3D;&#x60;. If a valid user session exists, the browser is returned to the configured return URL.  If this endpoint is called via an AJAX request, the response contains the recovery flow without any redirects or a 400 bad request error if the user is already authenticated.  This endpoint is NOT INTENDED for clients that do not have a browser (Chrome, Firefox, ...) as cookies are needed.  More information can be found at [Ory Kratos Account Recovery Documentation](../self-service/flows/account-recovery).

### Example

```ts
import {
  Configuration,
  FrontendApi,
} from '@ory/client-fetch';
import type { CreateBrowserRecoveryFlowRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const api = new FrontendApi();

  const body = {
    // string | The URL to return the browser to after the flow was completed. (optional)
    returnTo: returnTo_example,
    // string | Skip redirection to the settings UI after the recovery flow was completed. Instead, the user will be redirected to the URL specified in `return_to` query parameter or the default return URL if `return_to` is not set. (optional)
    skipSettings: skipSettings_example,
  } satisfies CreateBrowserRecoveryFlowRequest;

  try {
    const data = await api.createBrowserRecoveryFlow(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **returnTo** | `string` | The URL to return the browser to after the flow was completed. | [Optional] [Defaults to `undefined`] |
| **skipSettings** | `string` | Skip redirection to the settings UI after the recovery flow was completed. Instead, the user will be redirected to the URL specified in &#x60;return_to&#x60; query parameter or the default return URL if &#x60;return_to&#x60; is not set. | [Optional] [Defaults to `undefined`] |

### Return type

[**RecoveryFlow**](RecoveryFlow.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | A Recovery Flow |  -  |
| **303** | Empty responses are sent when, for example, resources are deleted. The HTTP status code for empty responses is typically 201. |  -  |
| **400** | JSON API Error Response |  -  |
| **0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## createBrowserRegistrationFlow

> RegistrationFlow createBrowserRegistrationFlow(returnTo, loginChallenge, afterVerificationReturnTo, organization, identitySchema)

Create Registration Flow for Browsers

This endpoint initializes a browser-based user registration flow. This endpoint will set the appropriate cookies and anti-CSRF measures required for browser-based flows.  If this endpoint is opened as a link in the browser, it will be redirected to &#x60;selfservice.flows.registration.ui_url&#x60; with the flow ID set as the query parameter &#x60;?flow&#x3D;&#x60;. If a valid user session exists already, the browser will be redirected to &#x60;urls.default_redirect_url&#x60;.  If this endpoint is called via an AJAX request, the response contains the flow without a redirect. In the case of an error, the &#x60;error.id&#x60; of the JSON response body can be one of:  - &#x60;session_already_available&#x60;: The user is already signed in. - &#x60;security_csrf_violation&#x60;: Unable to fetch the flow because a CSRF violation occurred. - &#x60;security_identity_mismatch&#x60;: The requested &#x60;?return_to&#x60; address is not allowed to be used. Adjust this in the configuration!  If this endpoint is called via an AJAX request, the response contains the registration flow without a redirect.  This endpoint is NOT INTENDED for clients that do not have a browser (Chrome, Firefox, ...) as cookies are needed.  More information can be found at [Ory Kratos User Login](https://www.ory.com/docs/kratos/self-service/flows/user-login) and [User Registration Documentation](https://www.ory.com/docs/kratos/self-service/flows/user-registration).

### Example

```ts
import {
  Configuration,
  FrontendApi,
} from '@ory/client-fetch';
import type { CreateBrowserRegistrationFlowRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const api = new FrontendApi();

  const body = {
    // string | The URL to return the browser to after the flow was completed. (optional)
    returnTo: returnTo_example,
    // string | Ory OAuth 2.0 Login Challenge.  If set will cooperate with Ory OAuth2 and OpenID to act as an OAuth2 server / OpenID Provider.  The value for this parameter comes from `login_challenge` URL Query parameter sent to your application (e.g. `/registration?login_challenge=abcde`).  This feature is compatible with Ory Hydra when not running on the Ory Network. (optional)
    loginChallenge: loginChallenge_example,
    // string | The URL to return the browser to after the verification flow was completed.  After the registration flow is completed, the user will be sent a verification email. Upon completing the verification flow, this URL will be used to override the default `selfservice.flows.verification.after.default_redirect_to` value. (optional)
    afterVerificationReturnTo: afterVerificationReturnTo_example,
    // string | An optional organization ID that should be used to register this user. This parameter is only effective in the Ory Network. (optional)
    organization: organization_example,
    // string | An optional identity schema to use for the registration flow. (optional)
    identitySchema: identitySchema_example,
  } satisfies CreateBrowserRegistrationFlowRequest;

  try {
    const data = await api.createBrowserRegistrationFlow(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **returnTo** | `string` | The URL to return the browser to after the flow was completed. | [Optional] [Defaults to `undefined`] |
| **loginChallenge** | `string` | Ory OAuth 2.0 Login Challenge.  If set will cooperate with Ory OAuth2 and OpenID to act as an OAuth2 server / OpenID Provider.  The value for this parameter comes from &#x60;login_challenge&#x60; URL Query parameter sent to your application (e.g. &#x60;/registration?login_challenge&#x3D;abcde&#x60;).  This feature is compatible with Ory Hydra when not running on the Ory Network. | [Optional] [Defaults to `undefined`] |
| **afterVerificationReturnTo** | `string` | The URL to return the browser to after the verification flow was completed.  After the registration flow is completed, the user will be sent a verification email. Upon completing the verification flow, this URL will be used to override the default &#x60;selfservice.flows.verification.after.default_redirect_to&#x60; value. | [Optional] [Defaults to `undefined`] |
| **organization** | `string` | An optional organization ID that should be used to register this user. This parameter is only effective in the Ory Network. | [Optional] [Defaults to `undefined`] |
| **identitySchema** | `string` | An optional identity schema to use for the registration flow. | [Optional] [Defaults to `undefined`] |

### Return type

[**RegistrationFlow**](RegistrationFlow.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **303** | Empty responses are sent when, for example, resources are deleted. The HTTP status code for empty responses is typically 201. |  -  |
| **0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## createBrowserSettingsFlow

> SettingsFlow createBrowserSettingsFlow(returnTo, cookie, organization)

Create Settings Flow for Browsers

This endpoint initializes a browser-based user settings flow. Once initialized, the browser will be redirected to &#x60;selfservice.flows.settings.ui_url&#x60; with the flow ID set as the query parameter &#x60;?flow&#x3D;&#x60;. If no valid Ory Kratos Session Cookie is included in the request, a login flow will be initialized.  If this endpoint is opened as a link in the browser, it will be redirected to &#x60;selfservice.flows.settings.ui_url&#x60; with the flow ID set as the query parameter &#x60;?flow&#x3D;&#x60;. If no valid user session was set, the browser will be redirected to the login endpoint.  If this endpoint is called via an AJAX request, the response contains the settings flow without any redirects or a 401 forbidden error if no valid session was set.  Depending on your configuration this endpoint might return a 403 error if the session has a lower Authenticator Assurance Level (AAL) than is possible for the identity. This can happen if the identity has password + webauthn credentials (which would result in AAL2) but the session has only AAL1. If this error occurs, ask the user to sign in with the second factor (happens automatically for server-side browser flows) or change the configuration.  If this endpoint is called via an AJAX request, the response contains the flow without a redirect. In the case of an error, the &#x60;error.id&#x60; of the JSON response body can be one of:  - &#x60;security_csrf_violation&#x60;: Unable to fetch the flow because a CSRF violation occurred. - &#x60;session_inactive&#x60;: No Ory Session was found - sign in a user first. - &#x60;session_credential_required&#x60;: The session must be authenticated with a specific credential first. Follow &#x60;redirect_browser_to&#x60; to the login flow to sign in with it. - &#x60;security_identity_mismatch&#x60;: The requested &#x60;?return_to&#x60; address is not allowed to be used. Adjust this in the configuration!  This endpoint is NOT INTENDED for clients that do not have a browser (Chrome, Firefox, ...) as cookies are needed.  More information can be found at [Ory Kratos User Settings &amp; Profile Management Documentation](../self-service/flows/user-settings).

### Example

```ts
import {
  Configuration,
  FrontendApi,
} from '@ory/client-fetch';
import type { CreateBrowserSettingsFlowRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const api = new FrontendApi();

  const body = {
    // string | The URL to return the browser to after the flow was completed. (optional)
    returnTo: returnTo_example,
    // string | HTTP Cookies  When using the SDK in a browser app, on the server side you must include the HTTP Cookie Header sent by the client to your server here. This ensures that CSRF and session cookies are respected. (optional)
    cookie: cookie_example,
    // string | An optional organization ID that scopes the settings flow to providers of that organization. This parameter is only effective in the Ory Network. (optional)
    organization: organization_example,
  } satisfies CreateBrowserSettingsFlowRequest;

  try {
    const data = await api.createBrowserSettingsFlow(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **returnTo** | `string` | The URL to return the browser to after the flow was completed. | [Optional] [Defaults to `undefined`] |
| **cookie** | `string` | HTTP Cookies  When using the SDK in a browser app, on the server side you must include the HTTP Cookie Header sent by the client to your server here. This ensures that CSRF and session cookies are respected. | [Optional] [Defaults to `undefined`] |
| **organization** | `string` | An optional organization ID that scopes the settings flow to providers of that organization. This parameter is only effective in the Ory Network. | [Optional] [Defaults to `undefined`] |

### Return type

[**SettingsFlow**](SettingsFlow.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Flow represents a Settings Flow |  -  |
| **303** | Empty responses are sent when, for example, resources are deleted. The HTTP status code for empty responses is typically 201. |  -  |
| **400** | JSON API Error Response |  -  |
| **401** | JSON API Error Response |  -  |
| **403** | JSON API Error Response |  -  |
| **0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## createBrowserVerificationFlow

> VerificationFlow createBrowserVerificationFlow(returnTo)

Create Verification Flow for Browser Clients

This endpoint initializes a browser-based account verification flow. Once initialized, the browser will be redirected to &#x60;selfservice.flows.verification.ui_url&#x60; with the flow ID set as the query parameter &#x60;?flow&#x3D;&#x60;.  If this endpoint is called via an AJAX request, the response contains the recovery flow without any redirects.  This endpoint is NOT INTENDED for API clients and only works with browsers (Chrome, Firefox, ...).  More information can be found at [Ory Kratos Email and Phone Verification Documentation](https://www.ory.com/docs/kratos/self-service/flows/verify-email-account-activation).

### Example

```ts
import {
  Configuration,
  FrontendApi,
} from '@ory/client-fetch';
import type { CreateBrowserVerificationFlowRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const api = new FrontendApi();

  const body = {
    // string | The URL to return the browser to after the flow was completed. (optional)
    returnTo: returnTo_example,
  } satisfies CreateBrowserVerificationFlowRequest;

  try {
    const data = await api.createBrowserVerificationFlow(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **returnTo** | `string` | The URL to return the browser to after the flow was completed. | [Optional] [Defaults to `undefined`] |

### Return type

[**VerificationFlow**](VerificationFlow.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | A Verification Flow |  -  |
| **303** | Empty responses are sent when, for example, resources are deleted. The HTTP status code for empty responses is typically 201. |  -  |
| **0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## createFedcmFlow

> CreateFedcmFlowResponse createFedcmFlow()

Get FedCM Parameters

This endpoint returns a list of all available FedCM providers. It is only supported on the Ory Network.

### Example

```ts
import {
  Configuration,
  FrontendApi,
} from '@ory/client-fetch';
import type { CreateFedcmFlowRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const api = new FrontendApi();

  try {
    const data = await api.createFedcmFlow();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**CreateFedcmFlowResponse**](CreateFedcmFlowResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | CreateFedcmFlowResponse |  -  |
| **400** | JSON API Error Response |  -  |
| **0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## createIdPInitiatedSamlBrowserLoginFlow

> ErrorGeneric createIdPInitiatedSamlBrowserLoginFlow(provider, code)

Complete IdP-Initiated SAML Login for Browsers

This endpoint is the entry point for IdP-initiated login through Ory Polis. Ory Polis redirects the browser here with a single-use authorization code after validating an unsolicited SAML response; Kratos then starts a regular browser login flow and forwards the code as a &#x60;code_hint&#x60; so Polis can complete the flow without a second round-trip to the identity provider.  The provider must be a &#x60;jackson&#x60; provider with &#x60;idp_initiated_login_enabled&#x60; set to &#x60;true&#x60; in its configuration.  This endpoint is NOT INTENDED for API clients and only works with browsers.

### Example

```ts
import {
  Configuration,
  FrontendApi,
} from '@ory/client-fetch';
import type { CreateIdPInitiatedSamlBrowserLoginFlowRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const api = new FrontendApi();

  const body = {
    // string | The SAML provider ID as configured in the Ory Kratos configuration.
    provider: provider_example,
    // string | The single-use authorization code issued by Ory Polis for the unsolicited SAML response.
    code: code_example,
  } satisfies CreateIdPInitiatedSamlBrowserLoginFlowRequest;

  try {
    const data = await api.createIdPInitiatedSamlBrowserLoginFlow(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **provider** | `string` | The SAML provider ID as configured in the Ory Kratos configuration. | [Defaults to `undefined`] |
| **code** | `string` | The single-use authorization code issued by Ory Polis for the unsolicited SAML response. | [Defaults to `undefined`] |

### Return type

[**ErrorGeneric**](ErrorGeneric.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **303** | Empty responses are sent when, for example, resources are deleted. The HTTP status code for empty responses is typically 201. |  -  |
| **0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## createNativeLoginFlow

> LoginFlow createNativeLoginFlow(refresh, aal, xSessionToken, returnSessionTokenExchangeCode, returnTo, organization, via, identitySchema)

Create Login Flow for Native Apps

This endpoint initiates a login flow for native apps that do not use a browser, such as mobile devices, smart TVs, and so on.  If a valid provided session cookie or session token is provided, a 400 Bad Request error will be returned unless the URL query parameter &#x60;?refresh&#x3D;true&#x60; is set.  To fetch an existing login flow call &#x60;/self-service/login/flows?flow&#x3D;&lt;flow_id&gt;&#x60;.  You MUST NOT use this endpoint in client-side (Single Page Apps, ReactJS, AngularJS) nor server-side (Java Server Pages, NodeJS, PHP, Golang, ...) browser applications. Using this endpoint in these applications will make you vulnerable to a variety of CSRF attacks, including CSRF login attacks.  In the case of an error, the &#x60;error.id&#x60; of the JSON response body can be one of:  - &#x60;session_already_available&#x60;: The user is already signed in. - &#x60;session_aal1_required&#x60;: Multi-factor auth (e.g. 2fa) was requested but the user has no session yet. - &#x60;session_aal2_enrollment_required&#x60;: Second-factor auth is required but the identity has no second factor enrolled. Follow &#x60;redirect_browser_to&#x60; to the settings flow to enroll one. - &#x60;security_csrf_violation&#x60;: Unable to fetch the flow because a CSRF violation occurred.  This endpoint MUST ONLY be used in scenarios such as native mobile apps (React Native, Objective C, Swift, Java, ...).  More information can be found at [Ory Kratos User Login](https://www.ory.com/docs/kratos/self-service/flows/user-login) and [User Registration Documentation](https://www.ory.com/docs/kratos/self-service/flows/user-registration).

### Example

```ts
import {
  Configuration,
  FrontendApi,
} from '@ory/client-fetch';
import type { CreateNativeLoginFlowRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const api = new FrontendApi();

  const body = {
    // boolean | Refresh a login session  If set to true, this will refresh an existing login session by asking the user to sign in again. This will reset the authenticated_at time of the session. (optional)
    refresh: true,
    // string | Request a Specific AuthenticationMethod Assurance Level  Use this parameter to upgrade an existing session\'s authenticator assurance level (AAL). This allows you to ask for multi-factor authentication. When an identity sign in using e.g. username+password, the AAL is 1. If you wish to \"upgrade\" the session\'s security by asking the user to perform TOTP / WebAuth/ ... you would set this to \"aal2\". (optional)
    aal: aal_example,
    // string | The Session Token of the Identity performing the settings flow. (optional)
    xSessionToken: xSessionToken_example,
    // boolean | EnableSessionTokenExchangeCode requests the login flow to include a code that can be used to retrieve the session token after the login flow has been completed. (optional)
    returnSessionTokenExchangeCode: true,
    // string | The URL to return the browser to after the flow was completed. (optional)
    returnTo: returnTo_example,
    // string | An optional organization ID that should be used for logging this user in. This parameter is only effective in the Ory Network. (optional)
    organization: organization_example,
    // string | Via should contain the identity\'s credential the code should be sent to. Only relevant in aal2 flows.  DEPRECATED: This field is deprecated. Please remove it from your requests. The user will now see a choice of MFA credentials to choose from to perform the second factor instead. (optional)
    via: via_example,
    // string | An optional identity schema to use for the login flow. (optional)
    identitySchema: identitySchema_example,
  } satisfies CreateNativeLoginFlowRequest;

  try {
    const data = await api.createNativeLoginFlow(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **refresh** | `boolean` | Refresh a login session  If set to true, this will refresh an existing login session by asking the user to sign in again. This will reset the authenticated_at time of the session. | [Optional] [Defaults to `undefined`] |
| **aal** | `string` | Request a Specific AuthenticationMethod Assurance Level  Use this parameter to upgrade an existing session\&#39;s authenticator assurance level (AAL). This allows you to ask for multi-factor authentication. When an identity sign in using e.g. username+password, the AAL is 1. If you wish to \&quot;upgrade\&quot; the session\&#39;s security by asking the user to perform TOTP / WebAuth/ ... you would set this to \&quot;aal2\&quot;. | [Optional] [Defaults to `undefined`] |
| **xSessionToken** | `string` | The Session Token of the Identity performing the settings flow. | [Optional] [Defaults to `undefined`] |
| **returnSessionTokenExchangeCode** | `boolean` | EnableSessionTokenExchangeCode requests the login flow to include a code that can be used to retrieve the session token after the login flow has been completed. | [Optional] [Defaults to `undefined`] |
| **returnTo** | `string` | The URL to return the browser to after the flow was completed. | [Optional] [Defaults to `undefined`] |
| **organization** | `string` | An optional organization ID that should be used for logging this user in. This parameter is only effective in the Ory Network. | [Optional] [Defaults to `undefined`] |
| **via** | `string` | Via should contain the identity\&#39;s credential the code should be sent to. Only relevant in aal2 flows.  DEPRECATED: This field is deprecated. Please remove it from your requests. The user will now see a choice of MFA credentials to choose from to perform the second factor instead. | [Optional] [Defaults to `undefined`] |
| **identitySchema** | `string` | An optional identity schema to use for the login flow. | [Optional] [Defaults to `undefined`] |

### Return type

[**LoginFlow**](LoginFlow.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Login Flow |  -  |
| **400** | JSON API Error Response |  -  |
| **403** | JSON API Error Response |  -  |
| **0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## createNativeRecoveryFlow

> RecoveryFlow createNativeRecoveryFlow()

Create Recovery Flow for Native Apps

This endpoint initiates a recovery flow for API clients such as mobile devices, smart TVs, and so on.  If a valid provided session cookie or session token is provided, a 400 Bad Request error.  On an existing recovery flow, use the &#x60;getRecoveryFlow&#x60; API endpoint.  You MUST NOT use this endpoint in client-side (Single Page Apps, ReactJS, AngularJS) nor server-side (Java Server Pages, NodeJS, PHP, Golang, ...) browser applications. Using this endpoint in these applications will make you vulnerable to a variety of CSRF attacks.  This endpoint MUST ONLY be used in scenarios such as native mobile apps (React Native, Objective C, Swift, Java, ...).  More information can be found at [Ory Kratos Account Recovery Documentation](../self-service/flows/account-recovery).

### Example

```ts
import {
  Configuration,
  FrontendApi,
} from '@ory/client-fetch';
import type { CreateNativeRecoveryFlowRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const api = new FrontendApi();

  try {
    const data = await api.createNativeRecoveryFlow();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**RecoveryFlow**](RecoveryFlow.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | A Recovery Flow |  -  |
| **400** | JSON API Error Response |  -  |
| **0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## createNativeRegistrationFlow

> RegistrationFlow createNativeRegistrationFlow(returnSessionTokenExchangeCode, returnTo, organization, identitySchema)

Create Registration Flow for Native Apps

This endpoint initiates a registration flow for API clients such as mobile devices, smart TVs, and so on.  If a valid provided session cookie or session token is provided, a 400 Bad Request error will be returned unless the URL query parameter &#x60;?refresh&#x3D;true&#x60; is set.  To fetch an existing registration flow call &#x60;/self-service/registration/flows?flow&#x3D;&lt;flow_id&gt;&#x60;.  You MUST NOT use this endpoint in client-side (Single Page Apps, ReactJS, AngularJS) nor server-side (Java Server Pages, NodeJS, PHP, Golang, ...) browser applications. Using this endpoint in these applications will make you vulnerable to a variety of CSRF attacks.  In the case of an error, the &#x60;error.id&#x60; of the JSON response body can be one of:  - &#x60;session_already_available&#x60;: The user is already signed in. - &#x60;security_csrf_violation&#x60;: Unable to fetch the flow because a CSRF violation occurred.  This endpoint MUST ONLY be used in scenarios such as native mobile apps (React Native, Objective C, Swift, Java, ...).  More information can be found at [Ory Kratos User Login](https://www.ory.com/docs/kratos/self-service/flows/user-login) and [User Registration Documentation](https://www.ory.com/docs/kratos/self-service/flows/user-registration).

### Example

```ts
import {
  Configuration,
  FrontendApi,
} from '@ory/client-fetch';
import type { CreateNativeRegistrationFlowRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const api = new FrontendApi();

  const body = {
    // boolean | EnableSessionTokenExchangeCode requests the login flow to include a code that can be used to retrieve the session token after the login flow has been completed. (optional)
    returnSessionTokenExchangeCode: true,
    // string | The URL to return the browser to after the flow was completed. (optional)
    returnTo: returnTo_example,
    // string | An optional organization ID that should be used to register this user. This parameter is only effective in the Ory Network. (optional)
    organization: organization_example,
    // string | An optional identity schema to use for the registration flow. (optional)
    identitySchema: identitySchema_example,
  } satisfies CreateNativeRegistrationFlowRequest;

  try {
    const data = await api.createNativeRegistrationFlow(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **returnSessionTokenExchangeCode** | `boolean` | EnableSessionTokenExchangeCode requests the login flow to include a code that can be used to retrieve the session token after the login flow has been completed. | [Optional] [Defaults to `undefined`] |
| **returnTo** | `string` | The URL to return the browser to after the flow was completed. | [Optional] [Defaults to `undefined`] |
| **organization** | `string` | An optional organization ID that should be used to register this user. This parameter is only effective in the Ory Network. | [Optional] [Defaults to `undefined`] |
| **identitySchema** | `string` | An optional identity schema to use for the registration flow. | [Optional] [Defaults to `undefined`] |

### Return type

[**RegistrationFlow**](RegistrationFlow.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | JSON API Error Response |  -  |
| **0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## createNativeSettingsFlow

> SettingsFlow createNativeSettingsFlow(xSessionToken, organization)

Create Settings Flow for Native Apps

This endpoint initiates a settings flow for API clients such as mobile devices, smart TVs, and so on. You must provide a valid Ory Kratos Session Token for this endpoint to respond with HTTP 200 OK.  To fetch an existing settings flow call &#x60;/self-service/settings/flows?flow&#x3D;&lt;flow_id&gt;&#x60;.  You MUST NOT use this endpoint in client-side (Single Page Apps, ReactJS, AngularJS) nor server-side (Java Server Pages, NodeJS, PHP, Golang, ...) browser applications. Using this endpoint in these applications will make you vulnerable to a variety of CSRF attacks.  Depending on your configuration this endpoint might return a 403 error if the session has a lower Authenticator Assurance Level (AAL) than is possible for the identity. This can happen if the identity has password + webauthn credentials (which would result in AAL2) but the session has only AAL1. If this error occurs, ask the user to sign in with the second factor or change the configuration.  In the case of an error, the &#x60;error.id&#x60; of the JSON response body can be one of:  - &#x60;security_csrf_violation&#x60;: Unable to fetch the flow because a CSRF violation occurred. - &#x60;session_inactive&#x60;: No Ory Session was found - sign in a user first. - &#x60;session_credential_required&#x60;: The session must be authenticated with a specific credential first. Follow &#x60;redirect_browser_to&#x60; to the login flow to sign in with it.  This endpoint MUST ONLY be used in scenarios such as native mobile apps (React Native, Objective C, Swift, Java, ...).  More information can be found at [Ory Kratos User Settings &amp; Profile Management Documentation](../self-service/flows/user-settings).

### Example

```ts
import {
  Configuration,
  FrontendApi,
} from '@ory/client-fetch';
import type { CreateNativeSettingsFlowRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const api = new FrontendApi();

  const body = {
    // string | The Session Token of the Identity performing the settings flow. (optional)
    xSessionToken: xSessionToken_example,
    // string | An optional organization ID that scopes the settings flow to providers of that organization. This parameter is only effective in the Ory Network. (optional)
    organization: organization_example,
  } satisfies CreateNativeSettingsFlowRequest;

  try {
    const data = await api.createNativeSettingsFlow(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **xSessionToken** | `string` | The Session Token of the Identity performing the settings flow. | [Optional] [Defaults to `undefined`] |
| **organization** | `string` | An optional organization ID that scopes the settings flow to providers of that organization. This parameter is only effective in the Ory Network. | [Optional] [Defaults to `undefined`] |

### Return type

[**SettingsFlow**](SettingsFlow.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Flow represents a Settings Flow |  -  |
| **400** | JSON API Error Response |  -  |
| **0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## createNativeVerificationFlow

> VerificationFlow createNativeVerificationFlow(returnTo)

Create Verification Flow for Native Apps

This endpoint initiates a verification flow for API clients such as mobile devices, smart TVs, and so on.  To fetch an existing verification flow call &#x60;/self-service/verification/flows?flow&#x3D;&lt;flow_id&gt;&#x60;.  You MUST NOT use this endpoint in client-side (Single Page Apps, ReactJS, AngularJS) nor server-side (Java Server Pages, NodeJS, PHP, Golang, ...) browser applications. Using this endpoint in these applications will make you vulnerable to a variety of CSRF attacks.  This endpoint MUST ONLY be used in scenarios such as native mobile apps (React Native, Objective C, Swift, Java, ...).  More information can be found at [Ory Email and Phone Verification Documentation](https://www.ory.com/docs/kratos/self-service/flows/verify-email-account-activation).

### Example

```ts
import {
  Configuration,
  FrontendApi,
} from '@ory/client-fetch';
import type { CreateNativeVerificationFlowRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const api = new FrontendApi();

  const body = {
    // string | A URL contained in the return_to key of the verification flow. This piece of data has no effect on the actual logic of the flow and is purely informational. (optional)
    returnTo: returnTo_example,
  } satisfies CreateNativeVerificationFlowRequest;

  try {
    const data = await api.createNativeVerificationFlow(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **returnTo** | `string` | A URL contained in the return_to key of the verification flow. This piece of data has no effect on the actual logic of the flow and is purely informational. | [Optional] [Defaults to `undefined`] |

### Return type

[**VerificationFlow**](VerificationFlow.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | A Verification Flow |  -  |
| **400** | JSON API Error Response |  -  |
| **0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## deleteTestLoginFlow

> deleteTestLoginFlow(id, cookie)

Delete a test OIDC login flow

Deletes a dry-run OIDC test login flow. A flow whose debug payload has been captured requires the HMAC cookie set by the OIDC callback; a flow still in the initial choose-method state is deletable with just the flow ID (it carries no PII, and the admin may want to abandon it).

### Example

```ts
import {
  Configuration,
  FrontendApi,
} from '@ory/client-fetch';
import type { DeleteTestLoginFlowRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const api = new FrontendApi();

  const body = {
    // string | ID of the test login flow to delete.
    id: id_example,
    // string | HTTP Cookies. A captured test flow requires the ory_kratos_test_flow cookie set by the OIDC callback; a flow still in the initial choose-method state does not. (optional)
    cookie: cookie_example,
  } satisfies DeleteTestLoginFlowRequest;

  try {
    const data = await api.deleteTestLoginFlow(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `string` | ID of the test login flow to delete. | [Defaults to `undefined`] |
| **cookie** | `string` | HTTP Cookies. A captured test flow requires the ory_kratos_test_flow cookie set by the OIDC callback; a flow still in the initial choose-method state does not. | [Optional] [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | Empty responses are sent when, for example, resources are deleted. The HTTP status code for empty responses is typically 201. |  -  |
| **400** | JSON API Error Response |  -  |
| **403** | JSON API Error Response |  -  |
| **404** | JSON API Error Response |  -  |
| **0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## disableMyOtherSessions

> DeleteMySessionsCount disableMyOtherSessions(xSessionToken, cookie)

Disable my other sessions

Calling this endpoint invalidates all except the current session that belong to the logged-in user. Session data are not deleted.

### Example

```ts
import {
  Configuration,
  FrontendApi,
} from '@ory/client-fetch';
import type { DisableMyOtherSessionsRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const api = new FrontendApi();

  const body = {
    // string | Set the Session Token when calling from non-browser clients. A session token has a format of `MP2YWEMeM8MxjkGKpH4dqOQ4Q4DlSPaj`. (optional)
    xSessionToken: xSessionToken_example,
    // string | Set the Cookie Header. This is especially useful when calling this endpoint from a server-side application. In that scenario you must include the HTTP Cookie Header which originally was included in the request to your server. An example of a session in the HTTP Cookie Header is: `ory_kratos_session=a19iOVAbdzdgl70Rq1QZmrKmcjDtdsviCTZx7m9a9yHIUS8Wa9T7hvqyGTsLHi6Qifn2WUfpAKx9DWp0SJGleIn9vh2YF4A16id93kXFTgIgmwIOvbVAScyrx7yVl6bPZnCx27ec4WQDtaTewC1CpgudeDV2jQQnSaCP6ny3xa8qLH-QUgYqdQuoA_LF1phxgRCUfIrCLQOkolX5nv3ze_f==`.  It is ok if more than one cookie are included here as all other cookies will be ignored. (optional)
    cookie: cookie_example,
  } satisfies DisableMyOtherSessionsRequest;

  try {
    const data = await api.disableMyOtherSessions(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **xSessionToken** | `string` | Set the Session Token when calling from non-browser clients. A session token has a format of &#x60;MP2YWEMeM8MxjkGKpH4dqOQ4Q4DlSPaj&#x60;. | [Optional] [Defaults to `undefined`] |
| **cookie** | `string` | Set the Cookie Header. This is especially useful when calling this endpoint from a server-side application. In that scenario you must include the HTTP Cookie Header which originally was included in the request to your server. An example of a session in the HTTP Cookie Header is: &#x60;ory_kratos_session&#x3D;a19iOVAbdzdgl70Rq1QZmrKmcjDtdsviCTZx7m9a9yHIUS8Wa9T7hvqyGTsLHi6Qifn2WUfpAKx9DWp0SJGleIn9vh2YF4A16id93kXFTgIgmwIOvbVAScyrx7yVl6bPZnCx27ec4WQDtaTewC1CpgudeDV2jQQnSaCP6ny3xa8qLH-QUgYqdQuoA_LF1phxgRCUfIrCLQOkolX5nv3ze_f&#x3D;&#x3D;&#x60;.  It is ok if more than one cookie are included here as all other cookies will be ignored. | [Optional] [Defaults to `undefined`] |

### Return type

[**DeleteMySessionsCount**](DeleteMySessionsCount.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Deleted Session Count |  -  |
| **400** | JSON API Error Response |  -  |
| **401** | JSON API Error Response |  -  |
| **0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## disableMySession

> disableMySession(id, xSessionToken, cookie)

Disable one of my sessions

Calling this endpoint invalidates the specified session. The current session cannot be revoked. Session data are not deleted.

### Example

```ts
import {
  Configuration,
  FrontendApi,
} from '@ory/client-fetch';
import type { DisableMySessionRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const api = new FrontendApi();

  const body = {
    // string | ID is the session\'s ID.
    id: id_example,
    // string | Set the Session Token when calling from non-browser clients. A session token has a format of `MP2YWEMeM8MxjkGKpH4dqOQ4Q4DlSPaj`. (optional)
    xSessionToken: xSessionToken_example,
    // string | Set the Cookie Header. This is especially useful when calling this endpoint from a server-side application. In that scenario you must include the HTTP Cookie Header which originally was included in the request to your server. An example of a session in the HTTP Cookie Header is: `ory_kratos_session=a19iOVAbdzdgl70Rq1QZmrKmcjDtdsviCTZx7m9a9yHIUS8Wa9T7hvqyGTsLHi6Qifn2WUfpAKx9DWp0SJGleIn9vh2YF4A16id93kXFTgIgmwIOvbVAScyrx7yVl6bPZnCx27ec4WQDtaTewC1CpgudeDV2jQQnSaCP6ny3xa8qLH-QUgYqdQuoA_LF1phxgRCUfIrCLQOkolX5nv3ze_f==`.  It is ok if more than one cookie are included here as all other cookies will be ignored. (optional)
    cookie: cookie_example,
  } satisfies DisableMySessionRequest;

  try {
    const data = await api.disableMySession(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `string` | ID is the session\&#39;s ID. | [Defaults to `undefined`] |
| **xSessionToken** | `string` | Set the Session Token when calling from non-browser clients. A session token has a format of &#x60;MP2YWEMeM8MxjkGKpH4dqOQ4Q4DlSPaj&#x60;. | [Optional] [Defaults to `undefined`] |
| **cookie** | `string` | Set the Cookie Header. This is especially useful when calling this endpoint from a server-side application. In that scenario you must include the HTTP Cookie Header which originally was included in the request to your server. An example of a session in the HTTP Cookie Header is: &#x60;ory_kratos_session&#x3D;a19iOVAbdzdgl70Rq1QZmrKmcjDtdsviCTZx7m9a9yHIUS8Wa9T7hvqyGTsLHi6Qifn2WUfpAKx9DWp0SJGleIn9vh2YF4A16id93kXFTgIgmwIOvbVAScyrx7yVl6bPZnCx27ec4WQDtaTewC1CpgudeDV2jQQnSaCP6ny3xa8qLH-QUgYqdQuoA_LF1phxgRCUfIrCLQOkolX5nv3ze_f&#x3D;&#x3D;&#x60;.  It is ok if more than one cookie are included here as all other cookies will be ignored. | [Optional] [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | Empty responses are sent when, for example, resources are deleted. The HTTP status code for empty responses is typically 201. |  -  |
| **400** | JSON API Error Response |  -  |
| **401** | JSON API Error Response |  -  |
| **0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## exchangeSessionToken

> SuccessfulNativeLogin exchangeSessionToken(initCode, returnToCode)

Exchange Session Token

### Example

```ts
import {
  Configuration,
  FrontendApi,
} from '@ory/client-fetch';
import type { ExchangeSessionTokenRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const api = new FrontendApi();

  const body = {
    // string | The part of the code return when initializing the flow.
    initCode: initCode_example,
    // string | The part of the code returned by the return_to URL.
    returnToCode: returnToCode_example,
  } satisfies ExchangeSessionTokenRequest;

  try {
    const data = await api.exchangeSessionToken(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **initCode** | `string` | The part of the code return when initializing the flow. | [Defaults to `undefined`] |
| **returnToCode** | `string` | The part of the code returned by the return_to URL. | [Defaults to `undefined`] |

### Return type

[**SuccessfulNativeLogin**](SuccessfulNativeLogin.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The Response for Login Flows via API |  -  |
| **403** | JSON API Error Response |  -  |
| **404** | JSON API Error Response |  -  |
| **410** | JSON API Error Response |  -  |
| **422** | JSON API Error Response |  -  |
| **0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getFlowError

> FlowError getFlowError(id)

Get User-Flow Errors

This endpoint returns the error associated with a user-facing self service errors.  This endpoint supports stub values to help you implement the error UI:  - &#x60;?id&#x3D;stub:500&#x60; - returns a stub 500 (Internal Server Error) error.  More information can be found at [Ory Kratos User User Facing Error Documentation](https://www.ory.com/docs/kratos/self-service/flows/user-facing-errors).

### Example

```ts
import {
  Configuration,
  FrontendApi,
} from '@ory/client-fetch';
import type { GetFlowErrorRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const api = new FrontendApi();

  const body = {
    // string | Error is the error\'s ID
    id: id_example,
  } satisfies GetFlowErrorRequest;

  try {
    const data = await api.getFlowError(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `string` | Error is the error\&#39;s ID | [Defaults to `undefined`] |

### Return type

[**FlowError**](FlowError.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **403** | JSON API Error Response |  -  |
| **404** | JSON API Error Response |  -  |
| **500** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getLoginFlow

> LoginFlow getLoginFlow(id, cookie)

Get Login Flow

This endpoint returns a login flow\&#39;s context with, for example, error details and other information.  Browser flows expect the anti-CSRF cookie to be included in the request\&#39;s HTTP Cookie Header. For AJAX requests you must ensure that cookies are included in the request or requests will fail.  If you use the browser-flow for server-side apps, the services need to run on a common top-level-domain and you need to forward the incoming HTTP Cookie header to this endpoint:  &#x60;&#x60;&#x60;js pseudo-code example router.get(\&#39;/login\&#39;, async function (req, res) { const flow &#x3D; await client.getLoginFlow(req.header(\&#39;cookie\&#39;), req.query[\&#39;flow\&#39;])  res.render(\&#39;login\&#39;, flow) }) &#x60;&#x60;&#x60;  This request may fail due to several reasons. The &#x60;error.id&#x60; can be one of:  - &#x60;session_already_available&#x60;: The user is already signed in. - &#x60;self_service_flow_expired&#x60;: The flow is expired and you should request a new one.  More information can be found at [Ory Kratos User Login](https://www.ory.com/docs/kratos/self-service/flows/user-login) and [User Registration Documentation](https://www.ory.com/docs/kratos/self-service/flows/user-registration).

### Example

```ts
import {
  Configuration,
  FrontendApi,
} from '@ory/client-fetch';
import type { GetLoginFlowRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const api = new FrontendApi();

  const body = {
    // string | The Login Flow ID  The value for this parameter comes from `flow` URL Query parameter sent to your application (e.g. `/login?flow=abcde`).
    id: id_example,
    // string | HTTP Cookies  When using the SDK in a browser app, on the server side you must include the HTTP Cookie Header sent by the client to your server here. This ensures that CSRF and session cookies are respected. (optional)
    cookie: cookie_example,
  } satisfies GetLoginFlowRequest;

  try {
    const data = await api.getLoginFlow(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `string` | The Login Flow ID  The value for this parameter comes from &#x60;flow&#x60; URL Query parameter sent to your application (e.g. &#x60;/login?flow&#x3D;abcde&#x60;). | [Defaults to `undefined`] |
| **cookie** | `string` | HTTP Cookies  When using the SDK in a browser app, on the server side you must include the HTTP Cookie Header sent by the client to your server here. This ensures that CSRF and session cookies are respected. | [Optional] [Defaults to `undefined`] |

### Return type

[**LoginFlow**](LoginFlow.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Login Flow |  -  |
| **403** | JSON API Error Response |  -  |
| **404** | JSON API Error Response |  -  |
| **410** | JSON API Error Response |  -  |
| **0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getRecoveryFlow

> RecoveryFlow getRecoveryFlow(id, cookie)

Get Recovery Flow

This endpoint returns a recovery flow\&#39;s context with, for example, error details and other information.  Browser flows expect the anti-CSRF cookie to be included in the request\&#39;s HTTP Cookie Header. For AJAX requests you must ensure that cookies are included in the request or requests will fail.  If you use the browser-flow for server-side apps, the services need to run on a common top-level-domain and you need to forward the incoming HTTP Cookie header to this endpoint:  &#x60;&#x60;&#x60;js pseudo-code example router.get(\&#39;/recovery\&#39;, async function (req, res) { const flow &#x3D; await client.getRecoveryFlow(req.header(\&#39;Cookie\&#39;), req.query[\&#39;flow\&#39;])  res.render(\&#39;recovery\&#39;, flow) }) &#x60;&#x60;&#x60;  More information can be found at [Ory Kratos Account Recovery Documentation](../self-service/flows/account-recovery).

### Example

```ts
import {
  Configuration,
  FrontendApi,
} from '@ory/client-fetch';
import type { GetRecoveryFlowRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const api = new FrontendApi();

  const body = {
    // string | The Flow ID  The value for this parameter comes from `request` URL Query parameter sent to your application (e.g. `/recovery?flow=abcde`).
    id: id_example,
    // string | HTTP Cookies  When using the SDK in a browser app, on the server side you must include the HTTP Cookie Header sent by the client to your server here. This ensures that CSRF and session cookies are respected. (optional)
    cookie: cookie_example,
  } satisfies GetRecoveryFlowRequest;

  try {
    const data = await api.getRecoveryFlow(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `string` | The Flow ID  The value for this parameter comes from &#x60;request&#x60; URL Query parameter sent to your application (e.g. &#x60;/recovery?flow&#x3D;abcde&#x60;). | [Defaults to `undefined`] |
| **cookie** | `string` | HTTP Cookies  When using the SDK in a browser app, on the server side you must include the HTTP Cookie Header sent by the client to your server here. This ensures that CSRF and session cookies are respected. | [Optional] [Defaults to `undefined`] |

### Return type

[**RecoveryFlow**](RecoveryFlow.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | A Recovery Flow |  -  |
| **404** | JSON API Error Response |  -  |
| **410** | JSON API Error Response |  -  |
| **0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getRegistrationFlow

> RegistrationFlow getRegistrationFlow(id, cookie)

Get Registration Flow

This endpoint returns a registration flow\&#39;s context with, for example, error details and other information.  Browser flows expect the anti-CSRF cookie to be included in the request\&#39;s HTTP Cookie Header. For AJAX requests you must ensure that cookies are included in the request or requests will fail.  If you use the browser-flow for server-side apps, the services need to run on a common top-level-domain and you need to forward the incoming HTTP Cookie header to this endpoint:  &#x60;&#x60;&#x60;js pseudo-code example router.get(\&#39;/registration\&#39;, async function (req, res) { const flow &#x3D; await client.getRegistrationFlow(req.header(\&#39;cookie\&#39;), req.query[\&#39;flow\&#39;])  res.render(\&#39;registration\&#39;, flow) }) &#x60;&#x60;&#x60;  This request may fail due to several reasons. The &#x60;error.id&#x60; can be one of:  - &#x60;session_already_available&#x60;: The user is already signed in. - &#x60;self_service_flow_expired&#x60;: The flow is expired and you should request a new one.  More information can be found at [Ory Kratos User Login](https://www.ory.com/docs/kratos/self-service/flows/user-login) and [User Registration Documentation](https://www.ory.com/docs/kratos/self-service/flows/user-registration).

### Example

```ts
import {
  Configuration,
  FrontendApi,
} from '@ory/client-fetch';
import type { GetRegistrationFlowRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const api = new FrontendApi();

  const body = {
    // string | The Registration Flow ID  The value for this parameter comes from `flow` URL Query parameter sent to your application (e.g. `/registration?flow=abcde`).
    id: id_example,
    // string | HTTP Cookies  When using the SDK in a browser app, on the server side you must include the HTTP Cookie Header sent by the client to your server here. This ensures that CSRF and session cookies are respected. (optional)
    cookie: cookie_example,
  } satisfies GetRegistrationFlowRequest;

  try {
    const data = await api.getRegistrationFlow(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `string` | The Registration Flow ID  The value for this parameter comes from &#x60;flow&#x60; URL Query parameter sent to your application (e.g. &#x60;/registration?flow&#x3D;abcde&#x60;). | [Defaults to `undefined`] |
| **cookie** | `string` | HTTP Cookies  When using the SDK in a browser app, on the server side you must include the HTTP Cookie Header sent by the client to your server here. This ensures that CSRF and session cookies are respected. | [Optional] [Defaults to `undefined`] |

### Return type

[**RegistrationFlow**](RegistrationFlow.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **403** | JSON API Error Response |  -  |
| **404** | JSON API Error Response |  -  |
| **410** | JSON API Error Response |  -  |
| **0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getSamlAuthnRequestForm

> string getSamlAuthnRequestForm(token)

Get the Native SAML AuthnRequest Form

This endpoint returns the self-submitting HTML form that delivers the AuthnRequest of a native SAML sign-in to an identity provider that uses the HTTP-POST binding. A settings flow that links such a connection sends clients that submit JSON here with &#x60;redirect_browser_to&#x60;.  Only the browser that submitted the settings flow gets the form. This endpoint is NOT INTENDED to be called directly by API clients: it is a browser navigation target, not a JSON API.

### Example

```ts
import {
  Configuration,
  FrontendApi,
} from '@ory/client-fetch';
import type { GetSamlAuthnRequestFormRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const api = new FrontendApi();

  const body = {
    // string | The token of the SAML sign-in, as the settings flow returned it.
    token: token_example,
  } satisfies GetSamlAuthnRequestFormRequest;

  try {
    const data = await api.getSamlAuthnRequestForm(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **token** | `string` | The token of the SAML sign-in, as the settings flow returned it. | [Defaults to `undefined`] |

### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The self-submitting HTML form the HTTP-POST binding renders to deliver the AuthnRequest to the identity provider. It is never parsed by an API client: the browser executes its onload handler and submits it automatically. |  -  |
| **404** | JSON API Error Response |  -  |
| **0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getSamlMetadata

> string getSamlMetadata()

Get SAML SP Metadata

This endpoint serves the per-project SAML Service Provider metadata document: the SP entity ID and certificates this Ory Network project presents to every SAML identity provider by default, and the Assertion Consumer Service (ACS) URL of every native connection that uses that SP entity ID. It is a public, unauthenticated, cacheable endpoint and never contains a private key.  By SAML SP convention, the returned entity ID is this endpoint\&#39;s own URL. The native engine derives and uses it automatically as the default SP entity ID for every connection, so there is nothing to copy; share it with an identity provider administrator setting up SSO. A connection can present a different SP entity ID via &#x60;sp_entity_id&#x60;.  This endpoint 404s if no native SAML connection uses the project\&#39;s default SP entity ID: either none is configured yet, or every one sets a different &#x60;sp_entity_id&#x60;.

### Example

```ts
import {
  Configuration,
  FrontendApi,
} from '@ory/client-fetch';
import type { GetSamlMetadataRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const api = new FrontendApi();

  try {
    const data = await api.getSamlMetadata();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The SP metadata document (a SAML EntityDescriptor, serialized as XML). It never contains a private key -- see SPMetadataSigningCertificates\&#39;s doc comment -- so it is safe to serve publicly and cache. |  -  |
| **404** | JSON API Error Response |  -  |
| **0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getSamlProviderMetadata

> string getSamlProviderMetadata(provider)

Get Per-Connection SAML SP Metadata

This endpoint serves per-connection SAML Service Provider metadata: the identity and certificate a single native connection presents to its identity provider, including the connection\&#39;s own Assertion Consumer Service (ACS) URL. It serves a document for any native connection; when the connection sets &#x60;sp_entity_id&#x60; the SP entity ID is that value, otherwise it is the project default.  It 404s -- with the identical generic response -- for an unknown connection ID, a connection disabled by invalid configuration, and a non-native connection, which manages its SP identity out of band.

### Example

```ts
import {
  Configuration,
  FrontendApi,
} from '@ory/client-fetch';
import type { GetSamlProviderMetadataRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const api = new FrontendApi();

  const body = {
    // string | The SAML connection ID to get metadata for.
    provider: provider_example,
  } satisfies GetSamlProviderMetadataRequest;

  try {
    const data = await api.getSamlProviderMetadata(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **provider** | `string` | The SAML connection ID to get metadata for. | [Defaults to `undefined`] |

### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The SP metadata document (a SAML EntityDescriptor, serialized as XML). It never contains a private key -- see SPMetadataSigningCertificates\&#39;s doc comment -- so it is safe to serve publicly and cache. |  -  |
| **404** | JSON API Error Response |  -  |
| **0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getSettingsFlow

> SettingsFlow getSettingsFlow(id, xSessionToken, cookie)

Get Settings Flow

When accessing this endpoint through Ory Kratos\&#39; Public API you must ensure that either the Ory Kratos Session Cookie or the Ory Kratos Session Token are set.  Depending on your configuration this endpoint might return a 403 error if the session has a lower Authenticator Assurance Level (AAL) than is possible for the identity. This can happen if the identity has password + webauthn credentials (which would result in AAL2) but the session has only AAL1. If this error occurs, ask the user to sign in with the second factor or change the configuration.  You can access this endpoint without credentials when using Ory Kratos\&#39; Admin API.  If this endpoint is called via an AJAX request, the response contains the flow without a redirect. In the case of an error, the &#x60;error.id&#x60; of the JSON response body can be one of:  - &#x60;security_csrf_violation&#x60;: Unable to fetch the flow because a CSRF violation occurred. - &#x60;session_inactive&#x60;: No Ory Session was found - sign in a user first. - &#x60;session_credential_required&#x60;: The session must be authenticated with a specific credential first. Follow &#x60;redirect_browser_to&#x60; to the login flow to sign in with it. - &#x60;security_identity_mismatch&#x60;: The flow was interrupted with &#x60;session_refresh_required&#x60; but apparently some other identity logged in instead.  More information can be found at [Ory Kratos User Settings &amp; Profile Management Documentation](../self-service/flows/user-settings).

### Example

```ts
import {
  Configuration,
  FrontendApi,
} from '@ory/client-fetch';
import type { GetSettingsFlowRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const api = new FrontendApi();

  const body = {
    // string | ID is the Settings Flow ID  The value for this parameter comes from `flow` URL Query parameter sent to your application (e.g. `/settings?flow=abcde`).
    id: id_example,
    // string | The Session Token  When using the SDK in an app without a browser, please include the session token here. (optional)
    xSessionToken: xSessionToken_example,
    // string | HTTP Cookies  When using the SDK in a browser app, on the server side you must include the HTTP Cookie Header sent by the client to your server here. This ensures that CSRF and session cookies are respected. (optional)
    cookie: cookie_example,
  } satisfies GetSettingsFlowRequest;

  try {
    const data = await api.getSettingsFlow(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `string` | ID is the Settings Flow ID  The value for this parameter comes from &#x60;flow&#x60; URL Query parameter sent to your application (e.g. &#x60;/settings?flow&#x3D;abcde&#x60;). | [Defaults to `undefined`] |
| **xSessionToken** | `string` | The Session Token  When using the SDK in an app without a browser, please include the session token here. | [Optional] [Defaults to `undefined`] |
| **cookie** | `string` | HTTP Cookies  When using the SDK in a browser app, on the server side you must include the HTTP Cookie Header sent by the client to your server here. This ensures that CSRF and session cookies are respected. | [Optional] [Defaults to `undefined`] |

### Return type

[**SettingsFlow**](SettingsFlow.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Flow represents a Settings Flow |  -  |
| **401** | JSON API Error Response |  -  |
| **403** | JSON API Error Response |  -  |
| **404** | JSON API Error Response |  -  |
| **410** | JSON API Error Response |  -  |
| **0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getVerificationFlow

> VerificationFlow getVerificationFlow(id, cookie)

Get Verification Flow

This endpoint returns a verification flow\&#39;s context with, for example, error details and other information.  Browser flows expect the anti-CSRF cookie to be included in the request\&#39;s HTTP Cookie Header. For AJAX requests you must ensure that cookies are included in the request or requests will fail.  If you use the browser-flow for server-side apps, the services need to run on a common top-level-domain and you need to forward the incoming HTTP Cookie header to this endpoint:  &#x60;&#x60;&#x60;js pseudo-code example router.get(\&#39;/recovery\&#39;, async function (req, res) { const flow &#x3D; await client.getVerificationFlow(req.header(\&#39;cookie\&#39;), req.query[\&#39;flow\&#39;])  res.render(\&#39;verification\&#39;, flow) }) &#x60;&#x60;&#x60;  More information can be found at [Ory Kratos Email and Phone Verification Documentation](https://www.ory.com/docs/kratos/self-service/flows/verify-email-account-activation).

### Example

```ts
import {
  Configuration,
  FrontendApi,
} from '@ory/client-fetch';
import type { GetVerificationFlowRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const api = new FrontendApi();

  const body = {
    // string | The Flow ID  The value for this parameter comes from `request` URL Query parameter sent to your application (e.g. `/verification?flow=abcde`).
    id: id_example,
    // string | HTTP Cookies  When using the SDK on the server side you must include the HTTP Cookie Header originally sent to your HTTP handler here. (optional)
    cookie: cookie_example,
  } satisfies GetVerificationFlowRequest;

  try {
    const data = await api.getVerificationFlow(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `string` | The Flow ID  The value for this parameter comes from &#x60;request&#x60; URL Query parameter sent to your application (e.g. &#x60;/verification?flow&#x3D;abcde&#x60;). | [Defaults to `undefined`] |
| **cookie** | `string` | HTTP Cookies  When using the SDK on the server side you must include the HTTP Cookie Header originally sent to your HTTP handler here. | [Optional] [Defaults to `undefined`] |

### Return type

[**VerificationFlow**](VerificationFlow.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | A Verification Flow |  -  |
| **403** | JSON API Error Response |  -  |
| **404** | JSON API Error Response |  -  |
| **0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getWebAuthnJavaScript

> string getWebAuthnJavaScript()

Get WebAuthn JavaScript

This endpoint provides JavaScript which is needed in order to perform WebAuthn login and registration.  If you are building a JavaScript Browser App (e.g. in ReactJS or AngularJS) you will need to load this file:  &#x60;&#x60;&#x60;html &lt;script src&#x3D;\&quot;https://public-kratos.example.org/.well-known/ory/webauthn.js\&quot; type&#x3D;\&quot;script\&quot; async /&gt; &#x60;&#x60;&#x60;  More information can be found at [Ory Kratos User Login](https://www.ory.com/docs/kratos/self-service/flows/user-login) and [User Registration Documentation](https://www.ory.com/docs/kratos/self-service/flows/user-registration).

### Example

```ts
import {
  Configuration,
  FrontendApi,
} from '@ory/client-fetch';
import type { GetWebAuthnJavaScriptRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const api = new FrontendApi();

  try {
    const data = await api.getWebAuthnJavaScript();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getWebAuthnRelatedOrigins

> WebAuthnRelatedOrigins getWebAuthnRelatedOrigins()

Get WebAuthn Related Origins

This endpoint serves the WebAuthn Related Origin Requests document specified in https://www.w3.org/TR/webauthn-3/#sctn-related-origins. It lists the web origins allowed to use this domain as their WebAuthn relying party ID. Browsers fetch it when a page requests a relying party ID that does not match the page\&#39;s own origin.  The document contains the relying party origins configured for the enabled WebAuthn and passkey methods.

### Example

```ts
import {
  Configuration,
  FrontendApi,
} from '@ory/client-fetch';
import type { GetWebAuthnRelatedOriginsRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const api = new FrontendApi();

  try {
    const data = await api.getWebAuthnRelatedOrigins();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**WebAuthnRelatedOrigins**](WebAuthnRelatedOrigins.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | WebAuthn Related Origins |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getWellKnownChangePassword

> ErrorGeneric getWellKnownChangePassword()

Change Password URL

This endpoint implements the W3C \&quot;change password URL\&quot; well-known location by redirecting the browser to the configured settings UI. Password managers follow this redirect to take users straight to the page where they can change their password.

### Example

```ts
import {
  Configuration,
  FrontendApi,
} from '@ory/client-fetch';
import type { GetWellKnownChangePasswordRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const api = new FrontendApi();

  try {
    const data = await api.getWellKnownChangePassword();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**ErrorGeneric**](ErrorGeneric.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **303** | Empty responses are sent when, for example, resources are deleted. The HTTP status code for empty responses is typically 201. |  -  |
| **0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## initSamlLogin

> string initSamlLogin(provider, flow, purpose)

Initiate Native SAML Sign-In

This endpoint starts a native SP-initiated SAML sign-in for the given connection. It checks that the flow named by the &#x60;flow&#x60; query parameter exists as the kind named by &#x60;purpose&#x60;, builds a SAML AuthnRequest, and forwards the browser to the identity provider\&#39;s Single Sign-On endpoint -- either with an HTTP 302 redirect (HTTP-Redirect binding) or by returning a self-submitting HTML form (HTTP-POST binding).  A login or registration flow redirects here as a browser navigation once a SAML connection has been selected. A settings flow that links a SAML connection does not use this endpoint: its submit starts the sign-in. This endpoint is NOT INTENDED to be called directly by API clients: it is a browser navigation target, not a JSON API.

### Example

```ts
import {
  Configuration,
  FrontendApi,
} from '@ory/client-fetch';
import type { InitSamlLoginRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const api = new FrontendApi();

  const body = {
    // string | The SAML connection ID to start a native SP-initiated sign-in for.
    provider: provider_example,
    // string | The Login or Registration Flow ID this SAML sign-in continues.
    flow: flow_example,
    // 'login' | 'registration' | The kind of flow `flow` names: `login` or `registration`. The flow must exist in the named kind, or the request is not found.
    purpose: purpose_example,
  } satisfies InitSamlLoginRequest;

  try {
    const data = await api.initSamlLogin(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **provider** | `string` | The SAML connection ID to start a native SP-initiated sign-in for. | [Defaults to `undefined`] |
| **flow** | `string` | The Login or Registration Flow ID this SAML sign-in continues. | [Defaults to `undefined`] |
| **purpose** | `login`, `registration` | The kind of flow &#x60;flow&#x60; names: &#x60;login&#x60; or &#x60;registration&#x60;. The flow must exist in the named kind, or the request is not found. | [Defaults to `undefined`] [Enum: login, registration] |

### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The self-submitting HTML form the HTTP-POST binding renders to deliver the AuthnRequest to the identity provider. It is never parsed by an API client: the browser executes its onload handler and submits it automatically. |  -  |
| **302** | Empty responses are sent when, for example, resources are deleted. The HTTP status code for empty responses is typically 201. |  -  |
| **400** | JSON API Error Response |  -  |
| **404** | JSON API Error Response |  -  |
| **0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## initSamlLoginRequest

> string initSamlLoginRequest(provider, flow, purpose)

Initiate Native SAML Sign-In (Direct POST)

Identical to &#x60;GET /self-service/methods/saml/init/{provider}&#x60;, except the caller POSTs directly to this endpoint -- validated by the anti-CSRF middleware -- instead of being redirected here as a GET.

### Example

```ts
import {
  Configuration,
  FrontendApi,
} from '@ory/client-fetch';
import type { InitSamlLoginRequestRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const api = new FrontendApi();

  const body = {
    // string | The SAML connection ID to start a native SP-initiated sign-in for.
    provider: provider_example,
    // string | The Login or Registration Flow ID this SAML sign-in continues.
    flow: flow_example,
    // 'login' | 'registration' | The kind of flow `flow` names: `login` or `registration`. The flow must exist in the named kind, or the request is not found.
    purpose: purpose_example,
  } satisfies InitSamlLoginRequestRequest;

  try {
    const data = await api.initSamlLoginRequest(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **provider** | `string` | The SAML connection ID to start a native SP-initiated sign-in for. | [Defaults to `undefined`] |
| **flow** | `string` | The Login or Registration Flow ID this SAML sign-in continues. | [Defaults to `undefined`] |
| **purpose** | `login`, `registration` | The kind of flow &#x60;flow&#x60; names: &#x60;login&#x60; or &#x60;registration&#x60;. The flow must exist in the named kind, or the request is not found. | [Defaults to `undefined`] [Enum: login, registration] |

### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The self-submitting HTML form the HTTP-POST binding renders to deliver the AuthnRequest to the identity provider. It is never parsed by an API client: the browser executes its onload handler and submits it automatically. |  -  |
| **302** | Empty responses are sent when, for example, resources are deleted. The HTTP status code for empty responses is typically 201. |  -  |
| **400** | JSON API Error Response |  -  |
| **404** | JSON API Error Response |  -  |
| **0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listMySessions

> Array&lt;Session&gt; listMySessions(perPage, page, pageSize, pageToken, xSessionToken, cookie)

Get My Active Sessions

This endpoints returns all other active sessions that belong to the logged-in user. The current session can be retrieved by calling the &#x60;/sessions/whoami&#x60; endpoint.

### Example

```ts
import {
  Configuration,
  FrontendApi,
} from '@ory/client-fetch';
import type { ListMySessionsRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const api = new FrontendApi();

  const body = {
    // number | Deprecated Items per Page  DEPRECATED: Please use `page_token` instead. This parameter will be removed in the future.  This is the number of items per page. (optional)
    perPage: 789,
    // number | Deprecated Pagination Page  DEPRECATED: Please use `page_token` instead. This parameter will be removed in the future.  This value is currently an integer, but it is not sequential. The value is not the page number, but a reference. The next page can be any number and some numbers might return an empty list.  For example, page 2 might not follow after page 1. And even if page 3 and 5 exist, but page 4 might not exist. The first page can be retrieved by omitting this parameter. Following page pointers will be returned in the `Link` header. (optional)
    page: 789,
    // number | Page Size  This is the number of items per page to return. For details on pagination please head over to the [pagination documentation](https://www.ory.com/docs/ecosystem/api-design#pagination). (optional)
    pageSize: 789,
    // string | Next Page Token  The next page token. For details on pagination please head over to the [pagination documentation](https://www.ory.com/docs/ecosystem/api-design#pagination). (optional)
    pageToken: pageToken_example,
    // string | Set the Session Token when calling from non-browser clients. A session token has a format of `MP2YWEMeM8MxjkGKpH4dqOQ4Q4DlSPaj`. (optional)
    xSessionToken: xSessionToken_example,
    // string | Set the Cookie Header. This is especially useful when calling this endpoint from a server-side application. In that scenario you must include the HTTP Cookie Header which originally was included in the request to your server. An example of a session in the HTTP Cookie Header is: `ory_kratos_session=a19iOVAbdzdgl70Rq1QZmrKmcjDtdsviCTZx7m9a9yHIUS8Wa9T7hvqyGTsLHi6Qifn2WUfpAKx9DWp0SJGleIn9vh2YF4A16id93kXFTgIgmwIOvbVAScyrx7yVl6bPZnCx27ec4WQDtaTewC1CpgudeDV2jQQnSaCP6ny3xa8qLH-QUgYqdQuoA_LF1phxgRCUfIrCLQOkolX5nv3ze_f==`.  It is ok if more than one cookie are included here as all other cookies will be ignored. (optional)
    cookie: cookie_example,
  } satisfies ListMySessionsRequest;

  try {
    const data = await api.listMySessions(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **perPage** | `number` | Deprecated Items per Page  DEPRECATED: Please use &#x60;page_token&#x60; instead. This parameter will be removed in the future.  This is the number of items per page. | [Optional] [Defaults to `250`] |
| **page** | `number` | Deprecated Pagination Page  DEPRECATED: Please use &#x60;page_token&#x60; instead. This parameter will be removed in the future.  This value is currently an integer, but it is not sequential. The value is not the page number, but a reference. The next page can be any number and some numbers might return an empty list.  For example, page 2 might not follow after page 1. And even if page 3 and 5 exist, but page 4 might not exist. The first page can be retrieved by omitting this parameter. Following page pointers will be returned in the &#x60;Link&#x60; header. | [Optional] [Defaults to `undefined`] |
| **pageSize** | `number` | Page Size  This is the number of items per page to return. For details on pagination please head over to the [pagination documentation](https://www.ory.com/docs/ecosystem/api-design#pagination). | [Optional] [Defaults to `250`] |
| **pageToken** | `string` | Next Page Token  The next page token. For details on pagination please head over to the [pagination documentation](https://www.ory.com/docs/ecosystem/api-design#pagination). | [Optional] [Defaults to `undefined`] |
| **xSessionToken** | `string` | Set the Session Token when calling from non-browser clients. A session token has a format of &#x60;MP2YWEMeM8MxjkGKpH4dqOQ4Q4DlSPaj&#x60;. | [Optional] [Defaults to `undefined`] |
| **cookie** | `string` | Set the Cookie Header. This is especially useful when calling this endpoint from a server-side application. In that scenario you must include the HTTP Cookie Header which originally was included in the request to your server. An example of a session in the HTTP Cookie Header is: &#x60;ory_kratos_session&#x3D;a19iOVAbdzdgl70Rq1QZmrKmcjDtdsviCTZx7m9a9yHIUS8Wa9T7hvqyGTsLHi6Qifn2WUfpAKx9DWp0SJGleIn9vh2YF4A16id93kXFTgIgmwIOvbVAScyrx7yVl6bPZnCx27ec4WQDtaTewC1CpgudeDV2jQQnSaCP6ny3xa8qLH-QUgYqdQuoA_LF1phxgRCUfIrCLQOkolX5nv3ze_f&#x3D;&#x3D;&#x60;.  It is ok if more than one cookie are included here as all other cookies will be ignored. | [Optional] [Defaults to `undefined`] |

### Return type

[**Array&lt;Session&gt;**](Session.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | List My Session Response |  -  |
| **400** | JSON API Error Response |  -  |
| **401** | JSON API Error Response |  -  |
| **403** | JSON API Error Response |  -  |
| **0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## performNativeLogout

> performNativeLogout(performNativeLogoutBody)

Perform Logout for Native Apps

Use this endpoint to log out an identity using an Ory Session Token. If the Ory Session Token was successfully revoked, the server returns a 204 No Content response. A 204 No Content response is also sent when the Ory Session Token has been revoked already before.  If the Ory Session Token is malformed or does not exist a 403 Forbidden response will be returned.  This endpoint does not remove any HTTP Cookies - use the Browser-Based Self-Service Logout Flow instead.

### Example

```ts
import {
  Configuration,
  FrontendApi,
} from '@ory/client-fetch';
import type { PerformNativeLogoutRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const api = new FrontendApi();

  const body = {
    // PerformNativeLogoutBody
    performNativeLogoutBody: ...,
  } satisfies PerformNativeLogoutRequest;

  try {
    const data = await api.performNativeLogout(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **performNativeLogoutBody** | [PerformNativeLogoutBody](PerformNativeLogoutBody.md) |  | |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | Empty responses are sent when, for example, resources are deleted. The HTTP status code for empty responses is typically 201. |  -  |
| **400** | JSON API Error Response |  -  |
| **0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## submitSamlAssertion

> ErrorGeneric submitSamlAssertion(provider, relayState, sAMLResponse)

Native SAML Assertion Consumer Service (ACS)

This is the Assertion Consumer Service (ACS) for the native SAML engine. The identity provider delivers its SAML Response here via the HTTP-POST binding, carrying the RelayState token that correlates it with the AuthnRequest issued by the init endpoint. On success the browser is redirected to complete the login, registration, or settings-link flow that started the sign-in.  This endpoint is posted to directly by the identity provider\&#39;s browser and is NOT INTENDED to be called by API clients.  Every failure -- a replayed or unknown token, a malformed request, a provider mismatch, a response delivered to a browser other than the one that started the flow, or a signature/assertion validation failure -- is reported with the identical generic error, so the response body cannot be used to probe which check failed.

### Example

```ts
import {
  Configuration,
  FrontendApi,
} from '@ory/client-fetch';
import type { SubmitSamlAssertionRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const api = new FrontendApi();

  const body = {
    // string | The SAML connection ID this assertion is delivered for.
    provider: provider_example,
    // string | The opaque token that correlates this response with the AuthnRequest issued by `POST /self-service/methods/saml/init/{provider}`.  The PascalCase property name deliberately violates this API\\\'s snake_case convention: `RelayState` is the literal form-field name mandated by the SAML 2.0 HTTP-POST binding (OASIS SAML bindings spec), and every identity provider posts exactly this name. Do not rename it.
    relayState: relayState_example,
    // string | The base64-encoded, XML-serialized samlp:Response the identity provider produced for the AuthnRequest issued by `POST /self-service/methods/saml/init/{provider}`.  The PascalCase property name deliberately violates this API\\\'s snake_case convention: `SAMLResponse` is the literal form-field name mandated by the SAML 2.0 HTTP-POST binding (OASIS SAML bindings spec), and every identity provider posts exactly this name. Do not rename it.
    sAMLResponse: sAMLResponse_example,
  } satisfies SubmitSamlAssertionRequest;

  try {
    const data = await api.submitSamlAssertion(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **provider** | `string` | The SAML connection ID this assertion is delivered for. | [Defaults to `undefined`] |
| **relayState** | `string` | The opaque token that correlates this response with the AuthnRequest issued by &#x60;POST /self-service/methods/saml/init/{provider}&#x60;.  The PascalCase property name deliberately violates this API\\\&#39;s snake_case convention: &#x60;RelayState&#x60; is the literal form-field name mandated by the SAML 2.0 HTTP-POST binding (OASIS SAML bindings spec), and every identity provider posts exactly this name. Do not rename it. | [Defaults to `undefined`] |
| **sAMLResponse** | `string` | The base64-encoded, XML-serialized samlp:Response the identity provider produced for the AuthnRequest issued by &#x60;POST /self-service/methods/saml/init/{provider}&#x60;.  The PascalCase property name deliberately violates this API\\\&#39;s snake_case convention: &#x60;SAMLResponse&#x60; is the literal form-field name mandated by the SAML 2.0 HTTP-POST binding (OASIS SAML bindings spec), and every identity provider posts exactly this name. Do not rename it. | [Defaults to `undefined`] |

### Return type

[**ErrorGeneric**](ErrorGeneric.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/x-www-form-urlencoded`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **303** | Empty responses are sent when, for example, resources are deleted. The HTTP status code for empty responses is typically 201. |  -  |
| **400** | JSON API Error Response |  -  |
| **0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## toSession

> Session toSession(xSessionToken, cookie, tokenizeAs)

Check Who the Current HTTP Session Belongs To

Uses the HTTP Headers in the GET request to determine (e.g. by using checking the cookies) who is authenticated. Returns a session object in the body or 401 if the credentials are invalid or no credentials were sent. When the request it successful it adds the user ID to the \&#39;X-Kratos-Authenticated-Identity-Id\&#39; header in the response. For requests from an origin in &#x60;security.restricted_origins&#x60;, the response contains only the session ID and &#x60;active&#x60;, and &#x60;tokenize_as&#x60; is rejected with a 400.  If you call this endpoint from a server-side application, you must forward the HTTP Cookie Header to this endpoint:  &#x60;&#x60;&#x60;js pseudo-code example router.get(\&#39;/protected-endpoint\&#39;, async function (req, res) { const session &#x3D; await client.toSession(undefined, req.header(\&#39;cookie\&#39;))  console.log(session) }) &#x60;&#x60;&#x60;  When calling this endpoint from a non-browser application (e.g. mobile app) you must include the session token:  &#x60;&#x60;&#x60;js pseudo-code example ... const session &#x3D; await client.toSession(\&quot;the-session-token\&quot;)  console.log(session) &#x60;&#x60;&#x60;  When using a token template, the token is included in the &#x60;tokenized&#x60; field of the session.  &#x60;&#x60;&#x60;js pseudo-code example ... const session &#x3D; await client.toSession(\&quot;the-session-token\&quot;, { tokenize_as: \&quot;example-jwt-template\&quot; })  console.log(session.tokenized) // The JWT &#x60;&#x60;&#x60;  Depending on your configuration this endpoint might return a 403 status code if the session has a lower Authenticator Assurance Level (AAL) than is possible for the identity. This can happen if the identity has password + webauthn credentials (which would result in AAL2) but the session has only AAL1. If this error occurs, ask the user to sign in with the second factor or change the configuration.  This endpoint is useful for:  - AJAX calls. Remember to send credentials and set up CORS correctly! - Reverse proxies and API Gateways - Server-side calls - use the &#x60;X-Session-Token&#x60; header!  This endpoint authenticates users by checking:  - if the &#x60;Cookie&#x60; HTTP header was set containing an Ory Kratos Session Cookie; - if the &#x60;Authorization: bearer &lt;ory-session-token&gt;&#x60; HTTP header was set with a valid Ory Kratos Session Token; - if the &#x60;X-Session-Token&#x60; HTTP header was set with a valid Ory Kratos Session Token.  If none of these headers are set or the cookie or token are invalid, the endpoint returns a HTTP 401 status code.  As explained above, this request may fail due to several reasons. The &#x60;error.id&#x60; can be one of:  - &#x60;session_inactive&#x60;: No active session was found in the request (e.g. no Ory Session Cookie / Ory Session Token). - &#x60;session_aal2_required&#x60;: An active session was found but it does not fulfil the Authenticator Assurance Level, implying that the session must (e.g.) authenticate the second factor. - &#x60;session_aal2_enrollment_required&#x60;: An active session was found but the required Authenticator Assurance Level can not be reached because the identity has no second factor enrolled. Follow &#x60;redirect_browser_to&#x60; to the settings flow to enroll one. - &#x60;session_credential_required&#x60;: An active session was found but it must be authenticated with a specific credential first. Follow &#x60;redirect_browser_to&#x60; to the login flow to sign in with it.

### Example

```ts
import {
  Configuration,
  FrontendApi,
} from '@ory/client-fetch';
import type { ToSessionRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const api = new FrontendApi();

  const body = {
    // string | Set the Session Token when calling from non-browser clients. A session token has a format of `MP2YWEMeM8MxjkGKpH4dqOQ4Q4DlSPaj`. (optional)
    xSessionToken: MP2YWEMeM8MxjkGKpH4dqOQ4Q4DlSPaj,
    // string | Set the Cookie Header. This is especially useful when calling this endpoint from a server-side application. In that scenario you must include the HTTP Cookie Header which originally was included in the request to your server. An example of a session in the HTTP Cookie Header is: `ory_kratos_session=a19iOVAbdzdgl70Rq1QZmrKmcjDtdsviCTZx7m9a9yHIUS8Wa9T7hvqyGTsLHi6Qifn2WUfpAKx9DWp0SJGleIn9vh2YF4A16id93kXFTgIgmwIOvbVAScyrx7yVl6bPZnCx27ec4WQDtaTewC1CpgudeDV2jQQnSaCP6ny3xa8qLH-QUgYqdQuoA_LF1phxgRCUfIrCLQOkolX5nv3ze_f==`.  It is ok if more than one cookie are included here as all other cookies will be ignored. (optional)
    cookie: ory_session=a19iOVAbdzdgl70Rq1QZmrKmcjDtdsviCTZx7m9a9yHIUS8Wa9T7hvqyGTsLHi6Qifn2WUfpAKx9DWp0SJGleIn9vh2YF4A16id93kXFTgIgmwIOvbVAScyrx7yVl6bPZnCx27ec4WQDtaTewC1CpgudeDV2jQQnSaCP6ny3xa8qLH-QUgYqdQuoA_LF1phxgRCUfIrCLQOkolX5nv3ze_f==,
    // string | Returns the session additionally as a token (such as a JWT)  The value of this parameter has to be a valid, configured Ory Session token template. For more information head over to [the documentation](http://ory.sh/docs/identities/session-to-jwt-cors). (optional)
    tokenizeAs: tokenizeAs_example,
  } satisfies ToSessionRequest;

  try {
    const data = await api.toSession(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **xSessionToken** | `string` | Set the Session Token when calling from non-browser clients. A session token has a format of &#x60;MP2YWEMeM8MxjkGKpH4dqOQ4Q4DlSPaj&#x60;. | [Optional] [Defaults to `undefined`] |
| **cookie** | `string` | Set the Cookie Header. This is especially useful when calling this endpoint from a server-side application. In that scenario you must include the HTTP Cookie Header which originally was included in the request to your server. An example of a session in the HTTP Cookie Header is: &#x60;ory_kratos_session&#x3D;a19iOVAbdzdgl70Rq1QZmrKmcjDtdsviCTZx7m9a9yHIUS8Wa9T7hvqyGTsLHi6Qifn2WUfpAKx9DWp0SJGleIn9vh2YF4A16id93kXFTgIgmwIOvbVAScyrx7yVl6bPZnCx27ec4WQDtaTewC1CpgudeDV2jQQnSaCP6ny3xa8qLH-QUgYqdQuoA_LF1phxgRCUfIrCLQOkolX5nv3ze_f&#x3D;&#x3D;&#x60;.  It is ok if more than one cookie are included here as all other cookies will be ignored. | [Optional] [Defaults to `undefined`] |
| **tokenizeAs** | `string` | Returns the session additionally as a token (such as a JWT)  The value of this parameter has to be a valid, configured Ory Session token template. For more information head over to [the documentation](http://ory.sh/docs/identities/session-to-jwt-cors). | [Optional] [Defaults to `undefined`] |

### Return type

[**Session**](Session.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | A Session. For requests from an origin in &#x60;security.restricted_origins&#x60;, public endpoints return only &#x60;id&#x60; and &#x60;active&#x60;. |  -  |
| **400** | JSON API Error Response |  -  |
| **401** | JSON API Error Response |  -  |
| **403** | JSON API Error Response |  -  |
| **0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## updateFedcmFlow

> SuccessfulNativeLogin updateFedcmFlow(updateFedcmFlowBody)

Submit a FedCM token

Use this endpoint to submit a token from a FedCM provider through &#x60;navigator.credentials.get&#x60; and log the user in. The parameters from &#x60;navigator.credentials.get&#x60; must have come from &#x60;GET self-service/fed-cm/parameters&#x60;.

### Example

```ts
import {
  Configuration,
  FrontendApi,
} from '@ory/client-fetch';
import type { UpdateFedcmFlowRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const api = new FrontendApi();

  const body = {
    // UpdateFedcmFlowBody
    updateFedcmFlowBody: ...,
  } satisfies UpdateFedcmFlowRequest;

  try {
    const data = await api.updateFedcmFlow(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **updateFedcmFlowBody** | [UpdateFedcmFlowBody](UpdateFedcmFlowBody.md) |  | |

### Return type

[**SuccessfulNativeLogin**](SuccessfulNativeLogin.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`, `application/x-www-form-urlencoded`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The Response for Login Flows via API |  -  |
| **303** | Empty responses are sent when, for example, resources are deleted. The HTTP status code for empty responses is typically 201. |  -  |
| **400** | Login Flow |  -  |
| **410** | JSON API Error Response |  -  |
| **422** | Is sent when a flow requires a browser to change its location. |  -  |
| **0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## updateLoginFlow

> SuccessfulNativeLogin updateLoginFlow(flow, updateLoginFlowBody, xSessionToken, cookie)

Submit a Login Flow

Use this endpoint to complete a login flow. This endpoint behaves differently for API and browser flows.  API flows expect &#x60;application/json&#x60; to be sent in the body and responds with - HTTP 200 and a application/json body with the session token on success; - HTTP 410 if the original flow expired with the appropriate error messages set and optionally a &#x60;use_flow_id&#x60; parameter in the body; - HTTP 400 on form validation errors.  Browser flows expect a Content-Type of &#x60;application/x-www-form-urlencoded&#x60; or &#x60;application/json&#x60; to be sent in the body and respond with - a HTTP 303 redirect to the post/after login URL or the &#x60;return_to&#x60; value if it was set and if the login succeeded; - a HTTP 303 redirect to the login UI URL with the flow ID containing the validation errors otherwise.  Browser flows with an accept header of &#x60;application/json&#x60; will not redirect but instead respond with - HTTP 200 and a application/json body with the signed in identity and a &#x60;Set-Cookie&#x60; header on success; - HTTP 303 redirect to a fresh login flow if the original flow expired with the appropriate error messages set; - HTTP 400 on form validation errors.  If this endpoint is called with &#x60;Accept: application/json&#x60; in the header, the response contains the flow without a redirect. In the case of an error, the &#x60;error.id&#x60; of the JSON response body can be one of:  - &#x60;session_already_available&#x60;: The user is already signed in. - &#x60;security_csrf_violation&#x60;: Unable to fetch the flow because a CSRF violation occurred. - &#x60;security_identity_mismatch&#x60;: The requested &#x60;?return_to&#x60; address is not allowed to be used. Adjust this in the configuration! - &#x60;browser_location_change_required&#x60;: Usually sent when an AJAX request indicates that the browser needs to open a specific URL. Most likely used in Social Sign In flows.  More information can be found at [Ory Kratos User Login](https://www.ory.com/docs/kratos/self-service/flows/user-login) and [User Registration Documentation](https://www.ory.com/docs/kratos/self-service/flows/user-registration).

### Example

```ts
import {
  Configuration,
  FrontendApi,
} from '@ory/client-fetch';
import type { UpdateLoginFlowRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const api = new FrontendApi();

  const body = {
    // string | The Login Flow ID  The value for this parameter comes from `flow` URL Query parameter sent to your application (e.g. `/login?flow=abcde`).
    flow: flow_example,
    // UpdateLoginFlowBody
    updateLoginFlowBody: ...,
    // string | The Session Token of the Identity performing the settings flow. (optional)
    xSessionToken: xSessionToken_example,
    // string | HTTP Cookies  When using the SDK in a browser app, on the server side you must include the HTTP Cookie Header sent by the client to your server here. This ensures that CSRF and session cookies are respected. (optional)
    cookie: cookie_example,
  } satisfies UpdateLoginFlowRequest;

  try {
    const data = await api.updateLoginFlow(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **flow** | `string` | The Login Flow ID  The value for this parameter comes from &#x60;flow&#x60; URL Query parameter sent to your application (e.g. &#x60;/login?flow&#x3D;abcde&#x60;). | [Defaults to `undefined`] |
| **updateLoginFlowBody** | [UpdateLoginFlowBody](UpdateLoginFlowBody.md) |  | |
| **xSessionToken** | `string` | The Session Token of the Identity performing the settings flow. | [Optional] [Defaults to `undefined`] |
| **cookie** | `string` | HTTP Cookies  When using the SDK in a browser app, on the server side you must include the HTTP Cookie Header sent by the client to your server here. This ensures that CSRF and session cookies are respected. | [Optional] [Defaults to `undefined`] |

### Return type

[**SuccessfulNativeLogin**](SuccessfulNativeLogin.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`, `application/x-www-form-urlencoded`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The Response for Login Flows via API |  -  |
| **303** | Empty responses are sent when, for example, resources are deleted. The HTTP status code for empty responses is typically 201. |  -  |
| **400** | Login Flow |  -  |
| **410** | JSON API Error Response |  -  |
| **422** | Is sent when a flow requires a browser to change its location. |  -  |
| **0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## updateLogoutFlow

> updateLogoutFlow(token, returnTo, cookie)

Update Logout Flow

This endpoint logs out an identity in a self-service manner.  If the &#x60;Accept&#x60; HTTP header is not set to &#x60;application/json&#x60;, the browser will be redirected (HTTP 303 See Other) to the &#x60;return_to&#x60; parameter of the initial request or fall back to &#x60;urls.default_return_to&#x60;.  If the &#x60;Accept&#x60; HTTP header is set to &#x60;application/json&#x60;, a 204 No Content response will be sent on successful logout instead.  This endpoint is NOT INTENDED for API clients and only works with browsers (Chrome, Firefox, ...). For API clients you can call the &#x60;/self-service/logout/api&#x60; URL directly with the Ory Session Token.  More information can be found at [Ory Kratos User Logout Documentation](https://www.ory.com/docs/next/kratos/self-service/flows/user-logout).

### Example

```ts
import {
  Configuration,
  FrontendApi,
} from '@ory/client-fetch';
import type { UpdateLogoutFlowRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const api = new FrontendApi();

  const body = {
    // string | A Valid Logout Token  If you do not have a logout token because you only have a session cookie, call `/self-service/logout/browser` to generate a URL for this endpoint. (optional)
    token: token_example,
    // string | The URL to return to after the logout was completed. (optional)
    returnTo: returnTo_example,
    // string | HTTP Cookies  When using the SDK in a browser app, on the server side you must include the HTTP Cookie Header sent by the client to your server here. This ensures that CSRF and session cookies are respected. (optional)
    cookie: cookie_example,
  } satisfies UpdateLogoutFlowRequest;

  try {
    const data = await api.updateLogoutFlow(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **token** | `string` | A Valid Logout Token  If you do not have a logout token because you only have a session cookie, call &#x60;/self-service/logout/browser&#x60; to generate a URL for this endpoint. | [Optional] [Defaults to `undefined`] |
| **returnTo** | `string` | The URL to return to after the logout was completed. | [Optional] [Defaults to `undefined`] |
| **cookie** | `string` | HTTP Cookies  When using the SDK in a browser app, on the server side you must include the HTTP Cookie Header sent by the client to your server here. This ensures that CSRF and session cookies are respected. | [Optional] [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | Empty responses are sent when, for example, resources are deleted. The HTTP status code for empty responses is typically 201. |  -  |
| **303** | Empty responses are sent when, for example, resources are deleted. The HTTP status code for empty responses is typically 201. |  -  |
| **0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## updateRecoveryFlow

> RecoveryFlow updateRecoveryFlow(flow, updateRecoveryFlowBody, token, cookie)

Update Recovery Flow

Use this endpoint to update a recovery flow. This endpoint behaves differently for API and browser flows and has several states:  - &#x60;choose_method&#x60; expects &#x60;flow&#x60; (in the URL query) and &#x60;email&#x60; (in the body) to be sent and works with API- and Browser-initiated flows. - For API clients and Browser clients with HTTP Header &#x60;Accept: application/json&#x60; it either returns a HTTP 200 OK when the form is valid and HTTP 400 OK when the form is invalid. and a HTTP 303 See Other redirect with a fresh recovery flow if the flow was otherwise invalid (e.g. expired). - For Browser clients without HTTP Header &#x60;Accept&#x60; or with &#x60;Accept: text/_*&#x60; it returns a HTTP 303 See Other redirect to the Recovery UI URL with the Recovery Flow ID appended. - &#x60;sent_email&#x60; is the success state after &#x60;choose_method&#x60; for the &#x60;link&#x60; method and allows the user to request another recovery email. It works for both API and Browser-initiated flows and returns the same responses as the flow in &#x60;choose_method&#x60; state. - &#x60;passed_challenge&#x60; expects a &#x60;token&#x60; to be sent in the URL query and given the nature of the flow (\&quot;sending a recovery link\&quot;) does not have any API capabilities. The server responds with a HTTP 303 See Other redirect either to the Settings UI URL (if the link was valid) and instructs the user to update their password, or a redirect to the Recover UI URL with a new Recovery Flow ID which contains an error message that the recovery link was invalid.  More information can be found at [Ory Kratos Account Recovery Documentation](../self-service/flows/account-recovery).

### Example

```ts
import {
  Configuration,
  FrontendApi,
} from '@ory/client-fetch';
import type { UpdateRecoveryFlowRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const api = new FrontendApi();

  const body = {
    // string | The Recovery Flow ID  The value for this parameter comes from `flow` URL Query parameter sent to your application (e.g. `/recovery?flow=abcde`).
    flow: flow_example,
    // UpdateRecoveryFlowBody
    updateRecoveryFlowBody: ...,
    // string | Recovery Token  The recovery token which completes the recovery request. If the token is invalid (e.g. expired) an error will be shown to the end-user.  This parameter is usually set in a link and not used by any direct API call. (optional)
    token: token_example,
    // string | HTTP Cookies  When using the SDK in a browser app, on the server side you must include the HTTP Cookie Header sent by the client to your server here. This ensures that CSRF and session cookies are respected. (optional)
    cookie: cookie_example,
  } satisfies UpdateRecoveryFlowRequest;

  try {
    const data = await api.updateRecoveryFlow(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **flow** | `string` | The Recovery Flow ID  The value for this parameter comes from &#x60;flow&#x60; URL Query parameter sent to your application (e.g. &#x60;/recovery?flow&#x3D;abcde&#x60;). | [Defaults to `undefined`] |
| **updateRecoveryFlowBody** | [UpdateRecoveryFlowBody](UpdateRecoveryFlowBody.md) |  | |
| **token** | `string` | Recovery Token  The recovery token which completes the recovery request. If the token is invalid (e.g. expired) an error will be shown to the end-user.  This parameter is usually set in a link and not used by any direct API call. | [Optional] [Defaults to `undefined`] |
| **cookie** | `string` | HTTP Cookies  When using the SDK in a browser app, on the server side you must include the HTTP Cookie Header sent by the client to your server here. This ensures that CSRF and session cookies are respected. | [Optional] [Defaults to `undefined`] |

### Return type

[**RecoveryFlow**](RecoveryFlow.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`, `application/x-www-form-urlencoded`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | A Recovery Flow |  -  |
| **303** | Empty responses are sent when, for example, resources are deleted. The HTTP status code for empty responses is typically 201. |  -  |
| **400** | A Recovery Flow |  -  |
| **410** | JSON API Error Response |  -  |
| **422** | Is sent when a flow requires a browser to change its location. |  -  |
| **0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## updateRegistrationFlow

> SuccessfulNativeRegistration updateRegistrationFlow(flow, updateRegistrationFlowBody, cookie)

Update Registration Flow

Use this endpoint to complete a registration flow by sending an identity\&#39;s traits and password. This endpoint behaves differently for API and browser flows.  API flows expect &#x60;application/json&#x60; to be sent in the body and respond with - HTTP 200 and a application/json body with the created identity success - if the session hook is configured the &#x60;session&#x60; and &#x60;session_token&#x60; will also be included; - HTTP 410 if the original flow expired with the appropriate error messages set and optionally a &#x60;use_flow_id&#x60; parameter in the body; - HTTP 400 on form validation errors.  Browser flows expect a Content-Type of &#x60;application/x-www-form-urlencoded&#x60; or &#x60;application/json&#x60; to be sent in the body and respond with - a HTTP 303 redirect to the post/after registration URL or the &#x60;return_to&#x60; value if it was set and if the registration succeeded; - a HTTP 303 redirect to the registration UI URL with the flow ID containing the validation errors otherwise.  Browser flows with an accept header of &#x60;application/json&#x60; will not redirect but instead respond with - HTTP 200 and a application/json body with the signed in identity and a &#x60;Set-Cookie&#x60; header on success; - HTTP 303 redirect to a fresh login flow if the original flow expired with the appropriate error messages set; - HTTP 400 on form validation errors.  If this endpoint is called with &#x60;Accept: application/json&#x60; in the header, the response contains the flow without a redirect. In the case of an error, the &#x60;error.id&#x60; of the JSON response body can be one of:  - &#x60;session_already_available&#x60;: The user is already signed in. - &#x60;security_csrf_violation&#x60;: Unable to fetch the flow because a CSRF violation occurred. - &#x60;security_identity_mismatch&#x60;: The requested &#x60;?return_to&#x60; address is not allowed to be used. Adjust this in the configuration! - &#x60;browser_location_change_required&#x60;: Usually sent when an AJAX request indicates that the browser needs to open a specific URL. Most likely used in Social Sign In flows.  More information can be found at [Ory Kratos User Login](https://www.ory.com/docs/kratos/self-service/flows/user-login) and [User Registration Documentation](https://www.ory.com/docs/kratos/self-service/flows/user-registration).

### Example

```ts
import {
  Configuration,
  FrontendApi,
} from '@ory/client-fetch';
import type { UpdateRegistrationFlowRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const api = new FrontendApi();

  const body = {
    // string | The Registration Flow ID  The value for this parameter comes from `flow` URL Query parameter sent to your application (e.g. `/registration?flow=abcde`).
    flow: flow_example,
    // UpdateRegistrationFlowBody
    updateRegistrationFlowBody: ...,
    // string | HTTP Cookies  When using the SDK in a browser app, on the server side you must include the HTTP Cookie Header sent by the client to your server here. This ensures that CSRF and session cookies are respected. (optional)
    cookie: cookie_example,
  } satisfies UpdateRegistrationFlowRequest;

  try {
    const data = await api.updateRegistrationFlow(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **flow** | `string` | The Registration Flow ID  The value for this parameter comes from &#x60;flow&#x60; URL Query parameter sent to your application (e.g. &#x60;/registration?flow&#x3D;abcde&#x60;). | [Defaults to `undefined`] |
| **updateRegistrationFlowBody** | [UpdateRegistrationFlowBody](UpdateRegistrationFlowBody.md) |  | |
| **cookie** | `string` | HTTP Cookies  When using the SDK in a browser app, on the server side you must include the HTTP Cookie Header sent by the client to your server here. This ensures that CSRF and session cookies are respected. | [Optional] [Defaults to `undefined`] |

### Return type

[**SuccessfulNativeRegistration**](SuccessfulNativeRegistration.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`, `application/x-www-form-urlencoded`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The Response for Registration Flows via API |  -  |
| **303** | Empty responses are sent when, for example, resources are deleted. The HTTP status code for empty responses is typically 201. |  -  |
| **400** | Bad Request |  -  |
| **410** | JSON API Error Response |  -  |
| **422** | Is sent when a flow requires a browser to change its location. |  -  |
| **0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## updateSettingsFlow

> SettingsFlow updateSettingsFlow(flow, updateSettingsFlowBody, xSessionToken, cookie)

Complete Settings Flow

Use this endpoint to complete a settings flow by sending an identity\&#39;s updated password. This endpoint behaves differently for API and browser flows.  API-initiated flows expect &#x60;application/json&#x60; to be sent in the body and respond with - HTTP 200 and an application/json body with the session token on success; - HTTP 303 redirect to a fresh settings flow if the original flow expired with the appropriate error messages set; - HTTP 400 on form validation errors. - HTTP 401 when the endpoint is called without a valid session token. - HTTP 403 when &#x60;selfservice.flows.settings.privileged_session_max_age&#x60; was reached or the session\&#39;s AAL is too low. Implies that the user needs to re-authenticate.  Browser flows without HTTP Header &#x60;Accept&#x60; or with &#x60;Accept: text/_*&#x60; respond with - a HTTP 303 redirect to the post/after settings URL or the &#x60;return_to&#x60; value if it was set and if the flow succeeded; - a HTTP 303 redirect to the Settings UI URL with the flow ID containing the validation errors otherwise. - a HTTP 303 redirect to the login endpoint when &#x60;selfservice.flows.settings.privileged_session_max_age&#x60; was reached or the session\&#39;s AAL is too low.  Browser flows with HTTP Header &#x60;Accept: application/json&#x60; respond with - HTTP 200 and a application/json body with the signed in identity and a &#x60;Set-Cookie&#x60; header on success; - HTTP 303 redirect to a fresh login flow if the original flow expired with the appropriate error messages set; - HTTP 401 when the endpoint is called without a valid session cookie. - HTTP 403 when the page is accessed without a session cookie or the session\&#39;s AAL is too low. - HTTP 400 on form validation errors.  Depending on your configuration this endpoint might return a 403 error if the session has a lower Authenticator Assurance Level (AAL) than is possible for the identity. This can happen if the identity has password + webauthn credentials (which would result in AAL2) but the session has only AAL1. If this error occurs, ask the user to sign in with the second factor (happens automatically for server-side browser flows) or change the configuration.  If this endpoint is called with a &#x60;Accept: application/json&#x60; HTTP header, the response contains the flow without a redirect. In the case of an error, the &#x60;error.id&#x60; of the JSON response body can be one of:  - &#x60;session_refresh_required&#x60;: The identity requested to change something that needs a privileged session. Redirect the identity to the login init endpoint with query parameters &#x60;?refresh&#x3D;true&amp;return_to&#x3D;&lt;the-current-browser-url&gt;&#x60;, or initiate a refresh login flow otherwise. - &#x60;security_csrf_violation&#x60;: Unable to fetch the flow because a CSRF violation occurred. - &#x60;session_inactive&#x60;: No Ory Session was found - sign in a user first. - &#x60;session_credential_required&#x60;: The session must be authenticated with a specific credential first. Follow &#x60;redirect_browser_to&#x60; to the login flow to sign in with it. - &#x60;security_identity_mismatch&#x60;: The flow was interrupted with &#x60;session_refresh_required&#x60; but apparently some other identity logged in instead. - &#x60;security_identity_mismatch&#x60;: The requested &#x60;?return_to&#x60; address is not allowed to be used. Adjust this in the configuration! - &#x60;browser_location_change_required&#x60;: Usually sent when an AJAX request indicates that the browser needs to open a specific URL. Most likely used in Social Sign In flows.  More information can be found at [Ory Kratos User Settings &amp; Profile Management Documentation](../self-service/flows/user-settings).

### Example

```ts
import {
  Configuration,
  FrontendApi,
} from '@ory/client-fetch';
import type { UpdateSettingsFlowRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const api = new FrontendApi();

  const body = {
    // string | The Settings Flow ID  The value for this parameter comes from `flow` URL Query parameter sent to your application (e.g. `/settings?flow=abcde`).
    flow: flow_example,
    // UpdateSettingsFlowBody
    updateSettingsFlowBody: ...,
    // string | The Session Token of the Identity performing the settings flow. (optional)
    xSessionToken: xSessionToken_example,
    // string | HTTP Cookies  When using the SDK in a browser app, on the server side you must include the HTTP Cookie Header sent by the client to your server here. This ensures that CSRF and session cookies are respected. (optional)
    cookie: cookie_example,
  } satisfies UpdateSettingsFlowRequest;

  try {
    const data = await api.updateSettingsFlow(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **flow** | `string` | The Settings Flow ID  The value for this parameter comes from &#x60;flow&#x60; URL Query parameter sent to your application (e.g. &#x60;/settings?flow&#x3D;abcde&#x60;). | [Defaults to `undefined`] |
| **updateSettingsFlowBody** | [UpdateSettingsFlowBody](UpdateSettingsFlowBody.md) |  | |
| **xSessionToken** | `string` | The Session Token of the Identity performing the settings flow. | [Optional] [Defaults to `undefined`] |
| **cookie** | `string` | HTTP Cookies  When using the SDK in a browser app, on the server side you must include the HTTP Cookie Header sent by the client to your server here. This ensures that CSRF and session cookies are respected. | [Optional] [Defaults to `undefined`] |

### Return type

[**SettingsFlow**](SettingsFlow.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`, `application/x-www-form-urlencoded`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Flow represents a Settings Flow |  -  |
| **303** | Empty responses are sent when, for example, resources are deleted. The HTTP status code for empty responses is typically 201. |  -  |
| **400** | Flow represents a Settings Flow |  -  |
| **401** | JSON API Error Response |  -  |
| **403** | JSON API Error Response |  -  |
| **410** | JSON API Error Response |  -  |
| **422** | Is sent when a flow requires a browser to change its location. |  -  |
| **0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## updateVerificationFlow

> VerificationFlow updateVerificationFlow(flow, updateVerificationFlowBody, token, cookie)

Complete Verification Flow

Use this endpoint to complete a verification flow. This endpoint behaves differently for API and browser flows and has several states:  - &#x60;choose_method&#x60; expects &#x60;flow&#x60; (in the URL query) and &#x60;email&#x60; (in the body) to be sent and works with API- and Browser-initiated flows. - For API clients and Browser clients with HTTP Header &#x60;Accept: application/json&#x60; it either returns a HTTP 200 OK when the form is valid and HTTP 400 OK when the form is invalid and a HTTP 303 See Other redirect with a fresh verification flow if the flow was otherwise invalid (e.g. expired). - For Browser clients without HTTP Header &#x60;Accept&#x60; or with &#x60;Accept: text/_*&#x60; it returns a HTTP 303 See Other redirect to the Verification UI URL with the Verification Flow ID appended. - &#x60;sent_email&#x60; is the success state after &#x60;choose_method&#x60; when using the &#x60;link&#x60; method and allows the user to request another verification email. It works for both API and Browser-initiated flows and returns the same responses as the flow in &#x60;choose_method&#x60; state. - &#x60;passed_challenge&#x60; expects a &#x60;token&#x60; to be sent in the URL query and given the nature of the flow (\&quot;sending a verification link\&quot;) does not have any API capabilities. The server responds with a HTTP 303 See Other redirect either to the Settings UI URL (if the link was valid) and instructs the user to update their password, or a redirect to the Verification UI URL with a new Verification Flow ID which contains an error message that the verification link was invalid.  More information can be found at [Ory Kratos Email and Phone Verification Documentation](https://www.ory.com/docs/kratos/self-service/flows/verify-email-account-activation).

### Example

```ts
import {
  Configuration,
  FrontendApi,
} from '@ory/client-fetch';
import type { UpdateVerificationFlowRequest } from '@ory/client-fetch';

async function example() {
  console.log("🚀 Testing @ory/client-fetch SDK...");
  const api = new FrontendApi();

  const body = {
    // string | The Verification Flow ID  The value for this parameter comes from `flow` URL Query parameter sent to your application (e.g. `/verification?flow=abcde`).
    flow: flow_example,
    // UpdateVerificationFlowBody
    updateVerificationFlowBody: ...,
    // string | Verification Token  The verification token which completes the verification request. If the token is invalid (e.g. expired) an error will be shown to the end-user.  This parameter is usually set in a link and not used by any direct API call. (optional)
    token: token_example,
    // string | HTTP Cookies  When using the SDK in a browser app, on the server side you must include the HTTP Cookie Header sent by the client to your server here. This ensures that CSRF and session cookies are respected. (optional)
    cookie: cookie_example,
  } satisfies UpdateVerificationFlowRequest;

  try {
    const data = await api.updateVerificationFlow(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **flow** | `string` | The Verification Flow ID  The value for this parameter comes from &#x60;flow&#x60; URL Query parameter sent to your application (e.g. &#x60;/verification?flow&#x3D;abcde&#x60;). | [Defaults to `undefined`] |
| **updateVerificationFlowBody** | [UpdateVerificationFlowBody](UpdateVerificationFlowBody.md) |  | |
| **token** | `string` | Verification Token  The verification token which completes the verification request. If the token is invalid (e.g. expired) an error will be shown to the end-user.  This parameter is usually set in a link and not used by any direct API call. | [Optional] [Defaults to `undefined`] |
| **cookie** | `string` | HTTP Cookies  When using the SDK in a browser app, on the server side you must include the HTTP Cookie Header sent by the client to your server here. This ensures that CSRF and session cookies are respected. | [Optional] [Defaults to `undefined`] |

### Return type

[**VerificationFlow**](VerificationFlow.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`, `application/x-www-form-urlencoded`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | A Verification Flow |  -  |
| **303** | Empty responses are sent when, for example, resources are deleted. The HTTP status code for empty responses is typically 201. |  -  |
| **400** | A Verification Flow |  -  |
| **410** | JSON API Error Response |  -  |
| **0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

