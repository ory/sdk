# ory_client.OidcApi

All URIs are relative to *https://playground.projects.oryapis.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_oidc_dynamic_client**](OidcApi.md#create_oidc_dynamic_client) | **POST** /oauth2/register | Register OAuth 2.0 Client using OpenID Connect Dynamic Client Registration
[**create_verifiable_credential**](OidcApi.md#create_verifiable_credential) | **POST** /credentials | Issues a Verifiable Credential
[**delete_oidc_dynamic_client**](OidcApi.md#delete_oidc_dynamic_client) | **DELETE** /oauth2/register/{id} | Delete OAuth 2.0 Client using OpenID Connect Dynamic Client Registration
[**discover_oidc_configuration**](OidcApi.md#discover_oidc_configuration) | **GET** /.well-known/openid-configuration | OpenID Connect Discovery
[**get_oidc_dynamic_client**](OidcApi.md#get_oidc_dynamic_client) | **GET** /oauth2/register/{id} | Get OAuth 2.0 Client using OpenID Connect Dynamic Client Registration
[**get_oidc_user_info**](OidcApi.md#get_oidc_user_info) | **GET** /userinfo | OpenID Connect Userinfo
[**revoke_oidc_session**](OidcApi.md#revoke_oidc_session) | **GET** /oauth2/sessions/logout | OpenID Connect Front- and Back-channel Enabled Logout
[**set_oidc_dynamic_client**](OidcApi.md#set_oidc_dynamic_client) | **PUT** /oauth2/register/{id} | Set OAuth 2.0 Client using OpenID Connect Dynamic Client Registration


# **create_oidc_dynamic_client**
> OAuth2Client create_oidc_dynamic_client(o_auth2_client)

Register OAuth 2.0 Client using OpenID Connect Dynamic Client Registration

This endpoint behaves like the administrative counterpart (`createOAuth2Client`) but is capable of facing the
public internet directly and can be used in self-service. It implements OpenID Connect Dynamic Client
Registration. It is disabled by default, and an administrator can enable it. While it is disabled, it returns
`404`.

Ory always generates the `client_id` and ignores a value you send. You cannot set `client_secret`: a request that
includes it fails with `400`. Ory generates a secret for every client and returns it in the response, except for
public clients (`token_endpoint_auth_method` `none`). Write the secret down and keep it somewhere safe; you can't
retrieve it later. Requests that set `metadata`, `access_token_strategy`, `skip_consent`, `skip_logout_consent`,
or a token lifespan fail with `400`; set these with the admin API. If you omit `audience`, the client gets the
audience configured in `oidc.dynamic_client_registration.default_audience`. Ory ignores client metadata it does
not support.

The response contains the registration access token for managing the client with the other OpenID Connect
Dynamic Client Registration endpoints.

### Example


```python
import ory_client
from ory_client.models.o_auth2_client import OAuth2Client
from ory_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://playground.projects.oryapis.com
# See configuration.py for a list of all supported configuration parameters.
configuration = ory_client.Configuration(
    host = "https://playground.projects.oryapis.com"
)


# Enter a context with an instance of the API client
with ory_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ory_client.OidcApi(api_client)
    o_auth2_client = ory_client.OAuth2Client() # OAuth2Client | Dynamic Client Registration Request Body

    try:
        # Register OAuth 2.0 Client using OpenID Connect Dynamic Client Registration
        api_response = api_instance.create_oidc_dynamic_client(o_auth2_client)
        print("The response of OidcApi->create_oidc_dynamic_client:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OidcApi->create_oidc_dynamic_client: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **o_auth2_client** | [**OAuth2Client**](OAuth2Client.md)| Dynamic Client Registration Request Body | 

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
**201** | OAuth 2.0 Client |  -  |
**400** | The request is invalid. |  -  |
**404** | The requested resource does not exist. |  -  |
**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_verifiable_credential**
> VerifiableCredentialResponse create_verifiable_credential(create_verifiable_credential_request_body=create_verifiable_credential_request_body)

Issues a Verifiable Credential

Issues a verifiable credential that attests that the end-user who authorized the access token controls a key pair
(OpenID Connect UserInfo Verifiable Credentials, draft 00). The access token must have been granted the `openid`
and `userinfo_credential_draft_00` scopes.

Send the request first without `proof`: the response has status 400, the error `missing_proof`, and a `c_nonce`.
Then send it again with a `proof` JWT whose `nonce` claim is that value. The token endpoint also returns a nonce in
`c_nonce_draft_00` when it grants these scopes for an authenticated end-user.

More information can be found at
https://openid.net/specs/openid-connect-userinfo-vc-1_0.html.

### Example

* OAuth Authentication (oauth2):

```python
import ory_client
from ory_client.models.create_verifiable_credential_request_body import CreateVerifiableCredentialRequestBody
from ory_client.models.verifiable_credential_response import VerifiableCredentialResponse
from ory_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://playground.projects.oryapis.com
# See configuration.py for a list of all supported configuration parameters.
configuration = ory_client.Configuration(
    host = "https://playground.projects.oryapis.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with ory_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ory_client.OidcApi(api_client)
    create_verifiable_credential_request_body = ory_client.CreateVerifiableCredentialRequestBody() # CreateVerifiableCredentialRequestBody |  (optional)

    try:
        # Issues a Verifiable Credential
        api_response = api_instance.create_verifiable_credential(create_verifiable_credential_request_body=create_verifiable_credential_request_body)
        print("The response of OidcApi->create_verifiable_credential:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OidcApi->create_verifiable_credential: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_verifiable_credential_request_body** | [**CreateVerifiableCredentialRequestBody**](CreateVerifiableCredentialRequestBody.md)|  | [optional] 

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
**200** | The issued verifiable credential. |  -  |
**400** | The nonce to include in the proof-of-possession JWT. |  -  |
**401** | The access token is missing, invalid, or expired, or the DPoP proof is invalid. The &#x60;WWW-Authenticate&#x60; header describes the error (RFC 6750 Section 3, RFC 9449 Section 7.1). |  * WWW-Authenticate - The authentication scheme and the error, for example &#x60;Bearer error&#x3D;\&quot;invalid_token\&quot;, error_description&#x3D;\&quot;The access token expired\&quot;&#x60;. <br>  |
**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_oidc_dynamic_client**
> delete_oidc_dynamic_client(id)

Delete OAuth 2.0 Client using OpenID Connect Dynamic Client Registration

This endpoint behaves like the administrative counterpart (`deleteOAuth2Client`) but is capable of facing the
public internet directly and can be used in self-service. It implements the OAuth 2.0 Dynamic Client
Registration Management Protocol (RFC 7592). It is disabled by default, and an administrator can enable it.

Authenticate with the client's registration access token as a bearer token:
`Authorization: Bearer <registration_access_token>`. The client ID and client secret are not accepted. A missing or
wrong token, or an unknown client, returns `401`. If dynamic client registration is disabled, the endpoint returns
`404`.

### Example

* Bearer Authentication (bearer):

```python
import ory_client
from ory_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://playground.projects.oryapis.com
# See configuration.py for a list of all supported configuration parameters.
configuration = ory_client.Configuration(
    host = "https://playground.projects.oryapis.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: bearer
configuration = ory_client.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with ory_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ory_client.OidcApi(api_client)
    id = 'f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c' # str | The ID of the OAuth 2.0 client.

    try:
        # Delete OAuth 2.0 Client using OpenID Connect Dynamic Client Registration
        api_instance.delete_oidc_dynamic_client(id)
    except Exception as e:
        print("Exception when calling OidcApi->delete_oidc_dynamic_client: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**| The ID of the OAuth 2.0 client. | 

### Return type

void (empty response body)

### Authorization

[bearer](../README.md#bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Empty responses are sent when, for example, resources are deleted. The HTTP status code for empty responses is typically 201. |  -  |
**401** | The request is not authenticated, or its credentials are invalid. |  -  |
**404** | The requested resource does not exist. |  -  |
**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **discover_oidc_configuration**
> OidcConfiguration discover_oidc_configuration()

OpenID Connect Discovery

Returns the OpenID Connect discovery document. It contains the endpoint URLs, the supported grant types, and the
supported signing algorithms that a client needs to interact with Ory Hydra. The same document is also served at
`/.well-known/oauth-authorization-server` (RFC 8414). Use a certified OpenID Connect client library to consume it:
https://openid.net/developers/certified/

### Example


```python
import ory_client
from ory_client.models.oidc_configuration import OidcConfiguration
from ory_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://playground.projects.oryapis.com
# See configuration.py for a list of all supported configuration parameters.
configuration = ory_client.Configuration(
    host = "https://playground.projects.oryapis.com"
)


# Enter a context with an instance of the API client
with ory_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ory_client.OidcApi(api_client)

    try:
        # OpenID Connect Discovery
        api_response = api_instance.discover_oidc_configuration()
        print("The response of OidcApi->discover_oidc_configuration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OidcApi->discover_oidc_configuration: %s\n" % e)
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
**200** | OpenID Connect Discovery Metadata |  -  |
**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_oidc_dynamic_client**
> OAuth2Client get_oidc_dynamic_client(id)

Get OAuth 2.0 Client using OpenID Connect Dynamic Client Registration

This endpoint behaves like the administrative counterpart (`getOAuth2Client`) but is capable of facing the
public internet directly and can be used in self-service. It implements the OAuth 2.0 Dynamic Client
Registration Management Protocol (RFC 7592). It is disabled by default, and an administrator can enable it. The
response does not include the client secret or `metadata`.

Authenticate with the client's registration access token as a bearer token:
`Authorization: Bearer <registration_access_token>`. The client ID and client secret are not accepted. A missing or
wrong token, or an unknown client, returns `401`. If dynamic client registration is disabled, the endpoint returns
`404`.

### Example

* Bearer Authentication (bearer):

```python
import ory_client
from ory_client.models.o_auth2_client import OAuth2Client
from ory_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://playground.projects.oryapis.com
# See configuration.py for a list of all supported configuration parameters.
configuration = ory_client.Configuration(
    host = "https://playground.projects.oryapis.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: bearer
configuration = ory_client.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with ory_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ory_client.OidcApi(api_client)
    id = 'f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c' # str | The ID of the OAuth 2.0 client.

    try:
        # Get OAuth 2.0 Client using OpenID Connect Dynamic Client Registration
        api_response = api_instance.get_oidc_dynamic_client(id)
        print("The response of OidcApi->get_oidc_dynamic_client:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OidcApi->get_oidc_dynamic_client: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**| The ID of the OAuth 2.0 client. | 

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
**200** | OAuth 2.0 Client |  -  |
**401** | The request is not authenticated, or its credentials are invalid. |  -  |
**404** | The requested resource does not exist. |  -  |
**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_oidc_user_info**
> OidcUserInfo get_oidc_user_info(dpo_p=dpo_p)

OpenID Connect Userinfo

This endpoint returns the payload of the ID Token, including `session.id_token` values, of
the provided OAuth 2.0 Access Token's consent request.

If the OAuth 2.0 client's `userinfo_signed_response_alg` is `RS256`, the response is a JWT with the content type
`application/jwt` instead of a JSON object, signed with the key that signs ID tokens. The endpoint also accepts
POST requests, and the access token in the `access_token` parameter.

In the case of authentication error, a WWW-Authenticate header might be set in the response
with more information about the error. See [the spec](https://datatracker.ietf.org/doc/html/rfc6750#section-3)
for more details about header format.

Use an OpenID Connect library for your programming language instead of the Ory SDK to call this endpoint. You can
find libraries at https://oauth.net/code/.

### Example

* OAuth Authentication (oauth2):

```python
import ory_client
from ory_client.models.oidc_user_info import OidcUserInfo
from ory_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://playground.projects.oryapis.com
# See configuration.py for a list of all supported configuration parameters.
configuration = ory_client.Configuration(
    host = "https://playground.projects.oryapis.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with ory_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ory_client.OidcApi(api_client)
    dpo_p = 'eyJ0eXAiOiJkcG9wK2p3dCIsImFsZyI6IkVT…' # str | A DPoP proof JWT (RFC 9449). Required when the access token is bound to a DPoP key, which the client then sends with the `DPoP` authorization scheme instead of `Bearer`. The proof's `htm` and `htu` claims are the request's method and URL, and its `ath` claim is the hash of the access token. (optional)

    try:
        # OpenID Connect Userinfo
        api_response = api_instance.get_oidc_user_info(dpo_p=dpo_p)
        print("The response of OidcApi->get_oidc_user_info:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OidcApi->get_oidc_user_info: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **dpo_p** | **str**| A DPoP proof JWT (RFC 9449). Required when the access token is bound to a DPoP key, which the client then sends with the &#x60;DPoP&#x60; authorization scheme instead of &#x60;Bearer&#x60;. The proof&#39;s &#x60;htm&#x60; and &#x60;htu&#x60; claims are the request&#39;s method and URL, and its &#x60;ath&#x60; claim is the hash of the access token. | [optional] 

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
**200** | OpenID Connect Userinfo |  -  |
**401** | The access token is missing, invalid, or expired, or the DPoP proof is invalid. The &#x60;WWW-Authenticate&#x60; header describes the error (RFC 6750 Section 3, RFC 9449 Section 7.1). |  * WWW-Authenticate - The authentication scheme and the error, for example &#x60;Bearer error&#x3D;\&quot;invalid_token\&quot;, error_description&#x3D;\&quot;The access token expired\&quot;&#x60;. <br>  |
**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **revoke_oidc_session**
> str revoke_oidc_session(id_token_hint=id_token_hint, post_logout_redirect_uri=post_logout_redirect_uri, state=state, logout_verifier=logout_verifier)

OpenID Connect Front- and Back-channel Enabled Logout

This endpoint initiates and completes end-user logout at Ory Hydra and initiates OpenID Connect front-channel and
back-channel logout:

- https://openid.net/specs/openid-connect-rpinitiated-1_0.html
- https://openid.net/specs/openid-connect-frontchannel-1_0.html
- https://openid.net/specs/openid-connect-backchannel-1_0.html

Back-channel logout is performed asynchronously and does not affect the logout flow.

If a client that took part in the session has a `frontchannel_logout_uri`, the response is an HTML page with status
200 that loads these URLs and then redirects to the post-logout URL. Errors redirect the end-user to the error UI.

The endpoint also accepts the parameters as a form-encoded POST request. Redirect the end-user's browser to this
endpoint instead of calling it through the Ory SDK.

### Example


```python
import ory_client
from ory_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://playground.projects.oryapis.com
# See configuration.py for a list of all supported configuration parameters.
configuration = ory_client.Configuration(
    host = "https://playground.projects.oryapis.com"
)


# Enter a context with an instance of the API client
with ory_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ory_client.OidcApi(api_client)
    id_token_hint = 'eyJhbGciOiJSUzI1NiIsImtpZCI6ImIyYjZj…' # str | A previously issued ID token of the logged-in end-user. It identifies the end-user and the OAuth 2.0 client that requests the logout. Without it, the logout is treated as initiated by the OpenID provider, which does not allow `post_logout_redirect_uri` and `state`. An expired ID token is accepted, but it must contain the `sid` claim. (optional)
    post_logout_redirect_uri = 'https://app.example.com/logout/callback' # str | The URL to redirect the end-user to after the logout. It must exactly match one of the `post_logout_redirect_uris` of the OAuth 2.0 client named in `id_token_hint`. Requires `id_token_hint`. Without it, the end-user is redirected to the configured default post-logout URL. (optional)
    state = 'af0ifjsldkj' # str | An opaque value that is appended to `post_logout_redirect_uri`, so the client can restore its state after the logout. Requires `id_token_hint`. (optional)
    logout_verifier = 'NO7RKQ8j9o_KglDAWeZRveeVDooCoqlNf53Si7BToGDovYT6W-G-uSzky8bsN_mX' # str | The logout verifier. Ory adds it to the URL when the logout UI accepts the logout request. Do not set it yourself. (optional)

    try:
        # OpenID Connect Front- and Back-channel Enabled Logout
        api_response = api_instance.revoke_oidc_session(id_token_hint=id_token_hint, post_logout_redirect_uri=post_logout_redirect_uri, state=state, logout_verifier=logout_verifier)
        print("The response of OidcApi->revoke_oidc_session:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OidcApi->revoke_oidc_session: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id_token_hint** | **str**| A previously issued ID token of the logged-in end-user. It identifies the end-user and the OAuth 2.0 client that requests the logout. Without it, the logout is treated as initiated by the OpenID provider, which does not allow &#x60;post_logout_redirect_uri&#x60; and &#x60;state&#x60;. An expired ID token is accepted, but it must contain the &#x60;sid&#x60; claim. | [optional] 
 **post_logout_redirect_uri** | **str**| The URL to redirect the end-user to after the logout. It must exactly match one of the &#x60;post_logout_redirect_uris&#x60; of the OAuth 2.0 client named in &#x60;id_token_hint&#x60;. Requires &#x60;id_token_hint&#x60;. Without it, the end-user is redirected to the configured default post-logout URL. | [optional] 
 **state** | **str**| An opaque value that is appended to &#x60;post_logout_redirect_uri&#x60;, so the client can restore its state after the logout. Requires &#x60;id_token_hint&#x60;. | [optional] 
 **logout_verifier** | **str**| The logout verifier. Ory adds it to the URL when the logout UI accepts the logout request. Do not set it yourself. | [optional] 

### Return type

**str**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/html

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | An HTML page that loads the front-channel logout URIs of the clients that took part in the session, and then redirects the browser to the post-logout redirect URI. Hydra sends it when a client in the session has a &#x60;frontchannel_logout_uri&#x60;. |  -  |
**302** | A redirect to the logout UI, the post-logout redirect URI, or the error UI. The &#x60;Location&#x60; header contains the URL. |  * Location - The URL to redirect the browser to. <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **set_oidc_dynamic_client**
> OAuth2Client set_oidc_dynamic_client(id, o_auth2_client)

Set OAuth 2.0 Client using OpenID Connect Dynamic Client Registration

This endpoint behaves like the administrative counterpart (`setOAuth2Client`) but is capable of facing the
public internet directly to be used by third parties. It implements the OAuth 2.0 Dynamic Client Registration
Management Protocol (RFC 7592). It is disabled by default, and an administrator can enable it.

The request body replaces the client's metadata. You cannot set or change `client_secret` with this endpoint: a
request that includes it fails with `403`. The client keeps its secret, and the response does not include it.
Invalid metadata fails with `400`.

The response contains a new `registration_access_token`. The previous token stops working, so store the new one.

Authenticate with the client's registration access token as a bearer token:
`Authorization: Bearer <registration_access_token>`. The client ID and client secret are not accepted. A missing or
wrong token, or an unknown client, returns `401`. If dynamic client registration is disabled, the endpoint returns
`404`.

### Example

* Bearer Authentication (bearer):

```python
import ory_client
from ory_client.models.o_auth2_client import OAuth2Client
from ory_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://playground.projects.oryapis.com
# See configuration.py for a list of all supported configuration parameters.
configuration = ory_client.Configuration(
    host = "https://playground.projects.oryapis.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: bearer
configuration = ory_client.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with ory_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ory_client.OidcApi(api_client)
    id = 'f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c' # str | The ID of the OAuth 2.0 client.
    o_auth2_client = ory_client.OAuth2Client() # OAuth2Client | OAuth 2.0 Client Request Body

    try:
        # Set OAuth 2.0 Client using OpenID Connect Dynamic Client Registration
        api_response = api_instance.set_oidc_dynamic_client(id, o_auth2_client)
        print("The response of OidcApi->set_oidc_dynamic_client:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OidcApi->set_oidc_dynamic_client: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**| The ID of the OAuth 2.0 client. | 
 **o_auth2_client** | [**OAuth2Client**](OAuth2Client.md)| OAuth 2.0 Client Request Body | 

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
**200** | OAuth 2.0 Client |  -  |
**400** | The request is invalid. |  -  |
**401** | The request is not authenticated, or its credentials are invalid. |  -  |
**403** | The request is not allowed. |  -  |
**404** | The requested resource does not exist. |  -  |
**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

