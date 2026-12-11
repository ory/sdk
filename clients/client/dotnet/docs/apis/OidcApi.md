# Ory.Client.Api.OidcApi

All URIs are relative to *https://playground.projects.oryapis.com*

| Method | HTTP request | Description |
|--------|--------------|-------------|
| [**CreateOidcDynamicClient**](OidcApi.md#createoidcdynamicclient) | **POST** /oauth2/register | Register OAuth 2.0 Client using OpenID Connect Dynamic Client Registration |
| [**CreateVerifiableCredential**](OidcApi.md#createverifiablecredential) | **POST** /credentials | Issues a Verifiable Credential |
| [**DeleteOidcDynamicClient**](OidcApi.md#deleteoidcdynamicclient) | **DELETE** /oauth2/register/{id} | Delete OAuth 2.0 Client using OpenID Connect Dynamic Client Registration |
| [**DiscoverOidcConfiguration**](OidcApi.md#discoveroidcconfiguration) | **GET** /.well-known/openid-configuration | OpenID Connect Discovery |
| [**GetOidcDynamicClient**](OidcApi.md#getoidcdynamicclient) | **GET** /oauth2/register/{id} | Get OAuth 2.0 Client using OpenID Connect Dynamic Client Registration |
| [**GetOidcUserInfo**](OidcApi.md#getoidcuserinfo) | **GET** /userinfo | OpenID Connect Userinfo |
| [**RevokeOidcSession**](OidcApi.md#revokeoidcsession) | **GET** /oauth2/sessions/logout | OpenID Connect Front- and Back-channel Enabled Logout |
| [**SetOidcDynamicClient**](OidcApi.md#setoidcdynamicclient) | **PUT** /oauth2/register/{id} | Set OAuth 2.0 Client using OpenID Connect Dynamic Client Registration |

<a id="createoidcdynamicclient"></a>
# **CreateOidcDynamicClient**
> Task&lt;ICreateOidcDynamicClientApiResponse&gt; CreateOidcDynamicClientAsync(ClientOAuth2Client clientOAuth2Client, System.Threading.CancellationToken cancellationToken = default)

Register OAuth 2.0 Client using OpenID Connect Dynamic Client Registration

This endpoint behaves like the administrative counterpart (`createOAuth2Client`) but is capable of facing the public internet directly and can be used in self-service. It implements OpenID Connect Dynamic Client Registration. It is disabled by default, and an administrator can enable it. While it is disabled, it returns `404`.  Ory always generates the `client_id` and ignores a value you send. You cannot set `client_secret`: a request that includes it fails with `400`. Ory generates a secret for every client and returns it in the response, except for public clients (`token_endpoint_auth_method` `none`). Write the secret down and keep it somewhere safe; you can't retrieve it later. Requests that set `metadata`, `access_token_strategy`, `skip_consent`, `skip_logout_consent`, or a token lifespan fail with `400`; set these with the admin API. If you omit `audience`, the client gets the audience configured in `oidc.dynamic_client_registration.default_audience`. Ory ignores client metadata it does not support.  The response contains the registration access token for managing the client with the other OpenID Connect Dynamic Client Registration endpoints.

### Example
```csharp
using System.Collections.Generic;
using System.Threading.Tasks;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Ory.Client.Api;
using Ory.Client.Client;
using Ory.Client.Extensions;
using Ory.Client.Model;

namespace Example
{
    public class CreateOidcDynamicClientExample
    {
        public static async Task Main()
        {
            var host = Host.CreateDefaultBuilder()
                .ConfigureApi((context, services, options) =>
                {
                    options.AddApiHttpClients();
                })
                .Build();

            var api = host.Services.GetRequiredService<IOidcApi>();
            ClientOAuth2Client clientOAuth2Client = default!; // Dynamic Client Registration Request Body
            var response = await api.CreateOidcDynamicClientAsync(clientOAuth2Client);
            ClientOAuth2Client? model = response.Created();
        }
    }
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **clientOAuth2Client** | [**ClientOAuth2Client**](../models/ClientOAuth2Client.md) | Dynamic Client Registration Request Body |  |

### Return type

[**ClientOAuth2Client**](../models/ClientOAuth2Client.md)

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

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="createverifiablecredential"></a>
# **CreateVerifiableCredential**
> Task&lt;ICreateVerifiableCredentialApiResponse&gt; CreateVerifiableCredentialAsync(Option<ClientCreateVerifiableCredentialRequestBody> clientCreateVerifiableCredentialRequestBody = default, System.Threading.CancellationToken cancellationToken = default)

Issues a Verifiable Credential

Issues a verifiable credential that attests that the end-user who authorized the access token controls a key pair (OpenID Connect UserInfo Verifiable Credentials, draft 00). The access token must have been granted the `openid` and `userinfo_credential_draft_00` scopes.  Send the request first without `proof`: the response has status 400, the error `missing_proof`, and a `c_nonce`. Then send it again with a `proof` JWT whose `nonce` claim is that value. The token endpoint also returns a nonce in `c_nonce_draft_00` when it grants these scopes for an authenticated end-user.  More information can be found at https://openid.net/specs/openid-connect-userinfo-vc-1_0.html.

### Example
```csharp
using System.Collections.Generic;
using System.Threading.Tasks;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Ory.Client.Api;
using Ory.Client.Client;
using Ory.Client.Extensions;
using Ory.Client.Model;

namespace Example
{
    public class CreateVerifiableCredentialExample
    {
        public static async Task Main()
        {
            var host = Host.CreateDefaultBuilder()
                .ConfigureApi((context, services, options) =>
                {
                    // Available token types are ApiKeyToken, BasicToken, BearerToken, HttpSigningToken, and OAuthToken.
                    options.AddTokens(new BearerToken("<your token>"));
                    options.AddApiHttpClients();
                })
                .Build();

            var api = host.Services.GetRequiredService<IOidcApi>();
            Option<ClientCreateVerifiableCredentialRequestBody> clientCreateVerifiableCredentialRequestBody = default!; //  (optional)
            var response = await api.CreateVerifiableCredentialAsync(clientCreateVerifiableCredentialRequestBody);
            ClientVerifiableCredentialResponse? model = response.Ok();
        }
    }
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **clientCreateVerifiableCredentialRequestBody** | [**ClientCreateVerifiableCredentialRequestBody**](../models/ClientCreateVerifiableCredentialRequestBody.md) |  | [optional]  |

### Return type

[**ClientVerifiableCredentialResponse**](../models/ClientVerifiableCredentialResponse.md)

### Authorization

[oauth2](../../README.md#oauth2)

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

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="deleteoidcdynamicclient"></a>
# **DeleteOidcDynamicClient**
> Task&lt;IDeleteOidcDynamicClientApiResponse&gt; DeleteOidcDynamicClientAsync(string id, System.Threading.CancellationToken cancellationToken = default)

Delete OAuth 2.0 Client using OpenID Connect Dynamic Client Registration

This endpoint behaves like the administrative counterpart (`deleteOAuth2Client`) but is capable of facing the public internet directly and can be used in self-service. It implements the OAuth 2.0 Dynamic Client Registration Management Protocol (RFC 7592). It is disabled by default, and an administrator can enable it.  Authenticate with the client's registration access token as a bearer token: `Authorization: Bearer <registration_access_token>`. The client ID and client secret are not accepted. A missing or wrong token, or an unknown client, returns `401`. If dynamic client registration is disabled, the endpoint returns `404`.

### Example
```csharp
using System.Collections.Generic;
using System.Threading.Tasks;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Ory.Client.Api;
using Ory.Client.Client;
using Ory.Client.Extensions;
using Ory.Client.Model;

namespace Example
{
    public class DeleteOidcDynamicClientExample
    {
        public static async Task Main()
        {
            var host = Host.CreateDefaultBuilder()
                .ConfigureApi((context, services, options) =>
                {
                    // Available token types are ApiKeyToken, BasicToken, BearerToken, HttpSigningToken, and OAuthToken.
                    options.AddTokens(new BearerToken("<your token>"));
                    options.AddApiHttpClients();
                })
                .Build();

            var api = host.Services.GetRequiredService<IOidcApi>();
            string id = default!; // The ID of the OAuth 2.0 client.
            await api.DeleteOidcDynamicClientAsync(id);
        }
    }
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **id** | **string** | The ID of the OAuth 2.0 client. |  |

### Return type

void (empty response body)

### Authorization

[bearer](../../README.md#bearer)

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

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="discoveroidcconfiguration"></a>
# **DiscoverOidcConfiguration**
> Task&lt;IDiscoverOidcConfigurationApiResponse&gt; DiscoverOidcConfigurationAsync(System.Threading.CancellationToken cancellationToken = default)

OpenID Connect Discovery

Returns the OpenID Connect discovery document. It contains the endpoint URLs, the supported grant types, and the supported signing algorithms that a client needs to interact with Ory Hydra. The same document is also served at `/.well-known/oauth-authorization-server` (RFC 8414). Use a certified OpenID Connect client library to consume it: https://openid.net/developers/certified/

### Example
```csharp
using System.Collections.Generic;
using System.Threading.Tasks;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Ory.Client.Api;
using Ory.Client.Client;
using Ory.Client.Extensions;
using Ory.Client.Model;

namespace Example
{
    public class DiscoverOidcConfigurationExample
    {
        public static async Task Main()
        {
            var host = Host.CreateDefaultBuilder()
                .ConfigureApi((context, services, options) =>
                {
                    options.AddApiHttpClients();
                })
                .Build();

            var api = host.Services.GetRequiredService<IOidcApi>();
            var response = await api.DiscoverOidcConfigurationAsync();
            ClientOidcConfiguration? model = response.Ok();
        }
    }
}
```

### Parameters
This endpoint does not need any parameter.
### Return type

[**ClientOidcConfiguration**](../models/ClientOidcConfiguration.md)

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

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="getoidcdynamicclient"></a>
# **GetOidcDynamicClient**
> Task&lt;IGetOidcDynamicClientApiResponse&gt; GetOidcDynamicClientAsync(string id, System.Threading.CancellationToken cancellationToken = default)

Get OAuth 2.0 Client using OpenID Connect Dynamic Client Registration

This endpoint behaves like the administrative counterpart (`getOAuth2Client`) but is capable of facing the public internet directly and can be used in self-service. It implements the OAuth 2.0 Dynamic Client Registration Management Protocol (RFC 7592). It is disabled by default, and an administrator can enable it. The response does not include the client secret or `metadata`.  Authenticate with the client's registration access token as a bearer token: `Authorization: Bearer <registration_access_token>`. The client ID and client secret are not accepted. A missing or wrong token, or an unknown client, returns `401`. If dynamic client registration is disabled, the endpoint returns `404`.

### Example
```csharp
using System.Collections.Generic;
using System.Threading.Tasks;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Ory.Client.Api;
using Ory.Client.Client;
using Ory.Client.Extensions;
using Ory.Client.Model;

namespace Example
{
    public class GetOidcDynamicClientExample
    {
        public static async Task Main()
        {
            var host = Host.CreateDefaultBuilder()
                .ConfigureApi((context, services, options) =>
                {
                    // Available token types are ApiKeyToken, BasicToken, BearerToken, HttpSigningToken, and OAuthToken.
                    options.AddTokens(new BearerToken("<your token>"));
                    options.AddApiHttpClients();
                })
                .Build();

            var api = host.Services.GetRequiredService<IOidcApi>();
            string id = default!; // The ID of the OAuth 2.0 client.
            var response = await api.GetOidcDynamicClientAsync(id);
            ClientOAuth2Client? model = response.Ok();
        }
    }
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **id** | **string** | The ID of the OAuth 2.0 client. |  |

### Return type

[**ClientOAuth2Client**](../models/ClientOAuth2Client.md)

### Authorization

[bearer](../../README.md#bearer)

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

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="getoidcuserinfo"></a>
# **GetOidcUserInfo**
> Task&lt;IGetOidcUserInfoApiResponse&gt; GetOidcUserInfoAsync(Option<string> dPoP = default, System.Threading.CancellationToken cancellationToken = default)

OpenID Connect Userinfo

This endpoint returns the payload of the ID Token, including `session.id_token` values, of the provided OAuth 2.0 Access Token's consent request.  If the OAuth 2.0 client's `userinfo_signed_response_alg` is `RS256`, the response is a JWT with the content type `application/jwt` instead of a JSON object, signed with the key that signs ID tokens. The endpoint also accepts POST requests, and the access token in the `access_token` parameter.  In the case of authentication error, a WWW-Authenticate header might be set in the response with more information about the error. See [the spec](https://datatracker.ietf.org/doc/html/rfc6750#section-3) for more details about header format.  Use an OpenID Connect library for your programming language instead of the Ory SDK to call this endpoint. You can find libraries at https://oauth.net/code/.

### Example
```csharp
using System.Collections.Generic;
using System.Threading.Tasks;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Ory.Client.Api;
using Ory.Client.Client;
using Ory.Client.Extensions;
using Ory.Client.Model;

namespace Example
{
    public class GetOidcUserInfoExample
    {
        public static async Task Main()
        {
            var host = Host.CreateDefaultBuilder()
                .ConfigureApi((context, services, options) =>
                {
                    // Available token types are ApiKeyToken, BasicToken, BearerToken, HttpSigningToken, and OAuthToken.
                    options.AddTokens(new BearerToken("<your token>"));
                    options.AddApiHttpClients();
                })
                .Build();

            var api = host.Services.GetRequiredService<IOidcApi>();
            Option<string> dPoP = default!; // A DPoP proof JWT (RFC 9449). Required when the access token is bound to a DPoP key, which the client then sends with the `DPoP` authorization scheme instead of `Bearer`. The proof's `htm` and `htu` claims are the request's method and URL, and its `ath` claim is the hash of the access token. (optional)
            var response = await api.GetOidcUserInfoAsync(dPoP);
            ClientOidcUserInfo? model = response.Ok();
        }
    }
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **dPoP** | **string** | A DPoP proof JWT (RFC 9449). Required when the access token is bound to a DPoP key, which the client then sends with the &#x60;DPoP&#x60; authorization scheme instead of &#x60;Bearer&#x60;. The proof&#39;s &#x60;htm&#x60; and &#x60;htu&#x60; claims are the request&#39;s method and URL, and its &#x60;ath&#x60; claim is the hash of the access token. | [optional]  |

### Return type

[**ClientOidcUserInfo**](../models/ClientOidcUserInfo.md)

### Authorization

[oauth2](../../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/jwt


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OpenID Connect Userinfo |  -  |
| **401** | The access token is missing, invalid, or expired, or the DPoP proof is invalid. The &#x60;WWW-Authenticate&#x60; header describes the error (RFC 6750 Section 3, RFC 9449 Section 7.1). |  * WWW-Authenticate - The authentication scheme and the error, for example &#x60;Bearer error&#x3D;\&quot;invalid_token\&quot;, error_description&#x3D;\&quot;The access token expired\&quot;&#x60;. <br>  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="revokeoidcsession"></a>
# **RevokeOidcSession**
> Task&lt;IRevokeOidcSessionApiResponse&gt; RevokeOidcSessionAsync(Option<string> idTokenHint = default, Option<string> postLogoutRedirectUri = default, Option<string> state = default, Option<string> logoutVerifier = default, System.Threading.CancellationToken cancellationToken = default)

OpenID Connect Front- and Back-channel Enabled Logout

This endpoint initiates and completes end-user logout at Ory Hydra and initiates OpenID Connect front-channel and back-channel logout:  - https://openid.net/specs/openid-connect-rpinitiated-1_0.html - https://openid.net/specs/openid-connect-frontchannel-1_0.html - https://openid.net/specs/openid-connect-backchannel-1_0.html  Back-channel logout is performed asynchronously and does not affect the logout flow.  If a client that took part in the session has a `frontchannel_logout_uri`, the response is an HTML page with status 200 that loads these URLs and then redirects to the post-logout URL. Errors redirect the end-user to the error UI.  The endpoint also accepts the parameters as a form-encoded POST request. Redirect the end-user's browser to this endpoint instead of calling it through the Ory SDK.

### Example
```csharp
using System.Collections.Generic;
using System.Threading.Tasks;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Ory.Client.Api;
using Ory.Client.Client;
using Ory.Client.Extensions;
using Ory.Client.Model;

namespace Example
{
    public class RevokeOidcSessionExample
    {
        public static async Task Main()
        {
            var host = Host.CreateDefaultBuilder()
                .ConfigureApi((context, services, options) =>
                {
                    options.AddApiHttpClients();
                })
                .Build();

            var api = host.Services.GetRequiredService<IOidcApi>();
            Option<string> idTokenHint = default!; // A previously issued ID token of the logged-in end-user. It identifies the end-user and the OAuth 2.0 client that requests the logout. Without it, the logout is treated as initiated by the OpenID provider, which does not allow `post_logout_redirect_uri` and `state`. An expired ID token is accepted, but it must contain the `sid` claim. (optional)
            Option<string> postLogoutRedirectUri = default!; // The URL to redirect the end-user to after the logout. It must exactly match one of the `post_logout_redirect_uris` of the OAuth 2.0 client named in `id_token_hint`. Requires `id_token_hint`. Without it, the end-user is redirected to the configured default post-logout URL. (optional)
            Option<string> state = default!; // An opaque value that is appended to `post_logout_redirect_uri`, so the client can restore its state after the logout. Requires `id_token_hint`. (optional)
            Option<string> logoutVerifier = default!; // The logout verifier. Ory adds it to the URL when the logout UI accepts the logout request. Do not set it yourself. (optional)
            var response = await api.RevokeOidcSessionAsync(idTokenHint, postLogoutRedirectUri, state, logoutVerifier);
            string? model = response.Ok();
        }
    }
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **idTokenHint** | **string** | A previously issued ID token of the logged-in end-user. It identifies the end-user and the OAuth 2.0 client that requests the logout. Without it, the logout is treated as initiated by the OpenID provider, which does not allow &#x60;post_logout_redirect_uri&#x60; and &#x60;state&#x60;. An expired ID token is accepted, but it must contain the &#x60;sid&#x60; claim. | [optional]  |
| **postLogoutRedirectUri** | **string** | The URL to redirect the end-user to after the logout. It must exactly match one of the &#x60;post_logout_redirect_uris&#x60; of the OAuth 2.0 client named in &#x60;id_token_hint&#x60;. Requires &#x60;id_token_hint&#x60;. Without it, the end-user is redirected to the configured default post-logout URL. | [optional]  |
| **state** | **string** | An opaque value that is appended to &#x60;post_logout_redirect_uri&#x60;, so the client can restore its state after the logout. Requires &#x60;id_token_hint&#x60;. | [optional]  |
| **logoutVerifier** | **string** | The logout verifier. Ory adds it to the URL when the logout UI accepts the logout request. Do not set it yourself. | [optional]  |

### Return type

**string**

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

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="setoidcdynamicclient"></a>
# **SetOidcDynamicClient**
> Task&lt;ISetOidcDynamicClientApiResponse&gt; SetOidcDynamicClientAsync(string id, ClientOAuth2Client clientOAuth2Client, System.Threading.CancellationToken cancellationToken = default)

Set OAuth 2.0 Client using OpenID Connect Dynamic Client Registration

This endpoint behaves like the administrative counterpart (`setOAuth2Client`) but is capable of facing the public internet directly to be used by third parties. It implements the OAuth 2.0 Dynamic Client Registration Management Protocol (RFC 7592). It is disabled by default, and an administrator can enable it.  The request body replaces the client's metadata. You cannot set or change `client_secret` with this endpoint: a request that includes it fails with `403`. The client keeps its secret, and the response does not include it. Invalid metadata fails with `400`.  The response contains a new `registration_access_token`. The previous token stops working, so store the new one.  Authenticate with the client's registration access token as a bearer token: `Authorization: Bearer <registration_access_token>`. The client ID and client secret are not accepted. A missing or wrong token, or an unknown client, returns `401`. If dynamic client registration is disabled, the endpoint returns `404`.

### Example
```csharp
using System.Collections.Generic;
using System.Threading.Tasks;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Ory.Client.Api;
using Ory.Client.Client;
using Ory.Client.Extensions;
using Ory.Client.Model;

namespace Example
{
    public class SetOidcDynamicClientExample
    {
        public static async Task Main()
        {
            var host = Host.CreateDefaultBuilder()
                .ConfigureApi((context, services, options) =>
                {
                    // Available token types are ApiKeyToken, BasicToken, BearerToken, HttpSigningToken, and OAuthToken.
                    options.AddTokens(new BearerToken("<your token>"));
                    options.AddApiHttpClients();
                })
                .Build();

            var api = host.Services.GetRequiredService<IOidcApi>();
            string id = default!; // The ID of the OAuth 2.0 client.
            ClientOAuth2Client clientOAuth2Client = default!; // OAuth 2.0 Client Request Body
            var response = await api.SetOidcDynamicClientAsync(id, clientOAuth2Client);
            ClientOAuth2Client? model = response.Ok();
        }
    }
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **id** | **string** | The ID of the OAuth 2.0 client. |  |
| **clientOAuth2Client** | [**ClientOAuth2Client**](../models/ClientOAuth2Client.md) | OAuth 2.0 Client Request Body |  |

### Return type

[**ClientOAuth2Client**](../models/ClientOAuth2Client.md)

### Authorization

[bearer](../../README.md#bearer)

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

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

