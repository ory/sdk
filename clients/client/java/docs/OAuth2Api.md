# OAuth2Api

All URIs are relative to *https://playground.projects.oryapis.com*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**acceptOAuth2ConsentRequest**](OAuth2Api.md#acceptOAuth2ConsentRequest) | **PUT** /admin/oauth2/auth/requests/consent/accept | Accept OAuth 2.0 Consent Request |
| [**acceptOAuth2LoginRequest**](OAuth2Api.md#acceptOAuth2LoginRequest) | **PUT** /admin/oauth2/auth/requests/login/accept | Accept OAuth 2.0 Login Request |
| [**acceptOAuth2LogoutRequest**](OAuth2Api.md#acceptOAuth2LogoutRequest) | **PUT** /admin/oauth2/auth/requests/logout/accept | Accept OAuth 2.0 Session Logout Request |
| [**acceptUserCodeRequest**](OAuth2Api.md#acceptUserCodeRequest) | **PUT** /admin/oauth2/auth/requests/device/accept | Accept OAuth 2.0 Device User Code Request |
| [**createOAuth2Client**](OAuth2Api.md#createOAuth2Client) | **POST** /admin/clients | Create OAuth 2.0 Client |
| [**deleteOAuth2Client**](OAuth2Api.md#deleteOAuth2Client) | **DELETE** /admin/clients/{id} | Delete OAuth 2.0 Client |
| [**deleteOAuth2Token**](OAuth2Api.md#deleteOAuth2Token) | **DELETE** /admin/oauth2/tokens | Delete All Access Tokens of an OAuth 2.0 Client |
| [**deleteRotatedOAuth2ClientSecrets**](OAuth2Api.md#deleteRotatedOAuth2ClientSecrets) | **DELETE** /admin/clients/{id}/secrets/rotate | Delete Rotated OAuth 2.0 Client Secrets |
| [**deleteTrustedOAuth2JwtGrantIssuer**](OAuth2Api.md#deleteTrustedOAuth2JwtGrantIssuer) | **DELETE** /admin/trust/grants/jwt-bearer/issuers/{id} | Delete Trusted OAuth2 JWT Bearer Grant Type Issuer |
| [**getOAuth2Client**](OAuth2Api.md#getOAuth2Client) | **GET** /admin/clients/{id} | Get an OAuth 2.0 Client |
| [**getOAuth2ConsentRequest**](OAuth2Api.md#getOAuth2ConsentRequest) | **GET** /admin/oauth2/auth/requests/consent | Get OAuth 2.0 Consent Request |
| [**getOAuth2LoginRequest**](OAuth2Api.md#getOAuth2LoginRequest) | **GET** /admin/oauth2/auth/requests/login | Get OAuth 2.0 Login Request |
| [**getOAuth2LogoutRequest**](OAuth2Api.md#getOAuth2LogoutRequest) | **GET** /admin/oauth2/auth/requests/logout | Get OAuth 2.0 Session Logout Request |
| [**getTrustedOAuth2JwtGrantIssuer**](OAuth2Api.md#getTrustedOAuth2JwtGrantIssuer) | **GET** /admin/trust/grants/jwt-bearer/issuers/{id} | Get Trusted OAuth2 JWT Bearer Grant Type Issuer |
| [**introspectOAuth2Token**](OAuth2Api.md#introspectOAuth2Token) | **POST** /admin/oauth2/introspect | Introspect OAuth2 Access and Refresh Tokens |
| [**listOAuth2Clients**](OAuth2Api.md#listOAuth2Clients) | **GET** /admin/clients | List OAuth 2.0 Clients |
| [**listOAuth2ConsentSessions**](OAuth2Api.md#listOAuth2ConsentSessions) | **GET** /admin/oauth2/auth/sessions/consent | List OAuth 2.0 Consent Sessions of a Subject |
| [**listTrustedOAuth2JwtGrantIssuers**](OAuth2Api.md#listTrustedOAuth2JwtGrantIssuers) | **GET** /admin/trust/grants/jwt-bearer/issuers | List Trusted OAuth2 JWT Bearer Grant Type Issuers |
| [**oAuth2Authorize**](OAuth2Api.md#oAuth2Authorize) | **GET** /oauth2/auth | OAuth 2.0 Authorize Endpoint |
| [**oAuth2DeviceFlow**](OAuth2Api.md#oAuth2DeviceFlow) | **POST** /oauth2/device/auth | OAuth 2.0 Device Authorization Endpoint |
| [**oauth2TokenExchange**](OAuth2Api.md#oauth2TokenExchange) | **POST** /oauth2/token | The OAuth 2.0 Token Endpoint |
| [**patchOAuth2Client**](OAuth2Api.md#patchOAuth2Client) | **PATCH** /admin/clients/{id} | Patch OAuth 2.0 Client |
| [**performOAuth2DeviceVerificationFlow**](OAuth2Api.md#performOAuth2DeviceVerificationFlow) | **GET** /oauth2/device/verify | OAuth 2.0 Device Verification Endpoint |
| [**rejectOAuth2ConsentRequest**](OAuth2Api.md#rejectOAuth2ConsentRequest) | **PUT** /admin/oauth2/auth/requests/consent/reject | Reject OAuth 2.0 Consent Request |
| [**rejectOAuth2LoginRequest**](OAuth2Api.md#rejectOAuth2LoginRequest) | **PUT** /admin/oauth2/auth/requests/login/reject | Reject OAuth 2.0 Login Request |
| [**rejectOAuth2LogoutRequest**](OAuth2Api.md#rejectOAuth2LogoutRequest) | **PUT** /admin/oauth2/auth/requests/logout/reject | Reject OAuth 2.0 Session Logout Request |
| [**revokeOAuth2ConsentSessions**](OAuth2Api.md#revokeOAuth2ConsentSessions) | **DELETE** /admin/oauth2/auth/sessions/consent | Revoke OAuth 2.0 Consent Sessions of a Subject |
| [**revokeOAuth2LoginSessions**](OAuth2Api.md#revokeOAuth2LoginSessions) | **DELETE** /admin/oauth2/auth/sessions/login | Revoke OAuth 2.0 Login Sessions by Subject or Session ID |
| [**revokeOAuth2Token**](OAuth2Api.md#revokeOAuth2Token) | **POST** /oauth2/revoke | Revoke OAuth 2.0 Access or Refresh Token |
| [**rotateOAuth2ClientSecret**](OAuth2Api.md#rotateOAuth2ClientSecret) | **POST** /admin/clients/{id}/secrets/rotate | Rotate OAuth 2.0 Client Secret |
| [**setOAuth2Client**](OAuth2Api.md#setOAuth2Client) | **PUT** /admin/clients/{id} | Set OAuth 2.0 Client |
| [**setOAuth2ClientLifespans**](OAuth2Api.md#setOAuth2ClientLifespans) | **PUT** /admin/clients/{id}/lifespans | Set OAuth 2.0 Client Token Lifespans |
| [**trustOAuth2JwtGrantIssuer**](OAuth2Api.md#trustOAuth2JwtGrantIssuer) | **POST** /admin/trust/grants/jwt-bearer/issuers | Trust OAuth2 JWT Bearer Grant Type Issuer |


<a id="acceptOAuth2ConsentRequest"></a>
# **acceptOAuth2ConsentRequest**
> OAuth2RedirectTo acceptOAuth2ConsentRequest(consentChallenge, acceptOAuth2ConsentRequest)

Accept OAuth 2.0 Consent Request

After the end-user logged in, Ory redirects the browser to your consent UI with a &#x60;consent_challenge&#x60; query parameter. The consent UI uses the challenge to fetch the consent request, asks the end-user whether the OAuth 2.0 client that started the flow may access resources on their behalf, and then accepts or rejects the request.  A consent challenge is valid until &#x60;ttl.login_consent_request&#x60; (30 minutes by default) after the authorization request started. An expired challenge returns &#x60;401&#x60; with the error &#x60;request_unauthorized&#x60;, and an unknown challenge returns &#x60;404&#x60;.  This endpoint tells Ory that the end-user authorized the OAuth 2.0 client. The request body contains the granted scopes and audiences, session data for the tokens, and whether Ory should remember the consent for later requests. The response contains the URL to redirect the browser to.  In Ory Network, the Ory Account Experience is the default consent UI.

### Example
```java
// Import classes:
import sh.ory.ApiClient;
import sh.ory.ApiException;
import sh.ory.Configuration;
import sh.ory.auth.*;
import sh.ory.models.*;
import sh.ory.api.OAuth2Api;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://playground.projects.oryapis.com");
    
    // Configure HTTP bearer authorization: oryAccessToken
    HttpBearerAuth oryAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("oryAccessToken");
    oryAccessToken.setBearerToken("BEARER TOKEN");

    OAuth2Api apiInstance = new OAuth2Api(defaultClient);
    String consentChallenge = "Yiou_TZPgW3E8p3aL7zNJWM3AOCGkqL5IOETK9cUYuLArlTFuXnrjCeud7Zo38p-"; // String | OAuth 2.0 Consent Request Challenge
    AcceptOAuth2ConsentRequest acceptOAuth2ConsentRequest = new AcceptOAuth2ConsentRequest(); // AcceptOAuth2ConsentRequest | 
    try {
      OAuth2RedirectTo result = apiInstance.acceptOAuth2ConsentRequest(consentChallenge, acceptOAuth2ConsentRequest);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling OAuth2Api#acceptOAuth2ConsentRequest");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **consentChallenge** | **String**| OAuth 2.0 Consent Request Challenge | |
| **acceptOAuth2ConsentRequest** | [**AcceptOAuth2ConsentRequest**](AcceptOAuth2ConsentRequest.md)|  | [optional] |

### Return type

[**OAuth2RedirectTo**](OAuth2RedirectTo.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OAuth 2.0 Redirect Browser To |  -  |
| **400** | The request is invalid. |  -  |
| **401** | The request is not authenticated, or its credentials are invalid. |  -  |
| **404** | The requested resource does not exist. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

<a id="acceptOAuth2LoginRequest"></a>
# **acceptOAuth2LoginRequest**
> OAuth2RedirectTo acceptOAuth2LoginRequest(loginChallenge, acceptOAuth2LoginRequest)

Accept OAuth 2.0 Login Request

When an authorization code, hybrid, implicit, or device flow starts, Ory redirects the end-user&#39;s browser to your login UI with a &#x60;login_challenge&#x60; query parameter. The login UI uses the challenge to fetch the login request, authenticates the end-user, and then accepts or rejects the request.  A login challenge is valid until &#x60;ttl.login_consent_request&#x60; (30 minutes by default) after the authorization request started. An expired challenge returns &#x60;401&#x60; with the error &#x60;request_unauthorized&#x60;, and an unknown challenge returns &#x60;404&#x60;.  This endpoint tells Ory that the end-user authenticated. The request body contains the end-user&#39;s ID (&#x60;subject&#x60;) and whether Ory should remember the login session in a browser cookie for later authorization requests. The response contains the URL to redirect the browser to.  Ory remembers only the subject and the authentication time with a login session. When &#x60;skip&#x60; is &#x60;true&#x60;, send &#x60;acr&#x60;, &#x60;amr&#x60;, &#x60;context&#x60;, and &#x60;force_subject_identifier&#x60; again; Ory doesn&#39;t reuse the values of earlier logins.

### Example
```java
// Import classes:
import sh.ory.ApiClient;
import sh.ory.ApiException;
import sh.ory.Configuration;
import sh.ory.auth.*;
import sh.ory.models.*;
import sh.ory.api.OAuth2Api;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://playground.projects.oryapis.com");
    
    // Configure HTTP bearer authorization: oryAccessToken
    HttpBearerAuth oryAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("oryAccessToken");
    oryAccessToken.setBearerToken("BEARER TOKEN");

    OAuth2Api apiInstance = new OAuth2Api(defaultClient);
    String loginChallenge = "GvF-I-LLmN7vHXkbvI29eI4gPsLSA2YC8ODmBOTJ9Wmqdw2moMTC_1DCPZWvdAl0"; // String | OAuth 2.0 Login Request Challenge
    AcceptOAuth2LoginRequest acceptOAuth2LoginRequest = new AcceptOAuth2LoginRequest(); // AcceptOAuth2LoginRequest | 
    try {
      OAuth2RedirectTo result = apiInstance.acceptOAuth2LoginRequest(loginChallenge, acceptOAuth2LoginRequest);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling OAuth2Api#acceptOAuth2LoginRequest");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **loginChallenge** | **String**| OAuth 2.0 Login Request Challenge | |
| **acceptOAuth2LoginRequest** | [**AcceptOAuth2LoginRequest**](AcceptOAuth2LoginRequest.md)|  | [optional] |

### Return type

[**OAuth2RedirectTo**](OAuth2RedirectTo.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OAuth 2.0 Redirect Browser To |  -  |
| **400** | The request is invalid. |  -  |
| **401** | The request is not authenticated, or its credentials are invalid. |  -  |
| **404** | The requested resource does not exist. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

<a id="acceptOAuth2LogoutRequest"></a>
# **acceptOAuth2LogoutRequest**
> OAuth2RedirectTo acceptOAuth2LogoutRequest(logoutChallenge)

Accept OAuth 2.0 Session Logout Request

Confirms a logout request. The response contains a &#x60;redirect_to&#x60; URL; redirect the browser there. When the browser follows it, Ory ends the login session, notifies clients through OpenID Connect front-channel and back-channel logout, and redirects the browser to the client&#39;s &#x60;post_logout_redirect_uri&#x60; or to the default post-logout URL. The logout challenge stays valid until &#x60;expires_at&#x60;.

### Example
```java
// Import classes:
import sh.ory.ApiClient;
import sh.ory.ApiException;
import sh.ory.Configuration;
import sh.ory.auth.*;
import sh.ory.models.*;
import sh.ory.api.OAuth2Api;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://playground.projects.oryapis.com");
    
    // Configure HTTP bearer authorization: oryAccessToken
    HttpBearerAuth oryAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("oryAccessToken");
    oryAccessToken.setBearerToken("BEARER TOKEN");

    OAuth2Api apiInstance = new OAuth2Api(defaultClient);
    String logoutChallenge = "KHlGmYy1En25m1UTuYwwdtIRFq8gHXcdxGDDH79POY220qMiZekUi_IvwVzl8pzK"; // String | OAuth 2.0 Logout Request Challenge
    try {
      OAuth2RedirectTo result = apiInstance.acceptOAuth2LogoutRequest(logoutChallenge);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling OAuth2Api#acceptOAuth2LogoutRequest");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **logoutChallenge** | **String**| OAuth 2.0 Logout Request Challenge | |

### Return type

[**OAuth2RedirectTo**](OAuth2RedirectTo.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OAuth 2.0 Redirect Browser To |  -  |
| **401** | The request is not authenticated, or its credentials are invalid. |  -  |
| **404** | The requested resource does not exist. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

<a id="acceptUserCodeRequest"></a>
# **acceptUserCodeRequest**
> OAuth2RedirectTo acceptUserCodeRequest(deviceChallenge, acceptDeviceUserCodeRequest)

Accept OAuth 2.0 Device User Code Request

Checks the user code that the end-user entered in your device verification UI. If it belongs to an active device authorization request, the response contains a &#x60;redirect_to&#x60; URL; redirect the browser there to continue with the login and consent flow for the client that started the device authorization. Ory marks the user code as used when that flow completes. An unknown or expired user code returns &#x60;400&#x60;.

### Example
```java
// Import classes:
import sh.ory.ApiClient;
import sh.ory.ApiException;
import sh.ory.Configuration;
import sh.ory.auth.*;
import sh.ory.models.*;
import sh.ory.api.OAuth2Api;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://playground.projects.oryapis.com");
    
    // Configure HTTP bearer authorization: oryAccessToken
    HttpBearerAuth oryAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("oryAccessToken");
    oryAccessToken.setBearerToken("BEARER TOKEN");

    OAuth2Api apiInstance = new OAuth2Api(defaultClient);
    String deviceChallenge = "gGrgELxqz78zfdC8Lyp7DgJwWyHFvsNn7F19t2ASbZX7XZGlavSN4UHI-vqJUVQH"; // String | The `device_challenge` query parameter that Ory appended to the device verification URL.
    AcceptDeviceUserCodeRequest acceptDeviceUserCodeRequest = new AcceptDeviceUserCodeRequest(); // AcceptDeviceUserCodeRequest | 
    try {
      OAuth2RedirectTo result = apiInstance.acceptUserCodeRequest(deviceChallenge, acceptDeviceUserCodeRequest);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling OAuth2Api#acceptUserCodeRequest");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **deviceChallenge** | **String**| The &#x60;device_challenge&#x60; query parameter that Ory appended to the device verification URL. | |
| **acceptDeviceUserCodeRequest** | [**AcceptDeviceUserCodeRequest**](AcceptDeviceUserCodeRequest.md)|  | [optional] |

### Return type

[**OAuth2RedirectTo**](OAuth2RedirectTo.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OAuth 2.0 Redirect Browser To |  -  |
| **400** | The request is invalid. |  -  |
| **401** | The request is not authenticated, or its credentials are invalid. |  -  |
| **404** | The requested resource does not exist. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

<a id="createOAuth2Client"></a>
# **createOAuth2Client**
> OAuth2Client createOAuth2Client(oauth2Client)

Create OAuth 2.0 Client

Create a new OAuth 2.0 client. If you pass &#x60;client_secret&#x60; the secret is used, otherwise a random secret is generated. The secret is echoed in the response. It is not possible to retrieve it later on.  The response also contains a registration access token for the OpenID Connect Dynamic Client Registration endpoints. If a client with the same ID exists, or was deleted a short time ago, the request fails with &#x60;409&#x60;.

### Example
```java
// Import classes:
import sh.ory.ApiClient;
import sh.ory.ApiException;
import sh.ory.Configuration;
import sh.ory.auth.*;
import sh.ory.models.*;
import sh.ory.api.OAuth2Api;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://playground.projects.oryapis.com");
    
    // Configure HTTP bearer authorization: oryAccessToken
    HttpBearerAuth oryAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("oryAccessToken");
    oryAccessToken.setBearerToken("BEARER TOKEN");

    OAuth2Api apiInstance = new OAuth2Api(defaultClient);
    OAuth2Client oauth2Client = new OAuth2Client(); // OAuth2Client | OAuth 2.0 Client Request Body
    try {
      OAuth2Client result = apiInstance.createOAuth2Client(oauth2Client);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling OAuth2Api#createOAuth2Client");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **oauth2Client** | [**OAuth2Client**](OAuth2Client.md)| OAuth 2.0 Client Request Body | |

### Return type

[**OAuth2Client**](OAuth2Client.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | OAuth 2.0 Client |  -  |
| **400** | The request is invalid. |  -  |
| **409** | The request conflicts with an existing resource. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

<a id="deleteOAuth2Client"></a>
# **deleteOAuth2Client**
> deleteOAuth2Client(id, clientId)

Delete OAuth 2.0 Client

Deletes an OAuth 2.0 client and the data that belongs to it, such as its tokens and consent sessions. Deleting a client that does not exist fails with &#x60;404&#x60;. The client ID stays reserved for a short time after the deletion; creating a client with that ID during this time fails with &#x60;409&#x60;.

### Example
```java
// Import classes:
import sh.ory.ApiClient;
import sh.ory.ApiException;
import sh.ory.Configuration;
import sh.ory.auth.*;
import sh.ory.models.*;
import sh.ory.api.OAuth2Api;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://playground.projects.oryapis.com");
    
    // Configure HTTP bearer authorization: oryAccessToken
    HttpBearerAuth oryAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("oryAccessToken");
    oryAccessToken.setBearerToken("BEARER TOKEN");

    OAuth2Api apiInstance = new OAuth2Api(defaultClient);
    String id = "f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c"; // String | The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to `-` and send the ID in the `client_id` query parameter.
    String clientId = "https://app.example.com/oauth2/client-metadata.json"; // String | The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the `id` path parameter to `-` and send the client ID in this parameter. If you set `id` to another value, both must name the same client, or the request fails with `400`. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: `client_id=https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json`
    try {
      apiInstance.deleteOAuth2Client(id, clientId);
    } catch (ApiException e) {
      System.err.println("Exception when calling OAuth2Api#deleteOAuth2Client");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | **String**| The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to &#x60;-&#x60; and send the ID in the &#x60;client_id&#x60; query parameter. | |
| **clientId** | **String**| The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the &#x60;id&#x60; path parameter to &#x60;-&#x60; and send the client ID in this parameter. If you set &#x60;id&#x60; to another value, both must name the same client, or the request fails with &#x60;400&#x60;. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: &#x60;client_id&#x3D;https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json&#x60; | [optional] |

### Return type

null (empty response body)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | The request succeeded. The response has no body. |  -  |
| **400** | The request is invalid. |  -  |
| **404** | The requested resource does not exist. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

<a id="deleteOAuth2Token"></a>
# **deleteOAuth2Token**
> deleteOAuth2Token(clientId)

Delete All Access Tokens of an OAuth 2.0 Client

Deletes all access tokens issued to the OAuth 2.0 client. Refresh tokens are not deleted, so the client can still use them to get new access tokens. To revoke a client&#39;s tokens completely, revoke its refresh tokens or its consent sessions. JWT access tokens remain valid for resource servers that verify them without introspection until they expire. The endpoint returns status 204 even if the client has no access tokens.

### Example
```java
// Import classes:
import sh.ory.ApiClient;
import sh.ory.ApiException;
import sh.ory.Configuration;
import sh.ory.auth.*;
import sh.ory.models.*;
import sh.ory.api.OAuth2Api;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://playground.projects.oryapis.com");
    
    // Configure HTTP bearer authorization: oryAccessToken
    HttpBearerAuth oryAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("oryAccessToken");
    oryAccessToken.setBearerToken("BEARER TOKEN");

    OAuth2Api apiInstance = new OAuth2Api(defaultClient);
    String clientId = "f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c"; // String | OAuth 2.0 Client ID
    try {
      apiInstance.deleteOAuth2Token(clientId);
    } catch (ApiException e) {
      System.err.println("Exception when calling OAuth2Api#deleteOAuth2Token");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **clientId** | **String**| OAuth 2.0 Client ID | |

### Return type

null (empty response body)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | The request succeeded. The response has no body. |  -  |
| **400** | The request is invalid. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

<a id="deleteRotatedOAuth2ClientSecrets"></a>
# **deleteRotatedOAuth2ClientSecrets**
> OAuth2Client deleteRotatedOAuth2ClientSecrets(id, clientId)

Delete Rotated OAuth 2.0 Client Secrets

Removes all rotated secrets from an OAuth 2.0 client. This should be called after all services have been updated to use the new secret and the old secrets are no longer needed.  Only clients that use the &#x60;client_secret_basic&#x60; or &#x60;client_secret_post&#x60; authentication method have rotated secrets; for other clients, the request fails with &#x60;400&#x60;.

### Example
```java
// Import classes:
import sh.ory.ApiClient;
import sh.ory.ApiException;
import sh.ory.Configuration;
import sh.ory.auth.*;
import sh.ory.models.*;
import sh.ory.api.OAuth2Api;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://playground.projects.oryapis.com");
    
    // Configure HTTP bearer authorization: oryAccessToken
    HttpBearerAuth oryAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("oryAccessToken");
    oryAccessToken.setBearerToken("BEARER TOKEN");

    OAuth2Api apiInstance = new OAuth2Api(defaultClient);
    String id = "f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c"; // String | The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to `-` and send the ID in the `client_id` query parameter.
    String clientId = "https://app.example.com/oauth2/client-metadata.json"; // String | The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the `id` path parameter to `-` and send the client ID in this parameter. If you set `id` to another value, both must name the same client, or the request fails with `400`. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: `client_id=https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json`
    try {
      OAuth2Client result = apiInstance.deleteRotatedOAuth2ClientSecrets(id, clientId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling OAuth2Api#deleteRotatedOAuth2ClientSecrets");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | **String**| The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to &#x60;-&#x60; and send the ID in the &#x60;client_id&#x60; query parameter. | |
| **clientId** | **String**| The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the &#x60;id&#x60; path parameter to &#x60;-&#x60; and send the client ID in this parameter. If you set &#x60;id&#x60; to another value, both must name the same client, or the request fails with &#x60;400&#x60;. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: &#x60;client_id&#x3D;https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json&#x60; | [optional] |

### Return type

[**OAuth2Client**](OAuth2Client.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OAuth 2.0 Client |  -  |
| **400** | The request is invalid. |  -  |
| **404** | The requested resource does not exist. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

<a id="deleteTrustedOAuth2JwtGrantIssuer"></a>
# **deleteTrustedOAuth2JwtGrantIssuer**
> deleteTrustedOAuth2JwtGrantIssuer(id)

Delete Trusted OAuth2 JWT Bearer Grant Type Issuer

Use this endpoint to delete a trust relationship of the JWT bearer grant. The ID is the one returned when you created the trust relationship.

### Example
```java
// Import classes:
import sh.ory.ApiClient;
import sh.ory.ApiException;
import sh.ory.Configuration;
import sh.ory.auth.*;
import sh.ory.models.*;
import sh.ory.api.OAuth2Api;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://playground.projects.oryapis.com");
    
    // Configure HTTP bearer authorization: oryAccessToken
    HttpBearerAuth oryAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("oryAccessToken");
    oryAccessToken.setBearerToken("BEARER TOKEN");

    OAuth2Api apiInstance = new OAuth2Api(defaultClient);
    String id = "c7e2a9d4-5b1f-4e8a-a3c6-9d0b2f4e6a81"; // String | The ID of the trust relationship.
    try {
      apiInstance.deleteTrustedOAuth2JwtGrantIssuer(id);
    } catch (ApiException e) {
      System.err.println("Exception when calling OAuth2Api#deleteTrustedOAuth2JwtGrantIssuer");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | **String**| The ID of the trust relationship. | |

### Return type

null (empty response body)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | The request succeeded. The response has no body. |  -  |
| **400** | The request is invalid. |  -  |
| **404** | The requested resource does not exist. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

<a id="getOAuth2Client"></a>
# **getOAuth2Client**
> OAuth2Client getOAuth2Client(id, clientId)

Get an OAuth 2.0 Client

Get an OAuth 2.0 client by its ID. This endpoint never returns the client secret.

### Example
```java
// Import classes:
import sh.ory.ApiClient;
import sh.ory.ApiException;
import sh.ory.Configuration;
import sh.ory.auth.*;
import sh.ory.models.*;
import sh.ory.api.OAuth2Api;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://playground.projects.oryapis.com");
    
    // Configure HTTP bearer authorization: oryAccessToken
    HttpBearerAuth oryAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("oryAccessToken");
    oryAccessToken.setBearerToken("BEARER TOKEN");

    OAuth2Api apiInstance = new OAuth2Api(defaultClient);
    String id = "f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c"; // String | The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to `-` and send the ID in the `client_id` query parameter.
    String clientId = "https://app.example.com/oauth2/client-metadata.json"; // String | The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the `id` path parameter to `-` and send the client ID in this parameter. If you set `id` to another value, both must name the same client, or the request fails with `400`. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: `client_id=https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json`
    try {
      OAuth2Client result = apiInstance.getOAuth2Client(id, clientId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling OAuth2Api#getOAuth2Client");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | **String**| The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to &#x60;-&#x60; and send the ID in the &#x60;client_id&#x60; query parameter. | |
| **clientId** | **String**| The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the &#x60;id&#x60; path parameter to &#x60;-&#x60; and send the client ID in this parameter. If you set &#x60;id&#x60; to another value, both must name the same client, or the request fails with &#x60;400&#x60;. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: &#x60;client_id&#x3D;https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json&#x60; | [optional] |

### Return type

[**OAuth2Client**](OAuth2Client.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OAuth 2.0 Client |  -  |
| **400** | The request is invalid. |  -  |
| **404** | The requested resource does not exist. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

<a id="getOAuth2ConsentRequest"></a>
# **getOAuth2ConsentRequest**
> OAuth2ConsentRequest getOAuth2ConsentRequest(consentChallenge)

Get OAuth 2.0 Consent Request

After the end-user logged in, Ory redirects the browser to your consent UI with a &#x60;consent_challenge&#x60; query parameter. The consent UI uses the challenge to fetch the consent request, asks the end-user whether the OAuth 2.0 client that started the flow may access resources on their behalf, and then accepts or rejects the request.  A consent challenge is valid until &#x60;ttl.login_consent_request&#x60; (30 minutes by default) after the authorization request started. An expired challenge returns &#x60;401&#x60; with the error &#x60;request_unauthorized&#x60;, and an unknown challenge returns &#x60;404&#x60;.  In Ory Network, the Ory Account Experience is the default consent UI.

### Example
```java
// Import classes:
import sh.ory.ApiClient;
import sh.ory.ApiException;
import sh.ory.Configuration;
import sh.ory.auth.*;
import sh.ory.models.*;
import sh.ory.api.OAuth2Api;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://playground.projects.oryapis.com");
    
    // Configure HTTP bearer authorization: oryAccessToken
    HttpBearerAuth oryAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("oryAccessToken");
    oryAccessToken.setBearerToken("BEARER TOKEN");

    OAuth2Api apiInstance = new OAuth2Api(defaultClient);
    String consentChallenge = "Yiou_TZPgW3E8p3aL7zNJWM3AOCGkqL5IOETK9cUYuLArlTFuXnrjCeud7Zo38p-"; // String | OAuth 2.0 Consent Request Challenge
    try {
      OAuth2ConsentRequest result = apiInstance.getOAuth2ConsentRequest(consentChallenge);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling OAuth2Api#getOAuth2ConsentRequest");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **consentChallenge** | **String**| OAuth 2.0 Consent Request Challenge | |

### Return type

[**OAuth2ConsentRequest**](OAuth2ConsentRequest.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Contains information on an ongoing consent request. |  -  |
| **400** | The request is invalid. |  -  |
| **401** | The request is not authenticated, or its credentials are invalid. |  -  |
| **404** | The requested resource does not exist. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

<a id="getOAuth2LoginRequest"></a>
# **getOAuth2LoginRequest**
> OAuth2LoginRequest getOAuth2LoginRequest(loginChallenge)

Get OAuth 2.0 Login Request

When an authorization code, hybrid, implicit, or device flow starts, Ory redirects the end-user&#39;s browser to your login UI with a &#x60;login_challenge&#x60; query parameter. The login UI uses the challenge to fetch the login request, authenticates the end-user, and then accepts or rejects the request.  A login challenge is valid until &#x60;ttl.login_consent_request&#x60; (30 minutes by default) after the authorization request started. An expired challenge returns &#x60;401&#x60; with the error &#x60;request_unauthorized&#x60;, and an unknown challenge returns &#x60;404&#x60;.  In Ory Network, the Ory Account Experience is the default login UI.

### Example
```java
// Import classes:
import sh.ory.ApiClient;
import sh.ory.ApiException;
import sh.ory.Configuration;
import sh.ory.auth.*;
import sh.ory.models.*;
import sh.ory.api.OAuth2Api;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://playground.projects.oryapis.com");
    
    // Configure HTTP bearer authorization: oryAccessToken
    HttpBearerAuth oryAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("oryAccessToken");
    oryAccessToken.setBearerToken("BEARER TOKEN");

    OAuth2Api apiInstance = new OAuth2Api(defaultClient);
    String loginChallenge = "GvF-I-LLmN7vHXkbvI29eI4gPsLSA2YC8ODmBOTJ9Wmqdw2moMTC_1DCPZWvdAl0"; // String | OAuth 2.0 Login Request Challenge
    try {
      OAuth2LoginRequest result = apiInstance.getOAuth2LoginRequest(loginChallenge);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling OAuth2Api#getOAuth2LoginRequest");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **loginChallenge** | **String**| OAuth 2.0 Login Request Challenge | |

### Return type

[**OAuth2LoginRequest**](OAuth2LoginRequest.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Contains information on an ongoing login request. |  -  |
| **400** | The request is invalid. |  -  |
| **401** | The request is not authenticated, or its credentials are invalid. |  -  |
| **404** | The requested resource does not exist. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

<a id="getOAuth2LogoutRequest"></a>
# **getOAuth2LogoutRequest**
> OAuth2LogoutRequest getOAuth2LogoutRequest(logoutChallenge)

Get OAuth 2.0 Session Logout Request

Returns the logout request identified by the &#x60;logout_challenge&#x60; query parameter that Ory appended to the URL of your logout UI. Use it to show the end-user which session ends and which client asked for it.

### Example
```java
// Import classes:
import sh.ory.ApiClient;
import sh.ory.ApiException;
import sh.ory.Configuration;
import sh.ory.auth.*;
import sh.ory.models.*;
import sh.ory.api.OAuth2Api;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://playground.projects.oryapis.com");
    
    // Configure HTTP bearer authorization: oryAccessToken
    HttpBearerAuth oryAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("oryAccessToken");
    oryAccessToken.setBearerToken("BEARER TOKEN");

    OAuth2Api apiInstance = new OAuth2Api(defaultClient);
    String logoutChallenge = "KHlGmYy1En25m1UTuYwwdtIRFq8gHXcdxGDDH79POY220qMiZekUi_IvwVzl8pzK"; // String | OAuth 2.0 Logout Request Challenge
    try {
      OAuth2LogoutRequest result = apiInstance.getOAuth2LogoutRequest(logoutChallenge);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling OAuth2Api#getOAuth2LogoutRequest");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **logoutChallenge** | **String**| OAuth 2.0 Logout Request Challenge | |

### Return type

[**OAuth2LogoutRequest**](OAuth2LogoutRequest.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Contains information about an ongoing logout request. |  -  |
| **401** | The request is not authenticated, or its credentials are invalid. |  -  |
| **404** | The requested resource does not exist. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

<a id="getTrustedOAuth2JwtGrantIssuer"></a>
# **getTrustedOAuth2JwtGrantIssuer**
> TrustedOAuth2JwtGrantIssuer getTrustedOAuth2JwtGrantIssuer(id)

Get Trusted OAuth2 JWT Bearer Grant Type Issuer

Use this endpoint to get a trust relationship of the JWT bearer grant. The ID is the one returned when you created the trust relationship.

### Example
```java
// Import classes:
import sh.ory.ApiClient;
import sh.ory.ApiException;
import sh.ory.Configuration;
import sh.ory.auth.*;
import sh.ory.models.*;
import sh.ory.api.OAuth2Api;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://playground.projects.oryapis.com");
    
    // Configure HTTP bearer authorization: oryAccessToken
    HttpBearerAuth oryAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("oryAccessToken");
    oryAccessToken.setBearerToken("BEARER TOKEN");

    OAuth2Api apiInstance = new OAuth2Api(defaultClient);
    String id = "c7e2a9d4-5b1f-4e8a-a3c6-9d0b2f4e6a81"; // String | The ID of the trust relationship.
    try {
      TrustedOAuth2JwtGrantIssuer result = apiInstance.getTrustedOAuth2JwtGrantIssuer(id);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling OAuth2Api#getTrustedOAuth2JwtGrantIssuer");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | **String**| The ID of the trust relationship. | |

### Return type

[**TrustedOAuth2JwtGrantIssuer**](TrustedOAuth2JwtGrantIssuer.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OAuth2 JWT Bearer Grant Type Issuer Trust Relationship |  -  |
| **400** | The request is invalid. |  -  |
| **404** | The requested resource does not exist. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

<a id="introspectOAuth2Token"></a>
# **introspectOAuth2Token**
> IntrospectedOAuth2Token introspectOAuth2Token(token, scope, tokenTypeHint)

Introspect OAuth2 Access and Refresh Tokens

Checks whether an access or refresh token is active, that is, neither expired nor revoked, and returns its metadata. An inactive or unknown token returns status 200 with &#x60;{\&quot;active\&quot;: false}&#x60;. You can add data to the &#x60;ext&#x60; field by setting &#x60;session.access_token&#x60; when you accept the consent request.

### Example
```java
// Import classes:
import sh.ory.ApiClient;
import sh.ory.ApiException;
import sh.ory.Configuration;
import sh.ory.auth.*;
import sh.ory.models.*;
import sh.ory.api.OAuth2Api;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://playground.projects.oryapis.com");
    
    // Configure HTTP bearer authorization: oryAccessToken
    HttpBearerAuth oryAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("oryAccessToken");
    oryAccessToken.setBearerToken("BEARER TOKEN");

    OAuth2Api apiInstance = new OAuth2Api(defaultClient);
    String token = "token_example"; // String | The string value of the token. For access tokens, this is the \\\"access_token\\\" value returned from the token endpoint defined in OAuth 2.0. For refresh tokens, this is the \\\"refresh_token\\\" value returned.
    String scope = "scope_example"; // String | Space-delimited scopes that the token must have. If the token lacks any of them, `active` is `false`.
    String tokenTypeHint = "tokenTypeHint_example"; // String | The type of the token, `access_token` or `refresh_token`. The server uses it to look up the token faster and still introspects a token of the other type.
    try {
      IntrospectedOAuth2Token result = apiInstance.introspectOAuth2Token(token, scope, tokenTypeHint);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling OAuth2Api#introspectOAuth2Token");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **token** | **String**| The string value of the token. For access tokens, this is the \\\&quot;access_token\\\&quot; value returned from the token endpoint defined in OAuth 2.0. For refresh tokens, this is the \\\&quot;refresh_token\\\&quot; value returned. | |
| **scope** | **String**| Space-delimited scopes that the token must have. If the token lacks any of them, &#x60;active&#x60; is &#x60;false&#x60;. | [optional] |
| **tokenTypeHint** | **String**| The type of the token, &#x60;access_token&#x60; or &#x60;refresh_token&#x60;. The server uses it to look up the token faster and still introspects a token of the other type. | [optional] |

### Return type

[**IntrospectedOAuth2Token**](IntrospectedOAuth2Token.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: application/x-www-form-urlencoded
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The session data of an access or refresh token as specified by [IETF RFC 7662](https://tools.ietf.org/html/rfc7662). |  -  |
| **400** | The request is invalid. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

<a id="listOAuth2Clients"></a>
# **listOAuth2Clients**
> List&lt;OAuth2Client&gt; listOAuth2Clients(pageSize, pageToken, clientName, owner)

List OAuth 2.0 Clients

Lists the OAuth 2.0 clients, ordered by client ID. The response never includes client secrets.  The list is paginated: it returns up to &#x60;page_size&#x60; clients, 100 by default and at most 500. Follow the &#x60;next&#x60; link in the &#x60;Link&#x60; response header to get the next page.

### Example
```java
// Import classes:
import sh.ory.ApiClient;
import sh.ory.ApiException;
import sh.ory.Configuration;
import sh.ory.auth.*;
import sh.ory.models.*;
import sh.ory.api.OAuth2Api;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://playground.projects.oryapis.com");
    
    // Configure HTTP bearer authorization: oryAccessToken
    HttpBearerAuth oryAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("oryAccessToken");
    oryAccessToken.setBearerToken("BEARER TOKEN");

    OAuth2Api apiInstance = new OAuth2Api(defaultClient);
    Long pageSize = 100L; // Long | The number of items per page. Values above the maximum are reduced to the maximum. For details on pagination, see the [pagination documentation](https://www.ory.com/docs/ecosystem/api-design#pagination).
    String pageToken = "pageToken_example"; // String | The `page_token` of the `next` link in the `Link` header of the previous page. Omit it to get the first page.
    String clientName = "Example App"; // String | Only return clients whose `client_name` is exactly this value.  URL-encoded in the query: `client_name=Example%20App`
    String owner = "example-org"; // String | Only return clients whose `owner` is exactly this value.
    try {
      List<OAuth2Client> result = apiInstance.listOAuth2Clients(pageSize, pageToken, clientName, owner);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling OAuth2Api#listOAuth2Clients");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **pageSize** | **Long**| The number of items per page. Values above the maximum are reduced to the maximum. For details on pagination, see the [pagination documentation](https://www.ory.com/docs/ecosystem/api-design#pagination). | [optional] [default to 100] |
| **pageToken** | **String**| The &#x60;page_token&#x60; of the &#x60;next&#x60; link in the &#x60;Link&#x60; header of the previous page. Omit it to get the first page. | [optional] |
| **clientName** | **String**| Only return clients whose &#x60;client_name&#x60; is exactly this value.  URL-encoded in the query: &#x60;client_name&#x3D;Example%20App&#x60; | [optional] |
| **owner** | **String**| Only return clients whose &#x60;owner&#x60; is exactly this value. | [optional] |

### Return type

[**List&lt;OAuth2Client&gt;**](OAuth2Client.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Paginated OAuth2 Client List Response |  * link - Links to the first page and, except on the last page, to the next page. For example, for the client list:  &lt;/admin/clients?page_size&#x3D;50&amp;page_token&#x3D;...&gt;; rel&#x3D;\&quot;first\&quot;,&lt;/admin/clients?page_size&#x3D;50&amp;page_token&#x3D;...&gt;; rel&#x3D;\&quot;next\&quot;  To get the next page, request the &#x60;next&#x60; link or pass its &#x60;page_token&#x60;. <br>  |
| **400** | The request is invalid. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

<a id="listOAuth2ConsentSessions"></a>
# **listOAuth2ConsentSessions**
> List&lt;OAuth2ConsentSession&gt; listOAuth2ConsentSessions(subject, pageSize, pageToken, loginSessionId)

List OAuth 2.0 Consent Sessions of a Subject

This endpoint lists the consent sessions that a subject granted, with the client and the granted scopes and audiences. The list includes consent sessions granted without &#x60;remember&#x60;. It excludes authorizations in which consent was skipped, consent sessions whose &#x60;remember_for&#x60; has elapsed, and consent sessions of deleted clients. If the subject is unknown or has not granted any consent yet, the endpoint returns an empty JSON array.  The results are paginated: follow the &#x60;next&#x60; link in the &#x60;Link&#x60; header until it is absent. A page can contain fewer items than &#x60;page_size&#x60;.

### Example
```java
// Import classes:
import sh.ory.ApiClient;
import sh.ory.ApiException;
import sh.ory.Configuration;
import sh.ory.auth.*;
import sh.ory.models.*;
import sh.ory.api.OAuth2Api;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://playground.projects.oryapis.com");
    
    // Configure HTTP bearer authorization: oryAccessToken
    HttpBearerAuth oryAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("oryAccessToken");
    oryAccessToken.setBearerToken("BEARER TOKEN");

    OAuth2Api apiInstance = new OAuth2Api(defaultClient);
    String subject = "d7ef54b1-ec15-46e6-bccb-524b82c035e6"; // String | The subject to list the consent sessions for.
    Long pageSize = 100L; // Long | The number of items per page. Values above the maximum are reduced to the maximum. For details on pagination, see the [pagination documentation](https://www.ory.com/docs/ecosystem/api-design#pagination).
    String pageToken = "pageToken_example"; // String | The `page_token` of the `next` link in the `Link` header of the previous page. Omit it to get the first page.
    String loginSessionId = "3f1b5d7e-9a2c-4b6d-8e0f-1a3c5e7b9d2f"; // String | The login session id to list the consent sessions for.
    try {
      List<OAuth2ConsentSession> result = apiInstance.listOAuth2ConsentSessions(subject, pageSize, pageToken, loginSessionId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling OAuth2Api#listOAuth2ConsentSessions");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **subject** | **String**| The subject to list the consent sessions for. | |
| **pageSize** | **Long**| The number of items per page. Values above the maximum are reduced to the maximum. For details on pagination, see the [pagination documentation](https://www.ory.com/docs/ecosystem/api-design#pagination). | [optional] [default to 100] |
| **pageToken** | **String**| The &#x60;page_token&#x60; of the &#x60;next&#x60; link in the &#x60;Link&#x60; header of the previous page. Omit it to get the first page. | [optional] |
| **loginSessionId** | **String**| The login session id to list the consent sessions for. | [optional] |

### Return type

[**List&lt;OAuth2ConsentSession&gt;**](OAuth2ConsentSession.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Paginated OAuth 2.0 Consent Session List Response |  * link - Links to the first page and, except on the last page, to the next page. For example, for the client list:  &lt;/admin/clients?page_size&#x3D;50&amp;page_token&#x3D;...&gt;; rel&#x3D;\&quot;first\&quot;,&lt;/admin/clients?page_size&#x3D;50&amp;page_token&#x3D;...&gt;; rel&#x3D;\&quot;next\&quot;  To get the next page, request the &#x60;next&#x60; link or pass its &#x60;page_token&#x60;. <br>  |
| **400** | The request is invalid. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

<a id="listTrustedOAuth2JwtGrantIssuers"></a>
# **listTrustedOAuth2JwtGrantIssuers**
> List&lt;TrustedOAuth2JwtGrantIssuer&gt; listTrustedOAuth2JwtGrantIssuers(pageSize, pageToken, issuer)

List Trusted OAuth2 JWT Bearer Grant Type Issuers

Use this endpoint to list the trust relationships of the JWT bearer grant, including expired ones, which stay until you delete them. The list is paginated: follow the &#x60;next&#x60; link in the &#x60;Link&#x60; response header to get the next page.

### Example
```java
// Import classes:
import sh.ory.ApiClient;
import sh.ory.ApiException;
import sh.ory.Configuration;
import sh.ory.auth.*;
import sh.ory.models.*;
import sh.ory.api.OAuth2Api;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://playground.projects.oryapis.com");
    
    // Configure HTTP bearer authorization: oryAccessToken
    HttpBearerAuth oryAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("oryAccessToken");
    oryAccessToken.setBearerToken("BEARER TOKEN");

    OAuth2Api apiInstance = new OAuth2Api(defaultClient);
    Long pageSize = 100L; // Long | The number of items per page. Values above the maximum are reduced to the maximum. For details on pagination, see the [pagination documentation](https://www.ory.com/docs/ecosystem/api-design#pagination).
    String pageToken = "pageToken_example"; // String | The `page_token` of the `next` link in the `Link` header of the previous page. Omit it to get the first page.
    String issuer = "https://jwt-idp.example.com"; // String | If set, only trust relationships with this issuer are returned.  URL-encoded in the query: `issuer=https%3A%2F%2Fjwt-idp.example.com`
    try {
      List<TrustedOAuth2JwtGrantIssuer> result = apiInstance.listTrustedOAuth2JwtGrantIssuers(pageSize, pageToken, issuer);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling OAuth2Api#listTrustedOAuth2JwtGrantIssuers");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **pageSize** | **Long**| The number of items per page. Values above the maximum are reduced to the maximum. For details on pagination, see the [pagination documentation](https://www.ory.com/docs/ecosystem/api-design#pagination). | [optional] [default to 100] |
| **pageToken** | **String**| The &#x60;page_token&#x60; of the &#x60;next&#x60; link in the &#x60;Link&#x60; header of the previous page. Omit it to get the first page. | [optional] |
| **issuer** | **String**| If set, only trust relationships with this issuer are returned.  URL-encoded in the query: &#x60;issuer&#x3D;https%3A%2F%2Fjwt-idp.example.com&#x60; | [optional] |

### Return type

[**List&lt;TrustedOAuth2JwtGrantIssuer&gt;**](TrustedOAuth2JwtGrantIssuer.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Paginated Trust Relationship List Response |  * link - Links to the first page and, except on the last page, to the next page. For example, for the client list:  &lt;/admin/clients?page_size&#x3D;50&amp;page_token&#x3D;...&gt;; rel&#x3D;\&quot;first\&quot;,&lt;/admin/clients?page_size&#x3D;50&amp;page_token&#x3D;...&gt;; rel&#x3D;\&quot;next\&quot;  To get the next page, request the &#x60;next&#x60; link or pass its &#x60;page_token&#x60;. <br>  |
| **400** | The request is invalid. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

<a id="oAuth2Authorize"></a>
# **oAuth2Authorize**
> String oAuth2Authorize(resource, responseType, clientId, redirectUri, scope, state, nonce, codeChallenge, codeChallengeMethod, responseMode, audience, prompt, maxAge, idTokenHint, loginHint, acrValues, uiLocales, display, request, requestUri, identitySchema)

OAuth 2.0 Authorize Endpoint

Use an OAuth 2.0 and OpenID Connect library for your programming language instead of the Ory SDK to call this endpoint. You can find libraries at https://oauth.net/code/. The SDK includes this endpoint only for technical reasons.  Errors are returned to the client&#39;s &#x60;redirect_uri&#x60; as &#x60;error&#x60; and &#x60;error_description&#x60; parameters. If the request has no valid redirect URI, the end-user is redirected to the error UI instead. The endpoint also accepts the parameters as a form-encoded POST request.

### Example
```java
// Import classes:
import sh.ory.ApiClient;
import sh.ory.ApiException;
import sh.ory.Configuration;
import sh.ory.models.*;
import sh.ory.api.OAuth2Api;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://playground.projects.oryapis.com");

    OAuth2Api apiInstance = new OAuth2Api(defaultClient);
    List<String> resource = Arrays.asList(); // List<String> | An RFC 8707 resource indicator, repeated for several resources. When resource indicators are enabled (`feature_flags.resource_indicators_enabled`), each value must be an absolute URI without a fragment that exactly matches an entry in the client's `audience` list; otherwise, the request fails with `invalid_target`. The consent request lists the requested resources. When resource indicators are disabled, the parameter is ignored.  URL-encoded in the query: `resource=https%3A%2F%2Fapi.example.com`
    String responseType = "code"; // String | The response type determines the flow. Required. `code` starts the authorization code flow. The values `id_token`, `token`, and their space-delimited combinations with `code` start the implicit and hybrid flows, which require the client to have the `implicit` grant type.
    String clientId = "f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c"; // String | The ID of the OAuth 2.0 client. Required.
    String redirectUri = "https://app.example.com/oauth2/callback"; // String | The URL to send the authorization response to. It must exactly match one of the client's `redirect_uris`. Required for OpenID Connect requests and for clients with more than one redirect URI. A loopback redirect URI (`http://127.0.0.1` or `http://[::1]`) matches any port.  URL-encoded in the query: `redirect_uri=https%3A%2F%2Fapp.example.com%2Foauth2%2Fcallback`
    String scope = "openid offline_access"; // String | The space-delimited scopes the client requests. Each scope must be allowed for the client. `openid` makes the request an OpenID Connect request, and `offline_access` or `offline` requests a refresh token.  URL-encoded in the query: `scope=openid%20offline_access`
    String state = "af0ifjsldkj"; // String | An opaque value that the authorization response returns unchanged, to protect against cross-site request forgery. Required. It must be at least 8 characters long.
    String nonce = "n-0S6_WzA2Mj"; // String | A value that the ID token returns unchanged, to protect against replay attacks. Required for the implicit and hybrid flows that return an ID token. It must be at least 8 characters long.
    String codeChallenge = "mDapWxPQskVIZyQvWwTeLPJ040lc5ffVvyNOCDaFKfU"; // String | The PKCE code challenge (RFC 7636), derived from the `code_verifier` that the client sends to the token endpoint. With `S256`, it is the SHA-256 hash of the verifier, base64url-encoded without padding. With `plain`, it is the verifier itself. Required when the server or the client enforces PKCE.
    String codeChallengeMethod = "S256"; // String | The PKCE code challenge method. Use `S256`. `plain` works only if the server allows it, as `code_challenge_methods_supported` in the discovery document shows.
    String responseMode = "query"; // String | How the authorization response is returned to the redirect URI: `query`, `fragment`, or `form_post`. The default is `query` for `response_type=code` and `fragment` for all other response types.
    String audience = "https://api.example.com"; // String | The audiences the client requests for the access token, space-delimited or as a repeated parameter. Each audience must match an entry in the client's `audience` list. A URL also matches an entry with the same scheme and host whose path is a prefix of its path.  URL-encoded in the query: `audience=https%3A%2F%2Fapi.example.com`
    String prompt = "login"; // String | Space-delimited values that control the login and consent screens: `none` fails instead of showing a screen, `login` and `select_account` show the login screen even if the end-user is logged in, `consent` shows the consent screen even if the end-user consented before, and `registration` shows the registration screen instead of the login screen if a registration URL is configured.
    Long maxAge = 3600L; // Long | The maximum time in seconds since the end-user last authenticated. If it is older, the end-user must log in again.
    String idTokenHint = "eyJhbGciOiJSUzI1NiIsImtpZCI6ImIyYjZj…"; // String | A previously issued ID token of the end-user. If the end-user is logged in as another subject, the request fails with `login_required`.
    String loginHint = "jane.doe@example.com"; // String | A hint about the end-user's login identifier, such as an email address. The login UI receives it in the login request's `oidc_context`.  URL-encoded in the query: `login_hint=jane.doe%40example.com`
    String acrValues = "aal2"; // String | Space-delimited Authentication Context Class Reference values that the client requests, in order of preference. The login UI receives them in the login request's `oidc_context`.
    String uiLocales = "de-DE en"; // String | The end-user's preferred languages for the login and consent screens, as space-delimited BCP 47 language tags in order of preference. The login UI receives them in the login request's `oidc_context`.  URL-encoded in the query: `ui_locales=de-DE%20en`
    String display = "page"; // String | How the login and consent screens are displayed: `page`, `popup`, `touch`, or `wap`. The login UI receives it in the login request's `oidc_context`.
    String request = "eyJhbGciOiJSUzI1NiIsImtpZCI6ImMxZTNh…"; // String | A request object (OpenID Connect Core 1.0, Section 6): a JWT whose claims are authorization request parameters. Its claims override the query parameters of the same name. It is used only if `scope` in the query contains `openid`, and the client must have `jwks` or `jwks_uri` set. It must be signed with the client's key using RS256, RS384, RS512, PS256, PS384, PS512, ES256, ES384, ES512, ML-DSA-44, ML-DSA-65, or ML-DSA-87, or the algorithm in the client's `request_object_signing_alg`. A build with the FIPS 140-3 Go Cryptographic Module v1.0.0 does not support ML-DSA. `none` is accepted for unsigned request objects.
    String requestUri = "https://app.example.com/oauth2/request.jwt"; // String | The URL of a request object, which Ory fetches. It must be one of the client's `request_uris`, and it is used only if `scope` contains `openid`.  URL-encoded in the query: `request_uri=https%3A%2F%2Fapp.example.com%2Foauth2%2Frequest.jwt`
    String identitySchema = "customer"; // String | The ID of the identity schema to use on the login or registration screen. It is passed to the login UI.
    try {
      String result = apiInstance.oAuth2Authorize(resource, responseType, clientId, redirectUri, scope, state, nonce, codeChallenge, codeChallengeMethod, responseMode, audience, prompt, maxAge, idTokenHint, loginHint, acrValues, uiLocales, display, request, requestUri, identitySchema);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling OAuth2Api#oAuth2Authorize");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **resource** | [**List&lt;String&gt;**](String.md)| An RFC 8707 resource indicator, repeated for several resources. When resource indicators are enabled (&#x60;feature_flags.resource_indicators_enabled&#x60;), each value must be an absolute URI without a fragment that exactly matches an entry in the client&#39;s &#x60;audience&#x60; list; otherwise, the request fails with &#x60;invalid_target&#x60;. The consent request lists the requested resources. When resource indicators are disabled, the parameter is ignored.  URL-encoded in the query: &#x60;resource&#x3D;https%3A%2F%2Fapi.example.com&#x60; | [optional] |
| **responseType** | **String**| The response type determines the flow. Required. &#x60;code&#x60; starts the authorization code flow. The values &#x60;id_token&#x60;, &#x60;token&#x60;, and their space-delimited combinations with &#x60;code&#x60; start the implicit and hybrid flows, which require the client to have the &#x60;implicit&#x60; grant type. | [optional] |
| **clientId** | **String**| The ID of the OAuth 2.0 client. Required. | [optional] |
| **redirectUri** | **String**| The URL to send the authorization response to. It must exactly match one of the client&#39;s &#x60;redirect_uris&#x60;. Required for OpenID Connect requests and for clients with more than one redirect URI. A loopback redirect URI (&#x60;http://127.0.0.1&#x60; or &#x60;http://[::1]&#x60;) matches any port.  URL-encoded in the query: &#x60;redirect_uri&#x3D;https%3A%2F%2Fapp.example.com%2Foauth2%2Fcallback&#x60; | [optional] |
| **scope** | **String**| The space-delimited scopes the client requests. Each scope must be allowed for the client. &#x60;openid&#x60; makes the request an OpenID Connect request, and &#x60;offline_access&#x60; or &#x60;offline&#x60; requests a refresh token.  URL-encoded in the query: &#x60;scope&#x3D;openid%20offline_access&#x60; | [optional] |
| **state** | **String**| An opaque value that the authorization response returns unchanged, to protect against cross-site request forgery. Required. It must be at least 8 characters long. | [optional] |
| **nonce** | **String**| A value that the ID token returns unchanged, to protect against replay attacks. Required for the implicit and hybrid flows that return an ID token. It must be at least 8 characters long. | [optional] |
| **codeChallenge** | **String**| The PKCE code challenge (RFC 7636), derived from the &#x60;code_verifier&#x60; that the client sends to the token endpoint. With &#x60;S256&#x60;, it is the SHA-256 hash of the verifier, base64url-encoded without padding. With &#x60;plain&#x60;, it is the verifier itself. Required when the server or the client enforces PKCE. | [optional] |
| **codeChallengeMethod** | **String**| The PKCE code challenge method. Use &#x60;S256&#x60;. &#x60;plain&#x60; works only if the server allows it, as &#x60;code_challenge_methods_supported&#x60; in the discovery document shows. | [optional] |
| **responseMode** | **String**| How the authorization response is returned to the redirect URI: &#x60;query&#x60;, &#x60;fragment&#x60;, or &#x60;form_post&#x60;. The default is &#x60;query&#x60; for &#x60;response_type&#x3D;code&#x60; and &#x60;fragment&#x60; for all other response types. | [optional] |
| **audience** | **String**| The audiences the client requests for the access token, space-delimited or as a repeated parameter. Each audience must match an entry in the client&#39;s &#x60;audience&#x60; list. A URL also matches an entry with the same scheme and host whose path is a prefix of its path.  URL-encoded in the query: &#x60;audience&#x3D;https%3A%2F%2Fapi.example.com&#x60; | [optional] |
| **prompt** | **String**| Space-delimited values that control the login and consent screens: &#x60;none&#x60; fails instead of showing a screen, &#x60;login&#x60; and &#x60;select_account&#x60; show the login screen even if the end-user is logged in, &#x60;consent&#x60; shows the consent screen even if the end-user consented before, and &#x60;registration&#x60; shows the registration screen instead of the login screen if a registration URL is configured. | [optional] |
| **maxAge** | **Long**| The maximum time in seconds since the end-user last authenticated. If it is older, the end-user must log in again. | [optional] |
| **idTokenHint** | **String**| A previously issued ID token of the end-user. If the end-user is logged in as another subject, the request fails with &#x60;login_required&#x60;. | [optional] |
| **loginHint** | **String**| A hint about the end-user&#39;s login identifier, such as an email address. The login UI receives it in the login request&#39;s &#x60;oidc_context&#x60;.  URL-encoded in the query: &#x60;login_hint&#x3D;jane.doe%40example.com&#x60; | [optional] |
| **acrValues** | **String**| Space-delimited Authentication Context Class Reference values that the client requests, in order of preference. The login UI receives them in the login request&#39;s &#x60;oidc_context&#x60;. | [optional] |
| **uiLocales** | **String**| The end-user&#39;s preferred languages for the login and consent screens, as space-delimited BCP 47 language tags in order of preference. The login UI receives them in the login request&#39;s &#x60;oidc_context&#x60;.  URL-encoded in the query: &#x60;ui_locales&#x3D;de-DE%20en&#x60; | [optional] |
| **display** | **String**| How the login and consent screens are displayed: &#x60;page&#x60;, &#x60;popup&#x60;, &#x60;touch&#x60;, or &#x60;wap&#x60;. The login UI receives it in the login request&#39;s &#x60;oidc_context&#x60;. | [optional] |
| **request** | **String**| A request object (OpenID Connect Core 1.0, Section 6): a JWT whose claims are authorization request parameters. Its claims override the query parameters of the same name. It is used only if &#x60;scope&#x60; in the query contains &#x60;openid&#x60;, and the client must have &#x60;jwks&#x60; or &#x60;jwks_uri&#x60; set. It must be signed with the client&#39;s key using RS256, RS384, RS512, PS256, PS384, PS512, ES256, ES384, ES512, ML-DSA-44, ML-DSA-65, or ML-DSA-87, or the algorithm in the client&#39;s &#x60;request_object_signing_alg&#x60;. A build with the FIPS 140-3 Go Cryptographic Module v1.0.0 does not support ML-DSA. &#x60;none&#x60; is accepted for unsigned request objects. | [optional] |
| **requestUri** | **String**| The URL of a request object, which Ory fetches. It must be one of the client&#39;s &#x60;request_uris&#x60;, and it is used only if &#x60;scope&#x60; contains &#x60;openid&#x60;.  URL-encoded in the query: &#x60;request_uri&#x3D;https%3A%2F%2Fapp.example.com%2Foauth2%2Frequest.jwt&#x60; | [optional] |
| **identitySchema** | **String**| The ID of the identity schema to use on the login or registration screen. It is passed to the login UI. | [optional] |

### Return type

**String**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/html

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The authorization response as an HTML page that posts the result to the client&#39;s redirect URI. Hydra sends it for &#x60;response_mode&#x3D;form_post&#x60;, for both successful and failed authorization requests. |  -  |
| **302** | A redirect to the login, registration, consent, or error UI. The &#x60;Location&#x60; header contains the URL. |  * Location - The URL to redirect the browser to. <br>  |
| **303** | A redirect to the client&#39;s redirect URI with the authorization response or the error, for &#x60;response_mode&#x3D;query&#x60; or &#x60;response_mode&#x3D;fragment&#x60;. The &#x60;Location&#x60; header contains the URL. |  * Location - The URL to redirect the browser to. <br>  |

<a id="oAuth2DeviceFlow"></a>
# **oAuth2DeviceFlow**
> DeviceAuthorization oAuth2DeviceFlow(clientId, audience, clientAssertion, clientAssertionType, clientSecret, resource, scope)

OAuth 2.0 Device Authorization Endpoint

Starts the OAuth 2.0 device authorization grant (RFC 8628). The response contains a device code for the device and a user code for the end-user to enter at &#x60;verification_uri&#x60;. The device then polls the token endpoint with the &#x60;urn:ietf:params:oauth:grant-type:device_code&#x60; grant, at most once per &#x60;interval&#x60; seconds. Until the end-user has finished, the token endpoint returns &#x60;authorization_pending&#x60;. Use an OAuth 2.0 library instead of the Ory SDK to call this endpoint.

### Example
```java
// Import classes:
import sh.ory.ApiClient;
import sh.ory.ApiException;
import sh.ory.Configuration;
import sh.ory.auth.*;
import sh.ory.models.*;
import sh.ory.api.OAuth2Api;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://playground.projects.oryapis.com");
    
    // Configure HTTP basic authorization: basic
    HttpBasicAuth basic = (HttpBasicAuth) defaultClient.getAuthentication("basic");
    basic.setUsername("YOUR USERNAME");
    basic.setPassword("YOUR PASSWORD");

    OAuth2Api apiInstance = new OAuth2Api(defaultClient);
    String clientId = "clientId_example"; // String | The ID of the OAuth 2.0 client. Required for every client authentication method, including HTTP Basic, and it must match the authenticated client. The client must be allowed to use the `urn:ietf:params:oauth:grant-type:device_code` grant type.
    String audience = "audience_example"; // String | The audiences the client requests for the access token, space-delimited or as a repeated parameter. Each audience must match an entry in the client's `audience` list. A URL also matches an entry with the same scheme and host whose path is a prefix of its path.
    String clientAssertion = "clientAssertion_example"; // String | A JWT signed with the client's private key, for clients that authenticate with `private_key_jwt` (RFC 7523). Its `iss` and `sub` claims are the client ID, its `jti` claim is a unique value that can be used only once, and its `exp` claim is in the future. Its `aud` claim is the issuer URL as the only value. If strict client assertion validation is turned off, `aud` can also contain the token endpoint URL.
    String clientAssertionType = "clientAssertionType_example"; // String | The type of `client_assertion`, for clients that authenticate with `private_key_jwt`.
    String clientSecret = "clientSecret_example"; // String | The client secret, for clients that authenticate with `client_secret_post`.
    List<String> resource = Arrays.asList(); // List<String> | A repeated RFC 8707 resource indicator. When resource indicators are enabled, each value must be an absolute URI without a fragment that is listed in the client's audience.
    String scope = "scope_example"; // String | The space-delimited scopes the client requests. Each scope must be allowed for the client.
    try {
      DeviceAuthorization result = apiInstance.oAuth2DeviceFlow(clientId, audience, clientAssertion, clientAssertionType, clientSecret, resource, scope);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling OAuth2Api#oAuth2DeviceFlow");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **clientId** | **String**| The ID of the OAuth 2.0 client. Required for every client authentication method, including HTTP Basic, and it must match the authenticated client. The client must be allowed to use the &#x60;urn:ietf:params:oauth:grant-type:device_code&#x60; grant type. | |
| **audience** | **String**| The audiences the client requests for the access token, space-delimited or as a repeated parameter. Each audience must match an entry in the client&#39;s &#x60;audience&#x60; list. A URL also matches an entry with the same scheme and host whose path is a prefix of its path. | [optional] |
| **clientAssertion** | **String**| A JWT signed with the client&#39;s private key, for clients that authenticate with &#x60;private_key_jwt&#x60; (RFC 7523). Its &#x60;iss&#x60; and &#x60;sub&#x60; claims are the client ID, its &#x60;jti&#x60; claim is a unique value that can be used only once, and its &#x60;exp&#x60; claim is in the future. Its &#x60;aud&#x60; claim is the issuer URL as the only value. If strict client assertion validation is turned off, &#x60;aud&#x60; can also contain the token endpoint URL. | [optional] |
| **clientAssertionType** | **String**| The type of &#x60;client_assertion&#x60;, for clients that authenticate with &#x60;private_key_jwt&#x60;. | [optional] |
| **clientSecret** | **String**| The client secret, for clients that authenticate with &#x60;client_secret_post&#x60;. | [optional] |
| **resource** | [**List&lt;String&gt;**](String.md)| A repeated RFC 8707 resource indicator. When resource indicators are enabled, each value must be an absolute URI without a fragment that is listed in the client&#39;s audience. | [optional] |
| **scope** | **String**| The space-delimited scopes the client requests. Each scope must be allowed for the client. | [optional] |

### Return type

[**DeviceAuthorization**](DeviceAuthorization.md)

### Authorization

[basic](../README.md#basic)

### HTTP request headers

 - **Content-Type**: application/x-www-form-urlencoded
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OAuth2 Device Flow |  -  |
| **400** | The request is invalid. |  -  |
| **401** | The request is not authenticated, or its credentials are invalid. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

<a id="oauth2TokenExchange"></a>
# **oauth2TokenExchange**
> OAuth2TokenExchange oauth2TokenExchange(grantType, dpoP, assertion, audience, clientAssertion, clientAssertionType, clientId, clientSecret, code, codeVerifier, deviceCode, password, redirectUri, refreshToken, resource, scope, username)

The OAuth 2.0 Token Endpoint

Use an OAuth 2.0 and OpenID Connect library for your programming language instead of the Ory SDK to call this endpoint. You can find libraries at https://oauth.net/code/. The SDK includes this endpoint only for technical reasons.  The endpoint returns these errors:  &#x60;error&#x60; | Status | Cause | --- | --- | --- | &#x60;invalid_request&#x60; | 400 | A parameter is missing, invalid, or repeated, or &#x60;grant_type&#x60; is unknown. | &#x60;invalid_client&#x60; | 401 | Client authentication failed: the client is unknown, sent wrong credentials, or used an authentication method it is not registered for. | &#x60;invalid_grant&#x60; | 400 | The authorization code, refresh token, device code, or assertion is invalid, expired, revoked, already used, or was issued to another client, or &#x60;redirect_uri&#x60; does not match the authorization request. | &#x60;unauthorized_client&#x60; | 400 | The client is not registered for the grant type. | &#x60;invalid_scope&#x60; | 400 | The client is not allowed to request a scope in &#x60;scope&#x60;. | &#x60;invalid_target&#x60; | 400 | The client is not allowed to request a &#x60;resource&#x60;. | &#x60;authorization_pending&#x60; | 400 | The end-user has not finished the device authorization yet. Poll again after the polling interval. | &#x60;access_denied&#x60; | 403 | The end-user denied the device authorization, or the token webhook denied the request. | &#x60;scope_not_granted&#x60; | 403 | The &#x60;refresh_token&#x60; grant needs an authorization that includes the &#x60;offline_access&#x60; or &#x60;offline&#x60; scope. | &#x60;expired_token&#x60; | 400 | The device code expired. Start a new device authorization. | &#x60;server_error&#x60; | 500 | Ory could not handle the request. |

### Example
```java
// Import classes:
import sh.ory.ApiClient;
import sh.ory.ApiException;
import sh.ory.Configuration;
import sh.ory.auth.*;
import sh.ory.models.*;
import sh.ory.api.OAuth2Api;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://playground.projects.oryapis.com");
    
    // Configure HTTP basic authorization: basic
    HttpBasicAuth basic = (HttpBasicAuth) defaultClient.getAuthentication("basic");
    basic.setUsername("YOUR USERNAME");
    basic.setPassword("YOUR PASSWORD");

    OAuth2Api apiInstance = new OAuth2Api(defaultClient);
    String grantType = "grantType_example"; // String | The grant type: `authorization_code`, `refresh_token`, `client_credentials`, `urn:ietf:params:oauth:grant-type:jwt-bearer`, `urn:ietf:params:oauth:grant-type:device_code`, or `password` where the resource owner password credentials grant is available. The client must be allowed to use the grant type.
    String dpoP = "eyJ0eXAiOiJkcG9wK2p3dCIsImFsZyI6IkVT…"; // String | A DPoP proof JWT (RFC 9449) that binds the issued tokens to the client's key. When DPoP is enabled and the proof is valid, the response's `token_type` is `DPoP`.
    String assertion = "assertion_example"; // String | A JWT that a trusted issuer signed (RFC 7523). Required for the `urn:ietf:params:oauth:grant-type:jwt-bearer` grant.
    String audience = "audience_example"; // String | The audiences the client requests for the access token, space-delimited or as a repeated parameter, for the `client_credentials`, `urn:ietf:params:oauth:grant-type:jwt-bearer` and `password` grants. Each audience must match an entry in the client's `audience` list. A URL also matches an entry with the same scheme and host whose path is a prefix of its path. Tokens from the `password` grant get all of the client's audiences unless `resource` is set.
    String clientAssertion = "clientAssertion_example"; // String | A JWT signed with the client's private key, for clients that authenticate with `private_key_jwt` (RFC 7523). Its `iss` and `sub` claims are the client ID, its `jti` claim is a unique value that can be used only once, and its `exp` claim is in the future. Its `aud` claim is the issuer URL as the only value. If strict client assertion validation is turned off, `aud` can also contain the token endpoint URL.
    String clientAssertionType = "clientAssertionType_example"; // String | The type of `client_assertion`, for clients that authenticate with `private_key_jwt`.
    String clientId = "clientId_example"; // String | The ID of the OAuth 2.0 client. Required for public clients (`token_endpoint_auth_method` is `none`) and for clients that authenticate with `client_secret_post`. Clients that use `client_secret_basic` send it in the `Authorization` header instead.
    String clientSecret = "clientSecret_example"; // String | The client secret, for clients that authenticate with `client_secret_post`.
    String code = "code_example"; // String | The authorization code from the authorization response. Required for the `authorization_code` grant.
    String codeVerifier = "codeVerifier_example"; // String | The PKCE code verifier (RFC 7636): the secret from which the client derived the `code_challenge` of the authorization request. Required for the `authorization_code` grant when the authorization request contained a code challenge.
    String deviceCode = "deviceCode_example"; // String | The device code from the device authorization response. Required for the `urn:ietf:params:oauth:grant-type:device_code` grant.
    String password = "password_example"; // String | The resource owner's password. Required for the `password` grant.
    String redirectUri = "redirectUri_example"; // String | The redirect URI of the authorization request. Required for the `authorization_code` grant when the authorization request contained it, and must then be identical.
    String refreshToken = "refreshToken_example"; // String | The refresh token. Required for the `refresh_token` grant.
    List<String> resource = Arrays.asList(); // List<String> | A repeated RFC 8707 resource indicator. When resource indicators are enabled, each value must be an absolute URI without a fragment. The access token audience is narrowed to the exact authorized resource values. Invalid or unauthorized values return invalid_target.
    String scope = "scope_example"; // String | The space-delimited scopes the client requests, for the `client_credentials`, `urn:ietf:params:oauth:grant-type:jwt-bearer` and `password` grants. The other grants use the scopes that were granted before. With `client_credentials` and no `scope`, the client gets no scopes unless the server is configured to grant all allowed scopes by default.
    String username = "username_example"; // String | The resource owner's username. Required for the `password` grant.
    try {
      OAuth2TokenExchange result = apiInstance.oauth2TokenExchange(grantType, dpoP, assertion, audience, clientAssertion, clientAssertionType, clientId, clientSecret, code, codeVerifier, deviceCode, password, redirectUri, refreshToken, resource, scope, username);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling OAuth2Api#oauth2TokenExchange");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **grantType** | **String**| The grant type: &#x60;authorization_code&#x60;, &#x60;refresh_token&#x60;, &#x60;client_credentials&#x60;, &#x60;urn:ietf:params:oauth:grant-type:jwt-bearer&#x60;, &#x60;urn:ietf:params:oauth:grant-type:device_code&#x60;, or &#x60;password&#x60; where the resource owner password credentials grant is available. The client must be allowed to use the grant type. | |
| **dpoP** | **String**| A DPoP proof JWT (RFC 9449) that binds the issued tokens to the client&#39;s key. When DPoP is enabled and the proof is valid, the response&#39;s &#x60;token_type&#x60; is &#x60;DPoP&#x60;. | [optional] |
| **assertion** | **String**| A JWT that a trusted issuer signed (RFC 7523). Required for the &#x60;urn:ietf:params:oauth:grant-type:jwt-bearer&#x60; grant. | [optional] |
| **audience** | **String**| The audiences the client requests for the access token, space-delimited or as a repeated parameter, for the &#x60;client_credentials&#x60;, &#x60;urn:ietf:params:oauth:grant-type:jwt-bearer&#x60; and &#x60;password&#x60; grants. Each audience must match an entry in the client&#39;s &#x60;audience&#x60; list. A URL also matches an entry with the same scheme and host whose path is a prefix of its path. Tokens from the &#x60;password&#x60; grant get all of the client&#39;s audiences unless &#x60;resource&#x60; is set. | [optional] |
| **clientAssertion** | **String**| A JWT signed with the client&#39;s private key, for clients that authenticate with &#x60;private_key_jwt&#x60; (RFC 7523). Its &#x60;iss&#x60; and &#x60;sub&#x60; claims are the client ID, its &#x60;jti&#x60; claim is a unique value that can be used only once, and its &#x60;exp&#x60; claim is in the future. Its &#x60;aud&#x60; claim is the issuer URL as the only value. If strict client assertion validation is turned off, &#x60;aud&#x60; can also contain the token endpoint URL. | [optional] |
| **clientAssertionType** | **String**| The type of &#x60;client_assertion&#x60;, for clients that authenticate with &#x60;private_key_jwt&#x60;. | [optional] |
| **clientId** | **String**| The ID of the OAuth 2.0 client. Required for public clients (&#x60;token_endpoint_auth_method&#x60; is &#x60;none&#x60;) and for clients that authenticate with &#x60;client_secret_post&#x60;. Clients that use &#x60;client_secret_basic&#x60; send it in the &#x60;Authorization&#x60; header instead. | [optional] |
| **clientSecret** | **String**| The client secret, for clients that authenticate with &#x60;client_secret_post&#x60;. | [optional] |
| **code** | **String**| The authorization code from the authorization response. Required for the &#x60;authorization_code&#x60; grant. | [optional] |
| **codeVerifier** | **String**| The PKCE code verifier (RFC 7636): the secret from which the client derived the &#x60;code_challenge&#x60; of the authorization request. Required for the &#x60;authorization_code&#x60; grant when the authorization request contained a code challenge. | [optional] |
| **deviceCode** | **String**| The device code from the device authorization response. Required for the &#x60;urn:ietf:params:oauth:grant-type:device_code&#x60; grant. | [optional] |
| **password** | **String**| The resource owner&#39;s password. Required for the &#x60;password&#x60; grant. | [optional] |
| **redirectUri** | **String**| The redirect URI of the authorization request. Required for the &#x60;authorization_code&#x60; grant when the authorization request contained it, and must then be identical. | [optional] |
| **refreshToken** | **String**| The refresh token. Required for the &#x60;refresh_token&#x60; grant. | [optional] |
| **resource** | [**List&lt;String&gt;**](String.md)| A repeated RFC 8707 resource indicator. When resource indicators are enabled, each value must be an absolute URI without a fragment. The access token audience is narrowed to the exact authorized resource values. Invalid or unauthorized values return invalid_target. | [optional] |
| **scope** | **String**| The space-delimited scopes the client requests, for the &#x60;client_credentials&#x60;, &#x60;urn:ietf:params:oauth:grant-type:jwt-bearer&#x60; and &#x60;password&#x60; grants. The other grants use the scopes that were granted before. With &#x60;client_credentials&#x60; and no &#x60;scope&#x60;, the client gets no scopes unless the server is configured to grant all allowed scopes by default. | [optional] |
| **username** | **String**| The resource owner&#39;s username. Required for the &#x60;password&#x60; grant. | [optional] |

### Return type

[**OAuth2TokenExchange**](OAuth2TokenExchange.md)

### Authorization

[basic](../README.md#basic)

### HTTP request headers

 - **Content-Type**: application/x-www-form-urlencoded
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The response of the OAuth 2.0 token endpoint. |  -  |
| **400** | The request is invalid, or the grant cannot be used. |  -  |
| **401** | Client authentication failed. |  -  |
| **403** | The end-user or the token webhook denied the request, or the authorization does not allow a refresh. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

<a id="patchOAuth2Client"></a>
# **patchOAuth2Client**
> OAuth2Client patchOAuth2Client(id, jsonPatch, clientId)

Patch OAuth 2.0 Client

Patch an existing OAuth 2.0 Client using JSON Patch. Ory supports the operations &#x60;add&#x60;, &#x60;remove&#x60;, and &#x60;replace&#x60;; other operations fail with &#x60;400&#x60;. If you update &#x60;client_secret&#x60;, the secret will be updated and returned via the API. This is the only time you will be able to retrieve the client secret. Passing a new &#x60;client_secret&#x60; will clear all rotated secrets.  To perform a seamless client secret rotation, use the &#x60;rotateOAuth2ClientSecret&#x60; endpoint instead.  Updating a client with this endpoint invalidates its registration access token for OpenID Connect Dynamic Client Registration.

### Example
```java
// Import classes:
import sh.ory.ApiClient;
import sh.ory.ApiException;
import sh.ory.Configuration;
import sh.ory.auth.*;
import sh.ory.models.*;
import sh.ory.api.OAuth2Api;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://playground.projects.oryapis.com");
    
    // Configure HTTP bearer authorization: oryAccessToken
    HttpBearerAuth oryAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("oryAccessToken");
    oryAccessToken.setBearerToken("BEARER TOKEN");

    OAuth2Api apiInstance = new OAuth2Api(defaultClient);
    String id = "f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c"; // String | The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to `-` and send the ID in the `client_id` query parameter.
    List<JsonPatch> jsonPatch = Arrays.asList(); // List<JsonPatch> | OAuth 2.0 Client JSON Patch Body
    String clientId = "https://app.example.com/oauth2/client-metadata.json"; // String | The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the `id` path parameter to `-` and send the client ID in this parameter. If you set `id` to another value, both must name the same client, or the request fails with `400`. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: `client_id=https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json`
    try {
      OAuth2Client result = apiInstance.patchOAuth2Client(id, jsonPatch, clientId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling OAuth2Api#patchOAuth2Client");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | **String**| The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to &#x60;-&#x60; and send the ID in the &#x60;client_id&#x60; query parameter. | |
| **jsonPatch** | [**List&lt;JsonPatch&gt;**](JsonPatch.md)| OAuth 2.0 Client JSON Patch Body | |
| **clientId** | **String**| The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the &#x60;id&#x60; path parameter to &#x60;-&#x60; and send the client ID in this parameter. If you set &#x60;id&#x60; to another value, both must name the same client, or the request fails with &#x60;400&#x60;. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: &#x60;client_id&#x3D;https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json&#x60; | [optional] |

### Return type

[**OAuth2Client**](OAuth2Client.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OAuth 2.0 Client |  -  |
| **400** | The request is invalid. |  -  |
| **404** | The requested resource does not exist. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

<a id="performOAuth2DeviceVerificationFlow"></a>
# **performOAuth2DeviceVerificationFlow**
> performOAuth2DeviceVerificationFlow(userCode, clientId, deviceVerifier, loginVerifier, consentVerifier)

OAuth 2.0 Device Verification Endpoint

This is the device user verification endpoint. The user is redirected here when trying to log in using the device flow.  Without verifiers, the endpoint redirects to the device verification UI with a &#x60;device_challenge&#x60;. After each step of the flow (user code, login, consent), the UI&#39;s accept call returns a URL back to this endpoint with the matching verifier, until the device code is authorized. When the flow completes, the endpoint redirects to the device success page. Errors redirect the end-user to the error UI with &#x60;error&#x60; and &#x60;error_description&#x60; query parameters. The end-user&#39;s browser opens this endpoint, so don&#39;t call it through the Ory SDK.

### Example
```java
// Import classes:
import sh.ory.ApiClient;
import sh.ory.ApiException;
import sh.ory.Configuration;
import sh.ory.models.*;
import sh.ory.api.OAuth2Api;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://playground.projects.oryapis.com");

    OAuth2Api apiInstance = new OAuth2Api(defaultClient);
    String userCode = "kT7pGx3M"; // String | The user code that the device shows. The device verification UI receives it with the device challenge and can prefill its form with it.
    String clientId = "f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c"; // String | The ID of the OAuth 2.0 client. Ory adds it to the URL together with the verifiers.
    String deviceVerifier = "TZqU1_a2ESdf_lPxnfBsm6JgD-ZuJIquRSTALjpX3d8Hu9RX9i8Go7PH_4ruexsH"; // String | The device verifier. Ory adds it to the URL when the device verification UI accepts the user code. Do not set it yourself.
    String loginVerifier = "cgHj8xdOHXgeSc6atcg-5MPJ6tT2zalHKXX5sfXVcB5JLVmjVPDfekohIdzG8tIc"; // String | The login verifier. Ory adds it to the URL when the login UI accepts the login request. Do not set it yourself.
    String consentVerifier = "em2O8vQESLEXFJYfzqpMcFdQ0kebeCKh4K-S65oXAjDMfJQMRKZvLXhBwJTdjphD"; // String | The consent verifier. Ory adds it to the URL when the consent UI accepts the consent request. Do not set it yourself.
    try {
      apiInstance.performOAuth2DeviceVerificationFlow(userCode, clientId, deviceVerifier, loginVerifier, consentVerifier);
    } catch (ApiException e) {
      System.err.println("Exception when calling OAuth2Api#performOAuth2DeviceVerificationFlow");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **userCode** | **String**| The user code that the device shows. The device verification UI receives it with the device challenge and can prefill its form with it. | [optional] |
| **clientId** | **String**| The ID of the OAuth 2.0 client. Ory adds it to the URL together with the verifiers. | [optional] |
| **deviceVerifier** | **String**| The device verifier. Ory adds it to the URL when the device verification UI accepts the user code. Do not set it yourself. | [optional] |
| **loginVerifier** | **String**| The login verifier. Ory adds it to the URL when the login UI accepts the login request. Do not set it yourself. | [optional] |
| **consentVerifier** | **String**| The consent verifier. Ory adds it to the URL when the consent UI accepts the consent request. Do not set it yourself. | [optional] |

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **302** | A redirect to the device verification UI, the login or consent UI, the device success page, or the error UI. The &#x60;Location&#x60; header contains the URL. |  * Location - The URL to redirect the browser to. <br>  |

<a id="rejectOAuth2ConsentRequest"></a>
# **rejectOAuth2ConsentRequest**
> OAuth2RedirectTo rejectOAuth2ConsentRequest(consentChallenge, rejectOAuth2Request)

Reject OAuth 2.0 Consent Request

After the end-user logged in, Ory redirects the browser to your consent UI with a &#x60;consent_challenge&#x60; query parameter. The consent UI uses the challenge to fetch the consent request, asks the end-user whether the OAuth 2.0 client that started the flow may access resources on their behalf, and then accepts or rejects the request.  A consent challenge is valid until &#x60;ttl.login_consent_request&#x60; (30 minutes by default) after the authorization request started. An expired challenge returns &#x60;401&#x60; with the error &#x60;request_unauthorized&#x60;, and an unknown challenge returns &#x60;404&#x60;.  This endpoint tells Ory that the end-user did not authorize the OAuth 2.0 client, with the reason in the request body. Send at least an empty JSON object. The response contains the URL to redirect the browser to; Ory then returns the error to the OAuth 2.0 client.  In Ory Network, the Ory Account Experience is the default consent UI.

### Example
```java
// Import classes:
import sh.ory.ApiClient;
import sh.ory.ApiException;
import sh.ory.Configuration;
import sh.ory.auth.*;
import sh.ory.models.*;
import sh.ory.api.OAuth2Api;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://playground.projects.oryapis.com");
    
    // Configure HTTP bearer authorization: oryAccessToken
    HttpBearerAuth oryAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("oryAccessToken");
    oryAccessToken.setBearerToken("BEARER TOKEN");

    OAuth2Api apiInstance = new OAuth2Api(defaultClient);
    String consentChallenge = "Yiou_TZPgW3E8p3aL7zNJWM3AOCGkqL5IOETK9cUYuLArlTFuXnrjCeud7Zo38p-"; // String | OAuth 2.0 Consent Request Challenge
    RejectOAuth2Request rejectOAuth2Request = new RejectOAuth2Request(); // RejectOAuth2Request | 
    try {
      OAuth2RedirectTo result = apiInstance.rejectOAuth2ConsentRequest(consentChallenge, rejectOAuth2Request);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling OAuth2Api#rejectOAuth2ConsentRequest");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **consentChallenge** | **String**| OAuth 2.0 Consent Request Challenge | |
| **rejectOAuth2Request** | [**RejectOAuth2Request**](RejectOAuth2Request.md)|  | [optional] |

### Return type

[**OAuth2RedirectTo**](OAuth2RedirectTo.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OAuth 2.0 Redirect Browser To |  -  |
| **400** | The request is invalid. |  -  |
| **401** | The request is not authenticated, or its credentials are invalid. |  -  |
| **404** | The requested resource does not exist. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

<a id="rejectOAuth2LoginRequest"></a>
# **rejectOAuth2LoginRequest**
> OAuth2RedirectTo rejectOAuth2LoginRequest(loginChallenge, rejectOAuth2Request)

Reject OAuth 2.0 Login Request

When an authorization code, hybrid, implicit, or device flow starts, Ory redirects the end-user&#39;s browser to your login UI with a &#x60;login_challenge&#x60; query parameter. The login UI uses the challenge to fetch the login request, authenticates the end-user, and then accepts or rejects the request.  A login challenge is valid until &#x60;ttl.login_consent_request&#x60; (30 minutes by default) after the authorization request started. An expired challenge returns &#x60;401&#x60; with the error &#x60;request_unauthorized&#x60;, and an unknown challenge returns &#x60;404&#x60;.  This endpoint tells Ory that the end-user did not authenticate, with the reason in the request body. Send at least an empty JSON object. The response contains the URL to redirect the browser to; Ory then returns the error to the OAuth 2.0 client.

### Example
```java
// Import classes:
import sh.ory.ApiClient;
import sh.ory.ApiException;
import sh.ory.Configuration;
import sh.ory.auth.*;
import sh.ory.models.*;
import sh.ory.api.OAuth2Api;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://playground.projects.oryapis.com");
    
    // Configure HTTP bearer authorization: oryAccessToken
    HttpBearerAuth oryAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("oryAccessToken");
    oryAccessToken.setBearerToken("BEARER TOKEN");

    OAuth2Api apiInstance = new OAuth2Api(defaultClient);
    String loginChallenge = "GvF-I-LLmN7vHXkbvI29eI4gPsLSA2YC8ODmBOTJ9Wmqdw2moMTC_1DCPZWvdAl0"; // String | OAuth 2.0 Login Request Challenge
    RejectOAuth2Request rejectOAuth2Request = new RejectOAuth2Request(); // RejectOAuth2Request | 
    try {
      OAuth2RedirectTo result = apiInstance.rejectOAuth2LoginRequest(loginChallenge, rejectOAuth2Request);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling OAuth2Api#rejectOAuth2LoginRequest");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **loginChallenge** | **String**| OAuth 2.0 Login Request Challenge | |
| **rejectOAuth2Request** | [**RejectOAuth2Request**](RejectOAuth2Request.md)|  | [optional] |

### Return type

[**OAuth2RedirectTo**](OAuth2RedirectTo.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OAuth 2.0 Redirect Browser To |  -  |
| **400** | The request is invalid. |  -  |
| **401** | The request is not authenticated, or its credentials are invalid. |  -  |
| **404** | The requested resource does not exist. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

<a id="rejectOAuth2LogoutRequest"></a>
# **rejectOAuth2LogoutRequest**
> rejectOAuth2LogoutRequest(logoutChallenge)

Reject OAuth 2.0 Session Logout Request

Tells Ory that the end-user did not confirm the logout. Ory doesn&#39;t change any session. No request body is required, and the response is empty: your logout UI decides where to send the end-user next.

### Example
```java
// Import classes:
import sh.ory.ApiClient;
import sh.ory.ApiException;
import sh.ory.Configuration;
import sh.ory.auth.*;
import sh.ory.models.*;
import sh.ory.api.OAuth2Api;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://playground.projects.oryapis.com");
    
    // Configure HTTP bearer authorization: oryAccessToken
    HttpBearerAuth oryAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("oryAccessToken");
    oryAccessToken.setBearerToken("BEARER TOKEN");

    OAuth2Api apiInstance = new OAuth2Api(defaultClient);
    String logoutChallenge = "KHlGmYy1En25m1UTuYwwdtIRFq8gHXcdxGDDH79POY220qMiZekUi_IvwVzl8pzK"; // String | OAuth 2.0 Logout Request Challenge
    try {
      apiInstance.rejectOAuth2LogoutRequest(logoutChallenge);
    } catch (ApiException e) {
      System.err.println("Exception when calling OAuth2Api#rejectOAuth2LogoutRequest");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **logoutChallenge** | **String**| OAuth 2.0 Logout Request Challenge | |

### Return type

null (empty response body)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | The request succeeded. The response has no body. |  -  |
| **401** | The request is not authenticated, or its credentials are invalid. |  -  |
| **404** | The requested resource does not exist. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

<a id="revokeOAuth2ConsentSessions"></a>
# **revokeOAuth2ConsentSessions**
> revokeOAuth2ConsentSessions(subject, client, consentRequestId, all)

Revoke OAuth 2.0 Consent Sessions of a Subject

This endpoint revokes consent sessions and everything issued under them: access tokens, refresh tokens, unused authorization codes, and pending device codes. The end-user must grant consent again on the next authorization request. Login sessions stay valid, and no logout notifications are sent.  Send one of these combinations of query parameters:  - &#x60;consent_request_id&#x60;, without &#x60;subject&#x60; and &#x60;client&#x60;, to revoke one consent session. - &#x60;subject&#x60; and &#x60;client&#x60; to revoke the consent sessions of a subject with one OAuth 2.0 Client. - &#x60;subject&#x60; and &#x60;all&#x3D;true&#x60; to revoke all consent sessions of a subject.  Other combinations return &#x60;400&#x60;. The endpoint returns &#x60;204&#x60; even if nothing matched. When you revoke by &#x60;subject&#x60;, Ory also revokes tokens from grants that don&#39;t use consent: with &#x60;client&#x60;, the subject&#39;s tokens for that client, and with &#x60;all&#x3D;true&#x60;, all of the subject&#39;s tokens.

### Example
```java
// Import classes:
import sh.ory.ApiClient;
import sh.ory.ApiException;
import sh.ory.Configuration;
import sh.ory.auth.*;
import sh.ory.models.*;
import sh.ory.api.OAuth2Api;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://playground.projects.oryapis.com");
    
    // Configure HTTP bearer authorization: oryAccessToken
    HttpBearerAuth oryAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("oryAccessToken");
    oryAccessToken.setBearerToken("BEARER TOKEN");

    OAuth2Api apiInstance = new OAuth2Api(defaultClient);
    String subject = "d7ef54b1-ec15-46e6-bccb-524b82c035e6"; // String | The subject whose consent sessions should be deleted.
    String client = "f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c"; // String | If set, deletes only those consent sessions that have been granted to the specified OAuth 2.0 Client ID.
    String consentRequestId = "7c1e5a3f9b2d4c6e8a0f1b3d5e7c9a2b"; // String | If set, revoke all token chains derived from this particular consent request ID.
    Boolean all = true; // Boolean | If set to `true` deletes all consent sessions by the Subject that have been granted.
    try {
      apiInstance.revokeOAuth2ConsentSessions(subject, client, consentRequestId, all);
    } catch (ApiException e) {
      System.err.println("Exception when calling OAuth2Api#revokeOAuth2ConsentSessions");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **subject** | **String**| The subject whose consent sessions should be deleted. | [optional] |
| **client** | **String**| If set, deletes only those consent sessions that have been granted to the specified OAuth 2.0 Client ID. | [optional] |
| **consentRequestId** | **String**| If set, revoke all token chains derived from this particular consent request ID. | [optional] |
| **all** | **Boolean**| If set to &#x60;true&#x60; deletes all consent sessions by the Subject that have been granted. | [optional] |

### Return type

null (empty response body)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | The request succeeded. The response has no body. |  -  |
| **400** | The request is invalid. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

<a id="revokeOAuth2LoginSessions"></a>
# **revokeOAuth2LoginSessions**
> revokeOAuth2LoginSessions(subject, sid)

Revoke OAuth 2.0 Login Sessions by Subject or Session ID

This endpoint revokes login sessions, so the end-user must log in again on the next authorization request. It does not revoke any tokens.  Send &#x60;subject&#x60; to revoke all login sessions of that subject. No OpenID Connect front-channel or back-channel logout is performed in this case.  Alternatively, send &#x60;sid&#x60; to revoke one login session. If the session is remembered and not expired, Ory deletes it, sends OpenID Connect back-channel logout requests to the clients that took part in the session and have a &#x60;backchannel_logout_uri&#x60;, and ends the identity provider session that was set as &#x60;identity_provider_session_id&#x60; when the login request was accepted. Otherwise, the call does nothing. If you send both parameters, Ory uses &#x60;sid&#x60;.

### Example
```java
// Import classes:
import sh.ory.ApiClient;
import sh.ory.ApiException;
import sh.ory.Configuration;
import sh.ory.auth.*;
import sh.ory.models.*;
import sh.ory.api.OAuth2Api;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://playground.projects.oryapis.com");
    
    // Configure HTTP bearer authorization: oryAccessToken
    HttpBearerAuth oryAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("oryAccessToken");
    oryAccessToken.setBearerToken("BEARER TOKEN");

    OAuth2Api apiInstance = new OAuth2Api(defaultClient);
    String subject = "d7ef54b1-ec15-46e6-bccb-524b82c035e6"; // String | The subject to revoke authentication sessions for.
    String sid = "3f1b5d7e-9a2c-4b6d-8e0f-1a3c5e7b9d2f"; // String | The login session to revoke.
    try {
      apiInstance.revokeOAuth2LoginSessions(subject, sid);
    } catch (ApiException e) {
      System.err.println("Exception when calling OAuth2Api#revokeOAuth2LoginSessions");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **subject** | **String**| The subject to revoke authentication sessions for. | [optional] |
| **sid** | **String**| The login session to revoke. | [optional] |

### Return type

null (empty response body)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | The request succeeded. The response has no body. |  -  |
| **400** | The request is invalid. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

<a id="revokeOAuth2Token"></a>
# **revokeOAuth2Token**
> revokeOAuth2Token(token, clientAssertion, clientAssertionType, clientId, clientSecret, tokenTypeHint)

Revoke OAuth 2.0 Access or Refresh Token

Revokes an access or refresh token. Revoking either token also revokes all other access and refresh tokens issued for the same authorization, including tokens issued by refreshing it. Only the client that the token was issued to can revoke it. The endpoint returns status 200 if the token is unknown, already revoked, or was issued to another client, as RFC 7009 requires. A JWT access token remains valid for resource servers that verify it without introspection until it expires.  If the endpoint returns status 503, the token may still be active. Retry the request later.  Use an OAuth 2.0 library for your programming language instead of the Ory SDK to call this endpoint. You can find libraries at https://oauth.net/code/.

### Example
```java
// Import classes:
import sh.ory.ApiClient;
import sh.ory.ApiException;
import sh.ory.Configuration;
import sh.ory.auth.*;
import sh.ory.models.*;
import sh.ory.api.OAuth2Api;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://playground.projects.oryapis.com");
    
    // Configure HTTP basic authorization: basic
    HttpBasicAuth basic = (HttpBasicAuth) defaultClient.getAuthentication("basic");
    basic.setUsername("YOUR USERNAME");
    basic.setPassword("YOUR PASSWORD");

    OAuth2Api apiInstance = new OAuth2Api(defaultClient);
    String token = "token_example"; // String | The access or refresh token to revoke.
    String clientAssertion = "clientAssertion_example"; // String | A JWT signed with the client's private key, for clients that authenticate with `private_key_jwt` (RFC 7523). Its `iss` and `sub` claims are the client ID, its `jti` claim is a unique value that can be used only once, and its `exp` claim is in the future. Its `aud` claim is the issuer URL as the only value. If strict client assertion validation is turned off, `aud` can also contain the token endpoint URL.
    String clientAssertionType = "clientAssertionType_example"; // String | The type of `client_assertion`, for clients that authenticate with `private_key_jwt`.
    String clientId = "clientId_example"; // String | The ID of the OAuth 2.0 client. Required for public clients (`token_endpoint_auth_method` is `none`) and for clients that authenticate with `client_secret_post`. Clients that use `client_secret_basic` send it in the `Authorization` header instead.
    String clientSecret = "clientSecret_example"; // String | The client secret, for clients that authenticate with `client_secret_post`.
    String tokenTypeHint = "tokenTypeHint_example"; // String | The type of the token, `access_token` or `refresh_token`. The server uses it to look up the token faster and still revokes a token of the other type.
    try {
      apiInstance.revokeOAuth2Token(token, clientAssertion, clientAssertionType, clientId, clientSecret, tokenTypeHint);
    } catch (ApiException e) {
      System.err.println("Exception when calling OAuth2Api#revokeOAuth2Token");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **token** | **String**| The access or refresh token to revoke. | |
| **clientAssertion** | **String**| A JWT signed with the client&#39;s private key, for clients that authenticate with &#x60;private_key_jwt&#x60; (RFC 7523). Its &#x60;iss&#x60; and &#x60;sub&#x60; claims are the client ID, its &#x60;jti&#x60; claim is a unique value that can be used only once, and its &#x60;exp&#x60; claim is in the future. Its &#x60;aud&#x60; claim is the issuer URL as the only value. If strict client assertion validation is turned off, &#x60;aud&#x60; can also contain the token endpoint URL. | [optional] |
| **clientAssertionType** | **String**| The type of &#x60;client_assertion&#x60;, for clients that authenticate with &#x60;private_key_jwt&#x60;. | [optional] |
| **clientId** | **String**| The ID of the OAuth 2.0 client. Required for public clients (&#x60;token_endpoint_auth_method&#x60; is &#x60;none&#x60;) and for clients that authenticate with &#x60;client_secret_post&#x60;. Clients that use &#x60;client_secret_basic&#x60; send it in the &#x60;Authorization&#x60; header instead. | [optional] |
| **clientSecret** | **String**| The client secret, for clients that authenticate with &#x60;client_secret_post&#x60;. | [optional] |
| **tokenTypeHint** | **String**| The type of the token, &#x60;access_token&#x60; or &#x60;refresh_token&#x60;. The server uses it to look up the token faster and still revokes a token of the other type. | [optional] |

### Return type

null (empty response body)

### Authorization

[basic](../README.md#basic)

### HTTP request headers

 - **Content-Type**: application/x-www-form-urlencoded
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The request succeeded. The response has no body. |  -  |
| **400** | The request is invalid. |  -  |
| **401** | The request is not authenticated, or its credentials are invalid. |  -  |
| **503** | The server is temporarily unable to handle the request. Retry it later. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

<a id="rotateOAuth2ClientSecret"></a>
# **rotateOAuth2ClientSecret**
> OAuth2Client rotateOAuth2ClientSecret(id, clientId, rotateOAuth2ClientSecretBody)

Rotate OAuth 2.0 Client Secret

Rotates an OAuth 2.0 client&#39;s secrets. The old secret will remain valid for authentication, allowing for zero-downtime secret rotations. A new secret will be generated and returned in the response.  Up to five rotated secrets are retained. Use the &#x60;deleteRotatedOAuth2ClientSecrets&#x60; endpoint to remove old rotated secrets when they are no longer needed.  Supply &#x60;client_secret&#x60; in the request body to rotate to a specific value instead of a generated one. The request body is optional.  Only clients that use the &#x60;client_secret_basic&#x60; or &#x60;client_secret_post&#x60; authentication method can rotate their secret; for other clients, the request fails with &#x60;400&#x60;.

### Example
```java
// Import classes:
import sh.ory.ApiClient;
import sh.ory.ApiException;
import sh.ory.Configuration;
import sh.ory.auth.*;
import sh.ory.models.*;
import sh.ory.api.OAuth2Api;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://playground.projects.oryapis.com");
    
    // Configure HTTP bearer authorization: oryAccessToken
    HttpBearerAuth oryAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("oryAccessToken");
    oryAccessToken.setBearerToken("BEARER TOKEN");

    OAuth2Api apiInstance = new OAuth2Api(defaultClient);
    String id = "f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c"; // String | The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to `-` and send the ID in the `client_id` query parameter.
    String clientId = "https://app.example.com/oauth2/client-metadata.json"; // String | The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the `id` path parameter to `-` and send the client ID in this parameter. If you set `id` to another value, both must name the same client, or the request fails with `400`. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: `client_id=https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json`
    RotateOAuth2ClientSecretBody rotateOAuth2ClientSecretBody = new RotateOAuth2ClientSecretBody(); // RotateOAuth2ClientSecretBody | 
    try {
      OAuth2Client result = apiInstance.rotateOAuth2ClientSecret(id, clientId, rotateOAuth2ClientSecretBody);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling OAuth2Api#rotateOAuth2ClientSecret");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | **String**| The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to &#x60;-&#x60; and send the ID in the &#x60;client_id&#x60; query parameter. | |
| **clientId** | **String**| The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the &#x60;id&#x60; path parameter to &#x60;-&#x60; and send the client ID in this parameter. If you set &#x60;id&#x60; to another value, both must name the same client, or the request fails with &#x60;400&#x60;. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: &#x60;client_id&#x3D;https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json&#x60; | [optional] |
| **rotateOAuth2ClientSecretBody** | [**RotateOAuth2ClientSecretBody**](RotateOAuth2ClientSecretBody.md)|  | [optional] |

### Return type

[**OAuth2Client**](OAuth2Client.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OAuth 2.0 Client |  -  |
| **400** | The request is invalid. |  -  |
| **404** | The requested resource does not exist. |  -  |
| **409** | The request conflicts with an existing resource. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

<a id="setOAuth2Client"></a>
# **setOAuth2Client**
> OAuth2Client setOAuth2Client(id, oauth2Client, clientId)

Set OAuth 2.0 Client

Replaces an existing OAuth 2.0 Client with the payload you send. If you pass &#x60;client_secret&#x60; the secret is used, otherwise the existing secret is used. Rotated secrets will be cleared if you pass a new &#x60;client_secret&#x60;.  If set, the secret is echoed in the response. It is not possible to retrieve it later on.  To perform a seamless client secret rotation, use the &#x60;rotateOAuth2ClientSecret&#x60; endpoint instead.  Updating a client with this endpoint invalidates its registration access token for OpenID Connect Dynamic Client Registration.

### Example
```java
// Import classes:
import sh.ory.ApiClient;
import sh.ory.ApiException;
import sh.ory.Configuration;
import sh.ory.auth.*;
import sh.ory.models.*;
import sh.ory.api.OAuth2Api;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://playground.projects.oryapis.com");
    
    // Configure HTTP bearer authorization: oryAccessToken
    HttpBearerAuth oryAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("oryAccessToken");
    oryAccessToken.setBearerToken("BEARER TOKEN");

    OAuth2Api apiInstance = new OAuth2Api(defaultClient);
    String id = "f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c"; // String | The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to `-` and send the ID in the `client_id` query parameter.
    OAuth2Client oauth2Client = new OAuth2Client(); // OAuth2Client | OAuth 2.0 Client Request Body
    String clientId = "https://app.example.com/oauth2/client-metadata.json"; // String | The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the `id` path parameter to `-` and send the client ID in this parameter. If you set `id` to another value, both must name the same client, or the request fails with `400`. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: `client_id=https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json`
    try {
      OAuth2Client result = apiInstance.setOAuth2Client(id, oauth2Client, clientId);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling OAuth2Api#setOAuth2Client");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | **String**| The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to &#x60;-&#x60; and send the ID in the &#x60;client_id&#x60; query parameter. | |
| **oauth2Client** | [**OAuth2Client**](OAuth2Client.md)| OAuth 2.0 Client Request Body | |
| **clientId** | **String**| The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the &#x60;id&#x60; path parameter to &#x60;-&#x60; and send the client ID in this parameter. If you set &#x60;id&#x60; to another value, both must name the same client, or the request fails with &#x60;400&#x60;. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: &#x60;client_id&#x3D;https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json&#x60; | [optional] |

### Return type

[**OAuth2Client**](OAuth2Client.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OAuth 2.0 Client |  -  |
| **400** | The request is invalid. |  -  |
| **404** | The requested resource does not exist. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

<a id="setOAuth2ClientLifespans"></a>
# **setOAuth2ClientLifespans**
> OAuth2Client setOAuth2ClientLifespans(id, clientId, oauth2ClientTokenLifespans)

Set OAuth 2.0 Client Token Lifespans

Replaces the token lifespans of an OAuth 2.0 client. Lifespans you omit or set to &#x60;null&#x60; use the server-wide lifespan. Other client fields don&#39;t change. Send at least an empty JSON object.

### Example
```java
// Import classes:
import sh.ory.ApiClient;
import sh.ory.ApiException;
import sh.ory.Configuration;
import sh.ory.auth.*;
import sh.ory.models.*;
import sh.ory.api.OAuth2Api;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://playground.projects.oryapis.com");
    
    // Configure HTTP bearer authorization: oryAccessToken
    HttpBearerAuth oryAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("oryAccessToken");
    oryAccessToken.setBearerToken("BEARER TOKEN");

    OAuth2Api apiInstance = new OAuth2Api(defaultClient);
    String id = "f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c"; // String | The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to `-` and send the ID in the `client_id` query parameter.
    String clientId = "https://app.example.com/oauth2/client-metadata.json"; // String | The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the `id` path parameter to `-` and send the client ID in this parameter. If you set `id` to another value, both must name the same client, or the request fails with `400`. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: `client_id=https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json`
    OAuth2ClientTokenLifespans oauth2ClientTokenLifespans = new OAuth2ClientTokenLifespans(); // OAuth2ClientTokenLifespans | 
    try {
      OAuth2Client result = apiInstance.setOAuth2ClientLifespans(id, clientId, oauth2ClientTokenLifespans);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling OAuth2Api#setOAuth2ClientLifespans");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | **String**| The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to &#x60;-&#x60; and send the ID in the &#x60;client_id&#x60; query parameter. | |
| **clientId** | **String**| The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the &#x60;id&#x60; path parameter to &#x60;-&#x60; and send the client ID in this parameter. If you set &#x60;id&#x60; to another value, both must name the same client, or the request fails with &#x60;400&#x60;. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: &#x60;client_id&#x3D;https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json&#x60; | [optional] |
| **oauth2ClientTokenLifespans** | [**OAuth2ClientTokenLifespans**](OAuth2ClientTokenLifespans.md)|  | [optional] |

### Return type

[**OAuth2Client**](OAuth2Client.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OAuth 2.0 Client |  -  |
| **400** | The request is invalid. |  -  |
| **404** | The requested resource does not exist. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

<a id="trustOAuth2JwtGrantIssuer"></a>
# **trustOAuth2JwtGrantIssuer**
> TrustedOAuth2JwtGrantIssuer trustOAuth2JwtGrantIssuer(trustOAuth2JwtGrantIssuer)

Trust OAuth2 JWT Bearer Grant Type Issuer

Use this endpoint to trust a JWT issuer for the JSON Web Token (JWT) Profile for OAuth 2.0 Authorization Grants ([RFC 7523](https://datatracker.ietf.org/doc/html/rfc7523)). A client can then exchange a JWT assertion that this issuer signed for an access token, using the grant type &#x60;urn:ietf:params:oauth:grant-type:jwt-bearer&#x60;.  Set either &#x60;subject&#x60; or &#x60;allow_any_subject&#x60;, but not both. The public key in &#x60;jwk&#x60; must have a &#x60;kid&#x60;. Ory stores it in the JSON Web Key Set named after &#x60;issuer&#x60;. A trust relationship for the same &#x60;issuer&#x60;, &#x60;subject&#x60;, and key ID can exist only once; a second one fails with &#x60;409&#x60;.

### Example
```java
// Import classes:
import sh.ory.ApiClient;
import sh.ory.ApiException;
import sh.ory.Configuration;
import sh.ory.auth.*;
import sh.ory.models.*;
import sh.ory.api.OAuth2Api;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://playground.projects.oryapis.com");
    
    // Configure HTTP bearer authorization: oryAccessToken
    HttpBearerAuth oryAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("oryAccessToken");
    oryAccessToken.setBearerToken("BEARER TOKEN");

    OAuth2Api apiInstance = new OAuth2Api(defaultClient);
    TrustOAuth2JwtGrantIssuer trustOAuth2JwtGrantIssuer = new TrustOAuth2JwtGrantIssuer(); // TrustOAuth2JwtGrantIssuer | 
    try {
      TrustedOAuth2JwtGrantIssuer result = apiInstance.trustOAuth2JwtGrantIssuer(trustOAuth2JwtGrantIssuer);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling OAuth2Api#trustOAuth2JwtGrantIssuer");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **trustOAuth2JwtGrantIssuer** | [**TrustOAuth2JwtGrantIssuer**](TrustOAuth2JwtGrantIssuer.md)|  | [optional] |

### Return type

[**TrustedOAuth2JwtGrantIssuer**](TrustedOAuth2JwtGrantIssuer.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | OAuth2 JWT Bearer Grant Type Issuer Trust Relationship |  -  |
| **400** | The request is invalid. |  -  |
| **409** | The request conflicts with an existing resource. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

