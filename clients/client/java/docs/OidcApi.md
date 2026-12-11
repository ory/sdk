# OidcApi

All URIs are relative to *https://playground.projects.oryapis.com*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**createOidcDynamicClient**](OidcApi.md#createOidcDynamicClient) | **POST** /oauth2/register | Register OAuth 2.0 Client using OpenID Connect Dynamic Client Registration |
| [**createVerifiableCredential**](OidcApi.md#createVerifiableCredential) | **POST** /credentials | Issues a Verifiable Credential |
| [**deleteOidcDynamicClient**](OidcApi.md#deleteOidcDynamicClient) | **DELETE** /oauth2/register/{id} | Delete OAuth 2.0 Client using OpenID Connect Dynamic Client Registration |
| [**discoverOidcConfiguration**](OidcApi.md#discoverOidcConfiguration) | **GET** /.well-known/openid-configuration | OpenID Connect Discovery |
| [**getOidcDynamicClient**](OidcApi.md#getOidcDynamicClient) | **GET** /oauth2/register/{id} | Get OAuth 2.0 Client using OpenID Connect Dynamic Client Registration |
| [**getOidcUserInfo**](OidcApi.md#getOidcUserInfo) | **GET** /userinfo | OpenID Connect Userinfo |
| [**revokeOidcSession**](OidcApi.md#revokeOidcSession) | **GET** /oauth2/sessions/logout | OpenID Connect Front- and Back-channel Enabled Logout |
| [**setOidcDynamicClient**](OidcApi.md#setOidcDynamicClient) | **PUT** /oauth2/register/{id} | Set OAuth 2.0 Client using OpenID Connect Dynamic Client Registration |


<a id="createOidcDynamicClient"></a>
# **createOidcDynamicClient**
> OAuth2Client createOidcDynamicClient(oauth2Client)

Register OAuth 2.0 Client using OpenID Connect Dynamic Client Registration

This endpoint behaves like the administrative counterpart (&#x60;createOAuth2Client&#x60;) but is capable of facing the public internet directly and can be used in self-service. It implements OpenID Connect Dynamic Client Registration. It is disabled by default, and an administrator can enable it. While it is disabled, it returns &#x60;404&#x60;.  Ory always generates the &#x60;client_id&#x60; and ignores a value you send. You cannot set &#x60;client_secret&#x60;: a request that includes it fails with &#x60;400&#x60;. Ory generates a secret for every client and returns it in the response, except for public clients (&#x60;token_endpoint_auth_method&#x60; &#x60;none&#x60;). Write the secret down and keep it somewhere safe; you can&#39;t retrieve it later. Requests that set &#x60;metadata&#x60;, &#x60;access_token_strategy&#x60;, &#x60;skip_consent&#x60;, &#x60;skip_logout_consent&#x60;, or a token lifespan fail with &#x60;400&#x60;; set these with the admin API. If you omit &#x60;audience&#x60;, the client gets the audience configured in &#x60;oidc.dynamic_client_registration.default_audience&#x60;. Ory ignores client metadata it does not support.  The response contains the registration access token for managing the client with the other OpenID Connect Dynamic Client Registration endpoints.

### Example
```java
// Import classes:
import sh.ory.ApiClient;
import sh.ory.ApiException;
import sh.ory.Configuration;
import sh.ory.models.*;
import sh.ory.api.OidcApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://playground.projects.oryapis.com");

    OidcApi apiInstance = new OidcApi(defaultClient);
    OAuth2Client oauth2Client = new OAuth2Client(); // OAuth2Client | Dynamic Client Registration Request Body
    try {
      OAuth2Client result = apiInstance.createOidcDynamicClient(oauth2Client);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling OidcApi#createOidcDynamicClient");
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
| **oauth2Client** | [**OAuth2Client**](OAuth2Client.md)| Dynamic Client Registration Request Body | |

### Return type

[**OAuth2Client**](OAuth2Client.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | OAuth 2.0 Client |  -  |
| **400** | The request is invalid. |  -  |
| **404** | The requested resource does not exist. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

<a id="createVerifiableCredential"></a>
# **createVerifiableCredential**
> VerifiableCredentialResponse createVerifiableCredential(createVerifiableCredentialRequestBody)

Issues a Verifiable Credential

Issues a verifiable credential that attests that the end-user who authorized the access token controls a key pair (OpenID Connect UserInfo Verifiable Credentials, draft 00). The access token must have been granted the &#x60;openid&#x60; and &#x60;userinfo_credential_draft_00&#x60; scopes.  Send the request first without &#x60;proof&#x60;: the response has status 400, the error &#x60;missing_proof&#x60;, and a &#x60;c_nonce&#x60;. Then send it again with a &#x60;proof&#x60; JWT whose &#x60;nonce&#x60; claim is that value. The token endpoint also returns a nonce in &#x60;c_nonce_draft_00&#x60; when it grants these scopes for an authenticated end-user.  More information can be found at https://openid.net/specs/openid-connect-userinfo-vc-1_0.html.

### Example
```java
// Import classes:
import sh.ory.ApiClient;
import sh.ory.ApiException;
import sh.ory.Configuration;
import sh.ory.auth.*;
import sh.ory.models.*;
import sh.ory.api.OidcApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://playground.projects.oryapis.com");
    
    // Configure OAuth2 access token for authorization: oauth2
    OAuth oauth2 = (OAuth) defaultClient.getAuthentication("oauth2");
    oauth2.setAccessToken("YOUR ACCESS TOKEN");

    OidcApi apiInstance = new OidcApi(defaultClient);
    CreateVerifiableCredentialRequestBody createVerifiableCredentialRequestBody = new CreateVerifiableCredentialRequestBody(); // CreateVerifiableCredentialRequestBody | 
    try {
      VerifiableCredentialResponse result = apiInstance.createVerifiableCredential(createVerifiableCredentialRequestBody);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling OidcApi#createVerifiableCredential");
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
| **createVerifiableCredentialRequestBody** | [**CreateVerifiableCredentialRequestBody**](CreateVerifiableCredentialRequestBody.md)|  | [optional] |

### Return type

[**VerifiableCredentialResponse**](VerifiableCredentialResponse.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The issued verifiable credential. |  -  |
| **400** | The nonce to include in the proof-of-possession JWT. |  -  |
| **401** | The access token is missing, invalid, or expired, or the DPoP proof is invalid. The &#x60;WWW-Authenticate&#x60; header describes the error (RFC 6750 Section 3, RFC 9449 Section 7.1). |  * WWW-Authenticate - The authentication scheme and the error, for example &#x60;Bearer error&#x3D;\&quot;invalid_token\&quot;, error_description&#x3D;\&quot;The access token expired\&quot;&#x60;. <br>  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

<a id="deleteOidcDynamicClient"></a>
# **deleteOidcDynamicClient**
> deleteOidcDynamicClient(id)

Delete OAuth 2.0 Client using OpenID Connect Dynamic Client Registration

This endpoint behaves like the administrative counterpart (&#x60;deleteOAuth2Client&#x60;) but is capable of facing the public internet directly and can be used in self-service. It implements the OAuth 2.0 Dynamic Client Registration Management Protocol (RFC 7592). It is disabled by default, and an administrator can enable it.  Authenticate with the client&#39;s registration access token as a bearer token: &#x60;Authorization: Bearer &lt;registration_access_token&gt;&#x60;. The client ID and client secret are not accepted. A missing or wrong token, or an unknown client, returns &#x60;401&#x60;. If dynamic client registration is disabled, the endpoint returns &#x60;404&#x60;.

### Example
```java
// Import classes:
import sh.ory.ApiClient;
import sh.ory.ApiException;
import sh.ory.Configuration;
import sh.ory.auth.*;
import sh.ory.models.*;
import sh.ory.api.OidcApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://playground.projects.oryapis.com");
    
    // Configure HTTP bearer authorization: bearer
    HttpBearerAuth bearer = (HttpBearerAuth) defaultClient.getAuthentication("bearer");
    bearer.setBearerToken("BEARER TOKEN");

    OidcApi apiInstance = new OidcApi(defaultClient);
    String id = "f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c"; // String | The ID of the OAuth 2.0 client.
    try {
      apiInstance.deleteOidcDynamicClient(id);
    } catch (ApiException e) {
      System.err.println("Exception when calling OidcApi#deleteOidcDynamicClient");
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
| **id** | **String**| The ID of the OAuth 2.0 client. | |

### Return type

null (empty response body)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | Empty responses are sent when, for example, resources are deleted. The HTTP status code for empty responses is typically 201. |  -  |
| **401** | The request is not authenticated, or its credentials are invalid. |  -  |
| **404** | The requested resource does not exist. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

<a id="discoverOidcConfiguration"></a>
# **discoverOidcConfiguration**
> OidcConfiguration discoverOidcConfiguration()

OpenID Connect Discovery

Returns the OpenID Connect discovery document. It contains the endpoint URLs, the supported grant types, and the supported signing algorithms that a client needs to interact with Ory Hydra. The same document is also served at &#x60;/.well-known/oauth-authorization-server&#x60; (RFC 8414). Use a certified OpenID Connect client library to consume it: https://openid.net/developers/certified/

### Example
```java
// Import classes:
import sh.ory.ApiClient;
import sh.ory.ApiException;
import sh.ory.Configuration;
import sh.ory.models.*;
import sh.ory.api.OidcApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://playground.projects.oryapis.com");

    OidcApi apiInstance = new OidcApi(defaultClient);
    try {
      OidcConfiguration result = apiInstance.discoverOidcConfiguration();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling OidcApi#discoverOidcConfiguration");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**OidcConfiguration**](OidcConfiguration.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OpenID Connect Discovery Metadata |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

<a id="getOidcDynamicClient"></a>
# **getOidcDynamicClient**
> OAuth2Client getOidcDynamicClient(id)

Get OAuth 2.0 Client using OpenID Connect Dynamic Client Registration

This endpoint behaves like the administrative counterpart (&#x60;getOAuth2Client&#x60;) but is capable of facing the public internet directly and can be used in self-service. It implements the OAuth 2.0 Dynamic Client Registration Management Protocol (RFC 7592). It is disabled by default, and an administrator can enable it. The response does not include the client secret or &#x60;metadata&#x60;.  Authenticate with the client&#39;s registration access token as a bearer token: &#x60;Authorization: Bearer &lt;registration_access_token&gt;&#x60;. The client ID and client secret are not accepted. A missing or wrong token, or an unknown client, returns &#x60;401&#x60;. If dynamic client registration is disabled, the endpoint returns &#x60;404&#x60;.

### Example
```java
// Import classes:
import sh.ory.ApiClient;
import sh.ory.ApiException;
import sh.ory.Configuration;
import sh.ory.auth.*;
import sh.ory.models.*;
import sh.ory.api.OidcApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://playground.projects.oryapis.com");
    
    // Configure HTTP bearer authorization: bearer
    HttpBearerAuth bearer = (HttpBearerAuth) defaultClient.getAuthentication("bearer");
    bearer.setBearerToken("BEARER TOKEN");

    OidcApi apiInstance = new OidcApi(defaultClient);
    String id = "f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c"; // String | The ID of the OAuth 2.0 client.
    try {
      OAuth2Client result = apiInstance.getOidcDynamicClient(id);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling OidcApi#getOidcDynamicClient");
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
| **id** | **String**| The ID of the OAuth 2.0 client. | |

### Return type

[**OAuth2Client**](OAuth2Client.md)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OAuth 2.0 Client |  -  |
| **401** | The request is not authenticated, or its credentials are invalid. |  -  |
| **404** | The requested resource does not exist. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

<a id="getOidcUserInfo"></a>
# **getOidcUserInfo**
> OidcUserInfo getOidcUserInfo(dpoP)

OpenID Connect Userinfo

This endpoint returns the payload of the ID Token, including &#x60;session.id_token&#x60; values, of the provided OAuth 2.0 Access Token&#39;s consent request.  If the OAuth 2.0 client&#39;s &#x60;userinfo_signed_response_alg&#x60; is &#x60;RS256&#x60;, the response is a JWT with the content type &#x60;application/jwt&#x60; instead of a JSON object, signed with the key that signs ID tokens. The endpoint also accepts POST requests, and the access token in the &#x60;access_token&#x60; parameter.  In the case of authentication error, a WWW-Authenticate header might be set in the response with more information about the error. See [the spec](https://datatracker.ietf.org/doc/html/rfc6750#section-3) for more details about header format.  Use an OpenID Connect library for your programming language instead of the Ory SDK to call this endpoint. You can find libraries at https://oauth.net/code/.

### Example
```java
// Import classes:
import sh.ory.ApiClient;
import sh.ory.ApiException;
import sh.ory.Configuration;
import sh.ory.auth.*;
import sh.ory.models.*;
import sh.ory.api.OidcApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://playground.projects.oryapis.com");
    
    // Configure OAuth2 access token for authorization: oauth2
    OAuth oauth2 = (OAuth) defaultClient.getAuthentication("oauth2");
    oauth2.setAccessToken("YOUR ACCESS TOKEN");

    OidcApi apiInstance = new OidcApi(defaultClient);
    String dpoP = "eyJ0eXAiOiJkcG9wK2p3dCIsImFsZyI6IkVT…"; // String | A DPoP proof JWT (RFC 9449). Required when the access token is bound to a DPoP key, which the client then sends with the `DPoP` authorization scheme instead of `Bearer`. The proof's `htm` and `htu` claims are the request's method and URL, and its `ath` claim is the hash of the access token.
    try {
      OidcUserInfo result = apiInstance.getOidcUserInfo(dpoP);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling OidcApi#getOidcUserInfo");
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
| **dpoP** | **String**| A DPoP proof JWT (RFC 9449). Required when the access token is bound to a DPoP key, which the client then sends with the &#x60;DPoP&#x60; authorization scheme instead of &#x60;Bearer&#x60;. The proof&#39;s &#x60;htm&#x60; and &#x60;htu&#x60; claims are the request&#39;s method and URL, and its &#x60;ath&#x60; claim is the hash of the access token. | [optional] |

### Return type

[**OidcUserInfo**](OidcUserInfo.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/jwt

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OpenID Connect Userinfo |  -  |
| **401** | The access token is missing, invalid, or expired, or the DPoP proof is invalid. The &#x60;WWW-Authenticate&#x60; header describes the error (RFC 6750 Section 3, RFC 9449 Section 7.1). |  * WWW-Authenticate - The authentication scheme and the error, for example &#x60;Bearer error&#x3D;\&quot;invalid_token\&quot;, error_description&#x3D;\&quot;The access token expired\&quot;&#x60;. <br>  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

<a id="revokeOidcSession"></a>
# **revokeOidcSession**
> String revokeOidcSession(idTokenHint, postLogoutRedirectUri, state, logoutVerifier)

OpenID Connect Front- and Back-channel Enabled Logout

This endpoint initiates and completes end-user logout at Ory Hydra and initiates OpenID Connect front-channel and back-channel logout:  - https://openid.net/specs/openid-connect-rpinitiated-1_0.html - https://openid.net/specs/openid-connect-frontchannel-1_0.html - https://openid.net/specs/openid-connect-backchannel-1_0.html  Back-channel logout is performed asynchronously and does not affect the logout flow.  If a client that took part in the session has a &#x60;frontchannel_logout_uri&#x60;, the response is an HTML page with status 200 that loads these URLs and then redirects to the post-logout URL. Errors redirect the end-user to the error UI.  The endpoint also accepts the parameters as a form-encoded POST request. Redirect the end-user&#39;s browser to this endpoint instead of calling it through the Ory SDK.

### Example
```java
// Import classes:
import sh.ory.ApiClient;
import sh.ory.ApiException;
import sh.ory.Configuration;
import sh.ory.models.*;
import sh.ory.api.OidcApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://playground.projects.oryapis.com");

    OidcApi apiInstance = new OidcApi(defaultClient);
    String idTokenHint = "eyJhbGciOiJSUzI1NiIsImtpZCI6ImIyYjZj…"; // String | A previously issued ID token of the logged-in end-user. It identifies the end-user and the OAuth 2.0 client that requests the logout. Without it, the logout is treated as initiated by the OpenID provider, which does not allow `post_logout_redirect_uri` and `state`. An expired ID token is accepted, but it must contain the `sid` claim.
    String postLogoutRedirectUri = "https://app.example.com/logout/callback"; // String | The URL to redirect the end-user to after the logout. It must exactly match one of the `post_logout_redirect_uris` of the OAuth 2.0 client named in `id_token_hint`. Requires `id_token_hint`. Without it, the end-user is redirected to the configured default post-logout URL.
    String state = "af0ifjsldkj"; // String | An opaque value that is appended to `post_logout_redirect_uri`, so the client can restore its state after the logout. Requires `id_token_hint`.
    String logoutVerifier = "NO7RKQ8j9o_KglDAWeZRveeVDooCoqlNf53Si7BToGDovYT6W-G-uSzky8bsN_mX"; // String | The logout verifier. Ory adds it to the URL when the logout UI accepts the logout request. Do not set it yourself.
    try {
      String result = apiInstance.revokeOidcSession(idTokenHint, postLogoutRedirectUri, state, logoutVerifier);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling OidcApi#revokeOidcSession");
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
| **idTokenHint** | **String**| A previously issued ID token of the logged-in end-user. It identifies the end-user and the OAuth 2.0 client that requests the logout. Without it, the logout is treated as initiated by the OpenID provider, which does not allow &#x60;post_logout_redirect_uri&#x60; and &#x60;state&#x60;. An expired ID token is accepted, but it must contain the &#x60;sid&#x60; claim. | [optional] |
| **postLogoutRedirectUri** | **String**| The URL to redirect the end-user to after the logout. It must exactly match one of the &#x60;post_logout_redirect_uris&#x60; of the OAuth 2.0 client named in &#x60;id_token_hint&#x60;. Requires &#x60;id_token_hint&#x60;. Without it, the end-user is redirected to the configured default post-logout URL. | [optional] |
| **state** | **String**| An opaque value that is appended to &#x60;post_logout_redirect_uri&#x60;, so the client can restore its state after the logout. Requires &#x60;id_token_hint&#x60;. | [optional] |
| **logoutVerifier** | **String**| The logout verifier. Ory adds it to the URL when the logout UI accepts the logout request. Do not set it yourself. | [optional] |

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
| **200** | An HTML page that loads the front-channel logout URIs of the clients that took part in the session, and then redirects the browser to the post-logout redirect URI. Hydra sends it when a client in the session has a &#x60;frontchannel_logout_uri&#x60;. |  -  |
| **302** | A redirect to the logout UI, the post-logout redirect URI, or the error UI. The &#x60;Location&#x60; header contains the URL. |  * Location - The URL to redirect the browser to. <br>  |

<a id="setOidcDynamicClient"></a>
# **setOidcDynamicClient**
> OAuth2Client setOidcDynamicClient(id, oauth2Client)

Set OAuth 2.0 Client using OpenID Connect Dynamic Client Registration

This endpoint behaves like the administrative counterpart (&#x60;setOAuth2Client&#x60;) but is capable of facing the public internet directly to be used by third parties. It implements the OAuth 2.0 Dynamic Client Registration Management Protocol (RFC 7592). It is disabled by default, and an administrator can enable it.  The request body replaces the client&#39;s metadata. You cannot set or change &#x60;client_secret&#x60; with this endpoint: a request that includes it fails with &#x60;403&#x60;. The client keeps its secret, and the response does not include it. Invalid metadata fails with &#x60;400&#x60;.  The response contains a new &#x60;registration_access_token&#x60;. The previous token stops working, so store the new one.  Authenticate with the client&#39;s registration access token as a bearer token: &#x60;Authorization: Bearer &lt;registration_access_token&gt;&#x60;. The client ID and client secret are not accepted. A missing or wrong token, or an unknown client, returns &#x60;401&#x60;. If dynamic client registration is disabled, the endpoint returns &#x60;404&#x60;.

### Example
```java
// Import classes:
import sh.ory.ApiClient;
import sh.ory.ApiException;
import sh.ory.Configuration;
import sh.ory.auth.*;
import sh.ory.models.*;
import sh.ory.api.OidcApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://playground.projects.oryapis.com");
    
    // Configure HTTP bearer authorization: bearer
    HttpBearerAuth bearer = (HttpBearerAuth) defaultClient.getAuthentication("bearer");
    bearer.setBearerToken("BEARER TOKEN");

    OidcApi apiInstance = new OidcApi(defaultClient);
    String id = "f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c"; // String | The ID of the OAuth 2.0 client.
    OAuth2Client oauth2Client = new OAuth2Client(); // OAuth2Client | OAuth 2.0 Client Request Body
    try {
      OAuth2Client result = apiInstance.setOidcDynamicClient(id, oauth2Client);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling OidcApi#setOidcDynamicClient");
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
| **id** | **String**| The ID of the OAuth 2.0 client. | |
| **oauth2Client** | [**OAuth2Client**](OAuth2Client.md)| OAuth 2.0 Client Request Body | |

### Return type

[**OAuth2Client**](OAuth2Client.md)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OAuth 2.0 Client |  -  |
| **400** | The request is invalid. |  -  |
| **401** | The request is not authenticated, or its credentials are invalid. |  -  |
| **403** | The request is not allowed. |  -  |
| **404** | The requested resource does not exist. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

