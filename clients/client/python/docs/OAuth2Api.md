# ory_client.OAuth2Api

All URIs are relative to *https://playground.projects.oryapis.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**accept_o_auth2_consent_request**](OAuth2Api.md#accept_o_auth2_consent_request) | **PUT** /admin/oauth2/auth/requests/consent/accept | Accept OAuth 2.0 Consent Request
[**accept_o_auth2_login_request**](OAuth2Api.md#accept_o_auth2_login_request) | **PUT** /admin/oauth2/auth/requests/login/accept | Accept OAuth 2.0 Login Request
[**accept_o_auth2_logout_request**](OAuth2Api.md#accept_o_auth2_logout_request) | **PUT** /admin/oauth2/auth/requests/logout/accept | Accept OAuth 2.0 Session Logout Request
[**accept_user_code_request**](OAuth2Api.md#accept_user_code_request) | **PUT** /admin/oauth2/auth/requests/device/accept | Accept OAuth 2.0 Device User Code Request
[**create_o_auth2_client**](OAuth2Api.md#create_o_auth2_client) | **POST** /admin/clients | Create OAuth 2.0 Client
[**delete_o_auth2_client**](OAuth2Api.md#delete_o_auth2_client) | **DELETE** /admin/clients/{id} | Delete OAuth 2.0 Client
[**delete_o_auth2_token**](OAuth2Api.md#delete_o_auth2_token) | **DELETE** /admin/oauth2/tokens | Delete All Access Tokens of an OAuth 2.0 Client
[**delete_rotated_o_auth2_client_secrets**](OAuth2Api.md#delete_rotated_o_auth2_client_secrets) | **DELETE** /admin/clients/{id}/secrets/rotate | Delete Rotated OAuth 2.0 Client Secrets
[**delete_trusted_o_auth2_jwt_grant_issuer**](OAuth2Api.md#delete_trusted_o_auth2_jwt_grant_issuer) | **DELETE** /admin/trust/grants/jwt-bearer/issuers/{id} | Delete Trusted OAuth2 JWT Bearer Grant Type Issuer
[**get_o_auth2_client**](OAuth2Api.md#get_o_auth2_client) | **GET** /admin/clients/{id} | Get an OAuth 2.0 Client
[**get_o_auth2_consent_request**](OAuth2Api.md#get_o_auth2_consent_request) | **GET** /admin/oauth2/auth/requests/consent | Get OAuth 2.0 Consent Request
[**get_o_auth2_login_request**](OAuth2Api.md#get_o_auth2_login_request) | **GET** /admin/oauth2/auth/requests/login | Get OAuth 2.0 Login Request
[**get_o_auth2_logout_request**](OAuth2Api.md#get_o_auth2_logout_request) | **GET** /admin/oauth2/auth/requests/logout | Get OAuth 2.0 Session Logout Request
[**get_trusted_o_auth2_jwt_grant_issuer**](OAuth2Api.md#get_trusted_o_auth2_jwt_grant_issuer) | **GET** /admin/trust/grants/jwt-bearer/issuers/{id} | Get Trusted OAuth2 JWT Bearer Grant Type Issuer
[**introspect_o_auth2_token**](OAuth2Api.md#introspect_o_auth2_token) | **POST** /admin/oauth2/introspect | Introspect OAuth2 Access and Refresh Tokens
[**list_o_auth2_clients**](OAuth2Api.md#list_o_auth2_clients) | **GET** /admin/clients | List OAuth 2.0 Clients
[**list_o_auth2_consent_sessions**](OAuth2Api.md#list_o_auth2_consent_sessions) | **GET** /admin/oauth2/auth/sessions/consent | List OAuth 2.0 Consent Sessions of a Subject
[**list_trusted_o_auth2_jwt_grant_issuers**](OAuth2Api.md#list_trusted_o_auth2_jwt_grant_issuers) | **GET** /admin/trust/grants/jwt-bearer/issuers | List Trusted OAuth2 JWT Bearer Grant Type Issuers
[**o_auth2_authorize**](OAuth2Api.md#o_auth2_authorize) | **GET** /oauth2/auth | OAuth 2.0 Authorize Endpoint
[**o_auth2_device_flow**](OAuth2Api.md#o_auth2_device_flow) | **POST** /oauth2/device/auth | OAuth 2.0 Device Authorization Endpoint
[**oauth2_token_exchange**](OAuth2Api.md#oauth2_token_exchange) | **POST** /oauth2/token | The OAuth 2.0 Token Endpoint
[**patch_o_auth2_client**](OAuth2Api.md#patch_o_auth2_client) | **PATCH** /admin/clients/{id} | Patch OAuth 2.0 Client
[**perform_o_auth2_device_verification_flow**](OAuth2Api.md#perform_o_auth2_device_verification_flow) | **GET** /oauth2/device/verify | OAuth 2.0 Device Verification Endpoint
[**reject_o_auth2_consent_request**](OAuth2Api.md#reject_o_auth2_consent_request) | **PUT** /admin/oauth2/auth/requests/consent/reject | Reject OAuth 2.0 Consent Request
[**reject_o_auth2_login_request**](OAuth2Api.md#reject_o_auth2_login_request) | **PUT** /admin/oauth2/auth/requests/login/reject | Reject OAuth 2.0 Login Request
[**reject_o_auth2_logout_request**](OAuth2Api.md#reject_o_auth2_logout_request) | **PUT** /admin/oauth2/auth/requests/logout/reject | Reject OAuth 2.0 Session Logout Request
[**revoke_o_auth2_consent_sessions**](OAuth2Api.md#revoke_o_auth2_consent_sessions) | **DELETE** /admin/oauth2/auth/sessions/consent | Revoke OAuth 2.0 Consent Sessions of a Subject
[**revoke_o_auth2_login_sessions**](OAuth2Api.md#revoke_o_auth2_login_sessions) | **DELETE** /admin/oauth2/auth/sessions/login | Revoke OAuth 2.0 Login Sessions by Subject or Session ID
[**revoke_o_auth2_token**](OAuth2Api.md#revoke_o_auth2_token) | **POST** /oauth2/revoke | Revoke OAuth 2.0 Access or Refresh Token
[**rotate_o_auth2_client_secret**](OAuth2Api.md#rotate_o_auth2_client_secret) | **POST** /admin/clients/{id}/secrets/rotate | Rotate OAuth 2.0 Client Secret
[**set_o_auth2_client**](OAuth2Api.md#set_o_auth2_client) | **PUT** /admin/clients/{id} | Set OAuth 2.0 Client
[**set_o_auth2_client_lifespans**](OAuth2Api.md#set_o_auth2_client_lifespans) | **PUT** /admin/clients/{id}/lifespans | Set OAuth 2.0 Client Token Lifespans
[**trust_o_auth2_jwt_grant_issuer**](OAuth2Api.md#trust_o_auth2_jwt_grant_issuer) | **POST** /admin/trust/grants/jwt-bearer/issuers | Trust OAuth2 JWT Bearer Grant Type Issuer


# **accept_o_auth2_consent_request**
> OAuth2RedirectTo accept_o_auth2_consent_request(consent_challenge, accept_o_auth2_consent_request=accept_o_auth2_consent_request)

Accept OAuth 2.0 Consent Request

After the end-user logged in, Ory redirects the browser to your consent UI with a `consent_challenge` query
parameter. The consent UI uses the challenge to fetch the consent request, asks the end-user whether the OAuth 2.0
client that started the flow may access resources on their behalf, and then accepts or rejects the request.

A consent challenge is valid until `ttl.login_consent_request` (30 minutes by default) after the authorization
request started. An expired challenge returns `401` with the error `request_unauthorized`, and an unknown challenge
returns `404`.

This endpoint tells Ory that the end-user authorized the OAuth 2.0 client. The request body contains the granted
scopes and audiences, session data for the tokens, and whether Ory should remember the consent for later requests.
The response contains the URL to redirect the browser to.

In Ory Network, the Ory Account Experience is the default consent UI.

### Example

* Bearer Authentication (oryAccessToken):

```python
import ory_client
from ory_client.models.accept_o_auth2_consent_request import AcceptOAuth2ConsentRequest
from ory_client.models.o_auth2_redirect_to import OAuth2RedirectTo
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

# Configure Bearer authorization: oryAccessToken
configuration = ory_client.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with ory_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ory_client.OAuth2Api(api_client)
    consent_challenge = 'Yiou_TZPgW3E8p3aL7zNJWM3AOCGkqL5IOETK9cUYuLArlTFuXnrjCeud7Zo38p-' # str | OAuth 2.0 Consent Request Challenge
    accept_o_auth2_consent_request = ory_client.AcceptOAuth2ConsentRequest() # AcceptOAuth2ConsentRequest |  (optional)

    try:
        # Accept OAuth 2.0 Consent Request
        api_response = api_instance.accept_o_auth2_consent_request(consent_challenge, accept_o_auth2_consent_request=accept_o_auth2_consent_request)
        print("The response of OAuth2Api->accept_o_auth2_consent_request:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OAuth2Api->accept_o_auth2_consent_request: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **consent_challenge** | **str**| OAuth 2.0 Consent Request Challenge | 
 **accept_o_auth2_consent_request** | [**AcceptOAuth2ConsentRequest**](AcceptOAuth2ConsentRequest.md)|  | [optional] 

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
**200** | OAuth 2.0 Redirect Browser To |  -  |
**400** | The request is invalid. |  -  |
**401** | The request is not authenticated, or its credentials are invalid. |  -  |
**404** | The requested resource does not exist. |  -  |
**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **accept_o_auth2_login_request**
> OAuth2RedirectTo accept_o_auth2_login_request(login_challenge, accept_o_auth2_login_request=accept_o_auth2_login_request)

Accept OAuth 2.0 Login Request

When an authorization code, hybrid, implicit, or device flow starts, Ory redirects the end-user's browser to your
login UI with a `login_challenge` query parameter. The login UI uses the challenge to fetch the login request,
authenticates the end-user, and then accepts or rejects the request.

A login challenge is valid until `ttl.login_consent_request` (30 minutes by default) after the authorization request
started. An expired challenge returns `401` with the error `request_unauthorized`, and an unknown challenge returns
`404`.

This endpoint tells Ory that the end-user authenticated. The request body contains the end-user's ID (`subject`)
and whether Ory should remember the login session in a browser cookie for later authorization requests. The
response contains the URL to redirect the browser to.

Ory remembers only the subject and the authentication time with a login session. When `skip` is `true`, send
`acr`, `amr`, `context`, and `force_subject_identifier` again; Ory doesn't reuse the values of earlier logins.

### Example

* Bearer Authentication (oryAccessToken):

```python
import ory_client
from ory_client.models.accept_o_auth2_login_request import AcceptOAuth2LoginRequest
from ory_client.models.o_auth2_redirect_to import OAuth2RedirectTo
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

# Configure Bearer authorization: oryAccessToken
configuration = ory_client.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with ory_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ory_client.OAuth2Api(api_client)
    login_challenge = 'GvF-I-LLmN7vHXkbvI29eI4gPsLSA2YC8ODmBOTJ9Wmqdw2moMTC_1DCPZWvdAl0' # str | OAuth 2.0 Login Request Challenge
    accept_o_auth2_login_request = ory_client.AcceptOAuth2LoginRequest() # AcceptOAuth2LoginRequest |  (optional)

    try:
        # Accept OAuth 2.0 Login Request
        api_response = api_instance.accept_o_auth2_login_request(login_challenge, accept_o_auth2_login_request=accept_o_auth2_login_request)
        print("The response of OAuth2Api->accept_o_auth2_login_request:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OAuth2Api->accept_o_auth2_login_request: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **login_challenge** | **str**| OAuth 2.0 Login Request Challenge | 
 **accept_o_auth2_login_request** | [**AcceptOAuth2LoginRequest**](AcceptOAuth2LoginRequest.md)|  | [optional] 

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
**200** | OAuth 2.0 Redirect Browser To |  -  |
**400** | The request is invalid. |  -  |
**401** | The request is not authenticated, or its credentials are invalid. |  -  |
**404** | The requested resource does not exist. |  -  |
**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **accept_o_auth2_logout_request**
> OAuth2RedirectTo accept_o_auth2_logout_request(logout_challenge)

Accept OAuth 2.0 Session Logout Request

Confirms a logout request. The response contains a `redirect_to` URL; redirect the browser there. When the browser
follows it, Ory ends the login session, notifies clients through OpenID Connect front-channel and back-channel
logout, and redirects the browser to the client's `post_logout_redirect_uri` or to the default post-logout URL.
The logout challenge stays valid until `expires_at`.

### Example

* Bearer Authentication (oryAccessToken):

```python
import ory_client
from ory_client.models.o_auth2_redirect_to import OAuth2RedirectTo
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

# Configure Bearer authorization: oryAccessToken
configuration = ory_client.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with ory_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ory_client.OAuth2Api(api_client)
    logout_challenge = 'KHlGmYy1En25m1UTuYwwdtIRFq8gHXcdxGDDH79POY220qMiZekUi_IvwVzl8pzK' # str | OAuth 2.0 Logout Request Challenge

    try:
        # Accept OAuth 2.0 Session Logout Request
        api_response = api_instance.accept_o_auth2_logout_request(logout_challenge)
        print("The response of OAuth2Api->accept_o_auth2_logout_request:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OAuth2Api->accept_o_auth2_logout_request: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **logout_challenge** | **str**| OAuth 2.0 Logout Request Challenge | 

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
**200** | OAuth 2.0 Redirect Browser To |  -  |
**401** | The request is not authenticated, or its credentials are invalid. |  -  |
**404** | The requested resource does not exist. |  -  |
**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **accept_user_code_request**
> OAuth2RedirectTo accept_user_code_request(device_challenge, accept_device_user_code_request=accept_device_user_code_request)

Accept OAuth 2.0 Device User Code Request

Checks the user code that the end-user entered in your device verification UI. If it belongs to an active device
authorization request, the response contains a `redirect_to` URL; redirect the browser there to continue with the
login and consent flow for the client that started the device authorization. Ory marks the user code as used when
that flow completes. An unknown or expired user code returns `400`.

### Example

* Bearer Authentication (oryAccessToken):

```python
import ory_client
from ory_client.models.accept_device_user_code_request import AcceptDeviceUserCodeRequest
from ory_client.models.o_auth2_redirect_to import OAuth2RedirectTo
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

# Configure Bearer authorization: oryAccessToken
configuration = ory_client.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with ory_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ory_client.OAuth2Api(api_client)
    device_challenge = 'gGrgELxqz78zfdC8Lyp7DgJwWyHFvsNn7F19t2ASbZX7XZGlavSN4UHI-vqJUVQH' # str | The `device_challenge` query parameter that Ory appended to the device verification URL.
    accept_device_user_code_request = ory_client.AcceptDeviceUserCodeRequest() # AcceptDeviceUserCodeRequest |  (optional)

    try:
        # Accept OAuth 2.0 Device User Code Request
        api_response = api_instance.accept_user_code_request(device_challenge, accept_device_user_code_request=accept_device_user_code_request)
        print("The response of OAuth2Api->accept_user_code_request:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OAuth2Api->accept_user_code_request: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **device_challenge** | **str**| The &#x60;device_challenge&#x60; query parameter that Ory appended to the device verification URL. | 
 **accept_device_user_code_request** | [**AcceptDeviceUserCodeRequest**](AcceptDeviceUserCodeRequest.md)|  | [optional] 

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
**200** | OAuth 2.0 Redirect Browser To |  -  |
**400** | The request is invalid. |  -  |
**401** | The request is not authenticated, or its credentials are invalid. |  -  |
**404** | The requested resource does not exist. |  -  |
**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_o_auth2_client**
> OAuth2Client create_o_auth2_client(o_auth2_client)

Create OAuth 2.0 Client

Create a new OAuth 2.0 client. If you pass `client_secret` the secret is used, otherwise a random secret
is generated. The secret is echoed in the response. It is not possible to retrieve it later on.

The response also contains a registration access token for the OpenID Connect Dynamic Client Registration
endpoints. If a client with the same ID exists, or was deleted a short time ago, the request fails with `409`.

### Example

* Bearer Authentication (oryAccessToken):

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

# Configure Bearer authorization: oryAccessToken
configuration = ory_client.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with ory_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ory_client.OAuth2Api(api_client)
    o_auth2_client = ory_client.OAuth2Client() # OAuth2Client | OAuth 2.0 Client Request Body

    try:
        # Create OAuth 2.0 Client
        api_response = api_instance.create_o_auth2_client(o_auth2_client)
        print("The response of OAuth2Api->create_o_auth2_client:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OAuth2Api->create_o_auth2_client: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **o_auth2_client** | [**OAuth2Client**](OAuth2Client.md)| OAuth 2.0 Client Request Body | 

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
**201** | OAuth 2.0 Client |  -  |
**400** | The request is invalid. |  -  |
**409** | The request conflicts with an existing resource. |  -  |
**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_o_auth2_client**
> delete_o_auth2_client(id, client_id=client_id)

Delete OAuth 2.0 Client

Deletes an OAuth 2.0 client and the data that belongs to it, such as its tokens and consent sessions. Deleting
a client that does not exist fails with `404`. The client ID stays reserved for a short time after the deletion;
creating a client with that ID during this time fails with `409`.

### Example

* Bearer Authentication (oryAccessToken):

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

# Configure Bearer authorization: oryAccessToken
configuration = ory_client.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with ory_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ory_client.OAuth2Api(api_client)
    id = 'f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c' # str | The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to `-` and send the ID in the `client_id` query parameter.
    client_id = 'https://app.example.com/oauth2/client-metadata.json' # str | The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the `id` path parameter to `-` and send the client ID in this parameter. If you set `id` to another value, both must name the same client, or the request fails with `400`. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: `client_id=https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json` (optional)

    try:
        # Delete OAuth 2.0 Client
        api_instance.delete_o_auth2_client(id, client_id=client_id)
    except Exception as e:
        print("Exception when calling OAuth2Api->delete_o_auth2_client: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**| The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to &#x60;-&#x60; and send the ID in the &#x60;client_id&#x60; query parameter. | 
 **client_id** | **str**| The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the &#x60;id&#x60; path parameter to &#x60;-&#x60; and send the client ID in this parameter. If you set &#x60;id&#x60; to another value, both must name the same client, or the request fails with &#x60;400&#x60;. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: &#x60;client_id&#x3D;https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json&#x60; | [optional] 

### Return type

void (empty response body)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | The request succeeded. The response has no body. |  -  |
**400** | The request is invalid. |  -  |
**404** | The requested resource does not exist. |  -  |
**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_o_auth2_token**
> delete_o_auth2_token(client_id)

Delete All Access Tokens of an OAuth 2.0 Client

Deletes all access tokens issued to the OAuth 2.0 client. Refresh tokens are not deleted, so the client can still
use them to get new access tokens. To revoke a client's tokens completely, revoke its refresh tokens or its consent
sessions. JWT access tokens remain valid for resource servers that verify them without introspection until they
expire. The endpoint returns status 204 even if the client has no access tokens.

### Example

* Bearer Authentication (oryAccessToken):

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

# Configure Bearer authorization: oryAccessToken
configuration = ory_client.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with ory_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ory_client.OAuth2Api(api_client)
    client_id = 'f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c' # str | OAuth 2.0 Client ID

    try:
        # Delete All Access Tokens of an OAuth 2.0 Client
        api_instance.delete_o_auth2_token(client_id)
    except Exception as e:
        print("Exception when calling OAuth2Api->delete_o_auth2_token: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **client_id** | **str**| OAuth 2.0 Client ID | 

### Return type

void (empty response body)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | The request succeeded. The response has no body. |  -  |
**400** | The request is invalid. |  -  |
**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_rotated_o_auth2_client_secrets**
> OAuth2Client delete_rotated_o_auth2_client_secrets(id, client_id=client_id)

Delete Rotated OAuth 2.0 Client Secrets

Removes all rotated secrets from an OAuth 2.0 client. This should be called after all services
have been updated to use the new secret and the old secrets are no longer needed.

Only clients that use the `client_secret_basic` or `client_secret_post` authentication method have rotated
secrets; for other clients, the request fails with `400`.

### Example

* Bearer Authentication (oryAccessToken):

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

# Configure Bearer authorization: oryAccessToken
configuration = ory_client.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with ory_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ory_client.OAuth2Api(api_client)
    id = 'f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c' # str | The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to `-` and send the ID in the `client_id` query parameter.
    client_id = 'https://app.example.com/oauth2/client-metadata.json' # str | The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the `id` path parameter to `-` and send the client ID in this parameter. If you set `id` to another value, both must name the same client, or the request fails with `400`. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: `client_id=https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json` (optional)

    try:
        # Delete Rotated OAuth 2.0 Client Secrets
        api_response = api_instance.delete_rotated_o_auth2_client_secrets(id, client_id=client_id)
        print("The response of OAuth2Api->delete_rotated_o_auth2_client_secrets:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OAuth2Api->delete_rotated_o_auth2_client_secrets: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**| The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to &#x60;-&#x60; and send the ID in the &#x60;client_id&#x60; query parameter. | 
 **client_id** | **str**| The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the &#x60;id&#x60; path parameter to &#x60;-&#x60; and send the client ID in this parameter. If you set &#x60;id&#x60; to another value, both must name the same client, or the request fails with &#x60;400&#x60;. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: &#x60;client_id&#x3D;https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json&#x60; | [optional] 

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
**200** | OAuth 2.0 Client |  -  |
**400** | The request is invalid. |  -  |
**404** | The requested resource does not exist. |  -  |
**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_trusted_o_auth2_jwt_grant_issuer**
> delete_trusted_o_auth2_jwt_grant_issuer(id)

Delete Trusted OAuth2 JWT Bearer Grant Type Issuer

Use this endpoint to delete a trust relationship of the JWT bearer grant. The ID is the one returned when you
created the trust relationship.

### Example

* Bearer Authentication (oryAccessToken):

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

# Configure Bearer authorization: oryAccessToken
configuration = ory_client.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with ory_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ory_client.OAuth2Api(api_client)
    id = 'c7e2a9d4-5b1f-4e8a-a3c6-9d0b2f4e6a81' # str | The ID of the trust relationship.

    try:
        # Delete Trusted OAuth2 JWT Bearer Grant Type Issuer
        api_instance.delete_trusted_o_auth2_jwt_grant_issuer(id)
    except Exception as e:
        print("Exception when calling OAuth2Api->delete_trusted_o_auth2_jwt_grant_issuer: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**| The ID of the trust relationship. | 

### Return type

void (empty response body)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | The request succeeded. The response has no body. |  -  |
**400** | The request is invalid. |  -  |
**404** | The requested resource does not exist. |  -  |
**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_o_auth2_client**
> OAuth2Client get_o_auth2_client(id, client_id=client_id)

Get an OAuth 2.0 Client

Get an OAuth 2.0 client by its ID. This endpoint never returns the client secret.

### Example

* Bearer Authentication (oryAccessToken):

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

# Configure Bearer authorization: oryAccessToken
configuration = ory_client.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with ory_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ory_client.OAuth2Api(api_client)
    id = 'f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c' # str | The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to `-` and send the ID in the `client_id` query parameter.
    client_id = 'https://app.example.com/oauth2/client-metadata.json' # str | The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the `id` path parameter to `-` and send the client ID in this parameter. If you set `id` to another value, both must name the same client, or the request fails with `400`. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: `client_id=https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json` (optional)

    try:
        # Get an OAuth 2.0 Client
        api_response = api_instance.get_o_auth2_client(id, client_id=client_id)
        print("The response of OAuth2Api->get_o_auth2_client:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OAuth2Api->get_o_auth2_client: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**| The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to &#x60;-&#x60; and send the ID in the &#x60;client_id&#x60; query parameter. | 
 **client_id** | **str**| The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the &#x60;id&#x60; path parameter to &#x60;-&#x60; and send the client ID in this parameter. If you set &#x60;id&#x60; to another value, both must name the same client, or the request fails with &#x60;400&#x60;. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: &#x60;client_id&#x3D;https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json&#x60; | [optional] 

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
**200** | OAuth 2.0 Client |  -  |
**400** | The request is invalid. |  -  |
**404** | The requested resource does not exist. |  -  |
**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_o_auth2_consent_request**
> OAuth2ConsentRequest get_o_auth2_consent_request(consent_challenge)

Get OAuth 2.0 Consent Request

After the end-user logged in, Ory redirects the browser to your consent UI with a `consent_challenge` query
parameter. The consent UI uses the challenge to fetch the consent request, asks the end-user whether the OAuth 2.0
client that started the flow may access resources on their behalf, and then accepts or rejects the request.

A consent challenge is valid until `ttl.login_consent_request` (30 minutes by default) after the authorization
request started. An expired challenge returns `401` with the error `request_unauthorized`, and an unknown challenge
returns `404`.

In Ory Network, the Ory Account Experience is the default consent UI.

### Example

* Bearer Authentication (oryAccessToken):

```python
import ory_client
from ory_client.models.o_auth2_consent_request import OAuth2ConsentRequest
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

# Configure Bearer authorization: oryAccessToken
configuration = ory_client.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with ory_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ory_client.OAuth2Api(api_client)
    consent_challenge = 'Yiou_TZPgW3E8p3aL7zNJWM3AOCGkqL5IOETK9cUYuLArlTFuXnrjCeud7Zo38p-' # str | OAuth 2.0 Consent Request Challenge

    try:
        # Get OAuth 2.0 Consent Request
        api_response = api_instance.get_o_auth2_consent_request(consent_challenge)
        print("The response of OAuth2Api->get_o_auth2_consent_request:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OAuth2Api->get_o_auth2_consent_request: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **consent_challenge** | **str**| OAuth 2.0 Consent Request Challenge | 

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
**200** | Contains information on an ongoing consent request. |  -  |
**400** | The request is invalid. |  -  |
**401** | The request is not authenticated, or its credentials are invalid. |  -  |
**404** | The requested resource does not exist. |  -  |
**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_o_auth2_login_request**
> OAuth2LoginRequest get_o_auth2_login_request(login_challenge)

Get OAuth 2.0 Login Request

When an authorization code, hybrid, implicit, or device flow starts, Ory redirects the end-user's browser to your
login UI with a `login_challenge` query parameter. The login UI uses the challenge to fetch the login request,
authenticates the end-user, and then accepts or rejects the request.

A login challenge is valid until `ttl.login_consent_request` (30 minutes by default) after the authorization request
started. An expired challenge returns `401` with the error `request_unauthorized`, and an unknown challenge returns
`404`.

In Ory Network, the Ory Account Experience is the default login UI.

### Example

* Bearer Authentication (oryAccessToken):

```python
import ory_client
from ory_client.models.o_auth2_login_request import OAuth2LoginRequest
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

# Configure Bearer authorization: oryAccessToken
configuration = ory_client.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with ory_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ory_client.OAuth2Api(api_client)
    login_challenge = 'GvF-I-LLmN7vHXkbvI29eI4gPsLSA2YC8ODmBOTJ9Wmqdw2moMTC_1DCPZWvdAl0' # str | OAuth 2.0 Login Request Challenge

    try:
        # Get OAuth 2.0 Login Request
        api_response = api_instance.get_o_auth2_login_request(login_challenge)
        print("The response of OAuth2Api->get_o_auth2_login_request:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OAuth2Api->get_o_auth2_login_request: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **login_challenge** | **str**| OAuth 2.0 Login Request Challenge | 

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
**200** | Contains information on an ongoing login request. |  -  |
**400** | The request is invalid. |  -  |
**401** | The request is not authenticated, or its credentials are invalid. |  -  |
**404** | The requested resource does not exist. |  -  |
**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_o_auth2_logout_request**
> OAuth2LogoutRequest get_o_auth2_logout_request(logout_challenge)

Get OAuth 2.0 Session Logout Request

Returns the logout request identified by the `logout_challenge` query parameter that Ory appended to the URL of
your logout UI. Use it to show the end-user which session ends and which client asked for it.

### Example

* Bearer Authentication (oryAccessToken):

```python
import ory_client
from ory_client.models.o_auth2_logout_request import OAuth2LogoutRequest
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

# Configure Bearer authorization: oryAccessToken
configuration = ory_client.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with ory_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ory_client.OAuth2Api(api_client)
    logout_challenge = 'KHlGmYy1En25m1UTuYwwdtIRFq8gHXcdxGDDH79POY220qMiZekUi_IvwVzl8pzK' # str | OAuth 2.0 Logout Request Challenge

    try:
        # Get OAuth 2.0 Session Logout Request
        api_response = api_instance.get_o_auth2_logout_request(logout_challenge)
        print("The response of OAuth2Api->get_o_auth2_logout_request:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OAuth2Api->get_o_auth2_logout_request: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **logout_challenge** | **str**| OAuth 2.0 Logout Request Challenge | 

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
**200** | Contains information about an ongoing logout request. |  -  |
**401** | The request is not authenticated, or its credentials are invalid. |  -  |
**404** | The requested resource does not exist. |  -  |
**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_trusted_o_auth2_jwt_grant_issuer**
> TrustedOAuth2JwtGrantIssuer get_trusted_o_auth2_jwt_grant_issuer(id)

Get Trusted OAuth2 JWT Bearer Grant Type Issuer

Use this endpoint to get a trust relationship of the JWT bearer grant. The ID is the one returned when you created
the trust relationship.

### Example

* Bearer Authentication (oryAccessToken):

```python
import ory_client
from ory_client.models.trusted_o_auth2_jwt_grant_issuer import TrustedOAuth2JwtGrantIssuer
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

# Configure Bearer authorization: oryAccessToken
configuration = ory_client.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with ory_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ory_client.OAuth2Api(api_client)
    id = 'c7e2a9d4-5b1f-4e8a-a3c6-9d0b2f4e6a81' # str | The ID of the trust relationship.

    try:
        # Get Trusted OAuth2 JWT Bearer Grant Type Issuer
        api_response = api_instance.get_trusted_o_auth2_jwt_grant_issuer(id)
        print("The response of OAuth2Api->get_trusted_o_auth2_jwt_grant_issuer:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OAuth2Api->get_trusted_o_auth2_jwt_grant_issuer: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**| The ID of the trust relationship. | 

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
**200** | OAuth2 JWT Bearer Grant Type Issuer Trust Relationship |  -  |
**400** | The request is invalid. |  -  |
**404** | The requested resource does not exist. |  -  |
**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **introspect_o_auth2_token**
> IntrospectedOAuth2Token introspect_o_auth2_token(token, scope=scope, token_type_hint=token_type_hint)

Introspect OAuth2 Access and Refresh Tokens

Checks whether an access or refresh token is active, that is, neither expired nor revoked, and returns its
metadata. An inactive or unknown token returns status 200 with `{"active": false}`. You can add data to the `ext`
field by setting `session.access_token` when you accept the consent request.

### Example

* Bearer Authentication (oryAccessToken):

```python
import ory_client
from ory_client.models.introspected_o_auth2_token import IntrospectedOAuth2Token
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

# Configure Bearer authorization: oryAccessToken
configuration = ory_client.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with ory_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ory_client.OAuth2Api(api_client)
    token = 'token_example' # str | The string value of the token. For access tokens, this is the \\\"access_token\\\" value returned from the token endpoint defined in OAuth 2.0. For refresh tokens, this is the \\\"refresh_token\\\" value returned.
    scope = 'scope_example' # str | Space-delimited scopes that the token must have. If the token lacks any of them, `active` is `false`. (optional)
    token_type_hint = 'token_type_hint_example' # str | The type of the token, `access_token` or `refresh_token`. The server uses it to look up the token faster and still introspects a token of the other type. (optional)

    try:
        # Introspect OAuth2 Access and Refresh Tokens
        api_response = api_instance.introspect_o_auth2_token(token, scope=scope, token_type_hint=token_type_hint)
        print("The response of OAuth2Api->introspect_o_auth2_token:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OAuth2Api->introspect_o_auth2_token: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **token** | **str**| The string value of the token. For access tokens, this is the \\\&quot;access_token\\\&quot; value returned from the token endpoint defined in OAuth 2.0. For refresh tokens, this is the \\\&quot;refresh_token\\\&quot; value returned. | 
 **scope** | **str**| Space-delimited scopes that the token must have. If the token lacks any of them, &#x60;active&#x60; is &#x60;false&#x60;. | [optional] 
 **token_type_hint** | **str**| The type of the token, &#x60;access_token&#x60; or &#x60;refresh_token&#x60;. The server uses it to look up the token faster and still introspects a token of the other type. | [optional] 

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
**200** | The session data of an access or refresh token as specified by [IETF RFC 7662](https://tools.ietf.org/html/rfc7662). |  -  |
**400** | The request is invalid. |  -  |
**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_o_auth2_clients**
> List[OAuth2Client] list_o_auth2_clients(page_size=page_size, page_token=page_token, client_name=client_name, owner=owner)

List OAuth 2.0 Clients

Lists the OAuth 2.0 clients, ordered by client ID. The response never includes client secrets.

The list is paginated: it returns up to `page_size` clients, 100 by default and at most 500. Follow the `next`
link in the `Link` response header to get the next page.

### Example

* Bearer Authentication (oryAccessToken):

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

# Configure Bearer authorization: oryAccessToken
configuration = ory_client.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with ory_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ory_client.OAuth2Api(api_client)
    page_size = 100 # int | The number of items per page. Values above the maximum are reduced to the maximum. For details on pagination, see the [pagination documentation](https://www.ory.com/docs/ecosystem/api-design#pagination). (optional) (default to 100)
    page_token = 'page_token_example' # str | The `page_token` of the `next` link in the `Link` header of the previous page. Omit it to get the first page. (optional)
    client_name = 'Example App' # str | Only return clients whose `client_name` is exactly this value.  URL-encoded in the query: `client_name=Example%20App` (optional)
    owner = 'example-org' # str | Only return clients whose `owner` is exactly this value. (optional)

    try:
        # List OAuth 2.0 Clients
        api_response = api_instance.list_o_auth2_clients(page_size=page_size, page_token=page_token, client_name=client_name, owner=owner)
        print("The response of OAuth2Api->list_o_auth2_clients:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OAuth2Api->list_o_auth2_clients: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page_size** | **int**| The number of items per page. Values above the maximum are reduced to the maximum. For details on pagination, see the [pagination documentation](https://www.ory.com/docs/ecosystem/api-design#pagination). | [optional] [default to 100]
 **page_token** | **str**| The &#x60;page_token&#x60; of the &#x60;next&#x60; link in the &#x60;Link&#x60; header of the previous page. Omit it to get the first page. | [optional] 
 **client_name** | **str**| Only return clients whose &#x60;client_name&#x60; is exactly this value.  URL-encoded in the query: &#x60;client_name&#x3D;Example%20App&#x60; | [optional] 
 **owner** | **str**| Only return clients whose &#x60;owner&#x60; is exactly this value. | [optional] 

### Return type

[**List[OAuth2Client]**](OAuth2Client.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Paginated OAuth2 Client List Response |  * link - Links to the first page and, except on the last page, to the next page. For example, for the client list:  &lt;/admin/clients?page_size&#x3D;50&amp;page_token&#x3D;...&gt;; rel&#x3D;\&quot;first\&quot;,&lt;/admin/clients?page_size&#x3D;50&amp;page_token&#x3D;...&gt;; rel&#x3D;\&quot;next\&quot;  To get the next page, request the &#x60;next&#x60; link or pass its &#x60;page_token&#x60;. <br>  |
**400** | The request is invalid. |  -  |
**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_o_auth2_consent_sessions**
> List[OAuth2ConsentSession] list_o_auth2_consent_sessions(subject, page_size=page_size, page_token=page_token, login_session_id=login_session_id)

List OAuth 2.0 Consent Sessions of a Subject

This endpoint lists the consent sessions that a subject granted, with the client and the granted scopes and
audiences. The list includes consent sessions granted without `remember`. It excludes authorizations in which
consent was skipped, consent sessions whose `remember_for` has elapsed, and consent sessions of deleted clients.
If the subject is unknown or has not granted any consent yet, the endpoint returns an empty JSON array.

The results are paginated: follow the `next` link in the `Link` header until it is absent. A page can contain
fewer items than `page_size`.

### Example

* Bearer Authentication (oryAccessToken):

```python
import ory_client
from ory_client.models.o_auth2_consent_session import OAuth2ConsentSession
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

# Configure Bearer authorization: oryAccessToken
configuration = ory_client.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with ory_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ory_client.OAuth2Api(api_client)
    subject = 'd7ef54b1-ec15-46e6-bccb-524b82c035e6' # str | The subject to list the consent sessions for.
    page_size = 100 # int | The number of items per page. Values above the maximum are reduced to the maximum. For details on pagination, see the [pagination documentation](https://www.ory.com/docs/ecosystem/api-design#pagination). (optional) (default to 100)
    page_token = 'page_token_example' # str | The `page_token` of the `next` link in the `Link` header of the previous page. Omit it to get the first page. (optional)
    login_session_id = '3f1b5d7e-9a2c-4b6d-8e0f-1a3c5e7b9d2f' # str | The login session id to list the consent sessions for. (optional)

    try:
        # List OAuth 2.0 Consent Sessions of a Subject
        api_response = api_instance.list_o_auth2_consent_sessions(subject, page_size=page_size, page_token=page_token, login_session_id=login_session_id)
        print("The response of OAuth2Api->list_o_auth2_consent_sessions:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OAuth2Api->list_o_auth2_consent_sessions: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **subject** | **str**| The subject to list the consent sessions for. | 
 **page_size** | **int**| The number of items per page. Values above the maximum are reduced to the maximum. For details on pagination, see the [pagination documentation](https://www.ory.com/docs/ecosystem/api-design#pagination). | [optional] [default to 100]
 **page_token** | **str**| The &#x60;page_token&#x60; of the &#x60;next&#x60; link in the &#x60;Link&#x60; header of the previous page. Omit it to get the first page. | [optional] 
 **login_session_id** | **str**| The login session id to list the consent sessions for. | [optional] 

### Return type

[**List[OAuth2ConsentSession]**](OAuth2ConsentSession.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Paginated OAuth 2.0 Consent Session List Response |  * link - Links to the first page and, except on the last page, to the next page. For example, for the client list:  &lt;/admin/clients?page_size&#x3D;50&amp;page_token&#x3D;...&gt;; rel&#x3D;\&quot;first\&quot;,&lt;/admin/clients?page_size&#x3D;50&amp;page_token&#x3D;...&gt;; rel&#x3D;\&quot;next\&quot;  To get the next page, request the &#x60;next&#x60; link or pass its &#x60;page_token&#x60;. <br>  |
**400** | The request is invalid. |  -  |
**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_trusted_o_auth2_jwt_grant_issuers**
> List[TrustedOAuth2JwtGrantIssuer] list_trusted_o_auth2_jwt_grant_issuers(page_size=page_size, page_token=page_token, issuer=issuer)

List Trusted OAuth2 JWT Bearer Grant Type Issuers

Use this endpoint to list the trust relationships of the JWT bearer grant, including expired ones, which stay until
you delete them. The list is paginated: follow the `next` link in the `Link` response header to get the next page.

### Example

* Bearer Authentication (oryAccessToken):

```python
import ory_client
from ory_client.models.trusted_o_auth2_jwt_grant_issuer import TrustedOAuth2JwtGrantIssuer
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

# Configure Bearer authorization: oryAccessToken
configuration = ory_client.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with ory_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ory_client.OAuth2Api(api_client)
    page_size = 100 # int | The number of items per page. Values above the maximum are reduced to the maximum. For details on pagination, see the [pagination documentation](https://www.ory.com/docs/ecosystem/api-design#pagination). (optional) (default to 100)
    page_token = 'page_token_example' # str | The `page_token` of the `next` link in the `Link` header of the previous page. Omit it to get the first page. (optional)
    issuer = 'https://jwt-idp.example.com' # str | If set, only trust relationships with this issuer are returned.  URL-encoded in the query: `issuer=https%3A%2F%2Fjwt-idp.example.com` (optional)

    try:
        # List Trusted OAuth2 JWT Bearer Grant Type Issuers
        api_response = api_instance.list_trusted_o_auth2_jwt_grant_issuers(page_size=page_size, page_token=page_token, issuer=issuer)
        print("The response of OAuth2Api->list_trusted_o_auth2_jwt_grant_issuers:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OAuth2Api->list_trusted_o_auth2_jwt_grant_issuers: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page_size** | **int**| The number of items per page. Values above the maximum are reduced to the maximum. For details on pagination, see the [pagination documentation](https://www.ory.com/docs/ecosystem/api-design#pagination). | [optional] [default to 100]
 **page_token** | **str**| The &#x60;page_token&#x60; of the &#x60;next&#x60; link in the &#x60;Link&#x60; header of the previous page. Omit it to get the first page. | [optional] 
 **issuer** | **str**| If set, only trust relationships with this issuer are returned.  URL-encoded in the query: &#x60;issuer&#x3D;https%3A%2F%2Fjwt-idp.example.com&#x60; | [optional] 

### Return type

[**List[TrustedOAuth2JwtGrantIssuer]**](TrustedOAuth2JwtGrantIssuer.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Paginated Trust Relationship List Response |  * link - Links to the first page and, except on the last page, to the next page. For example, for the client list:  &lt;/admin/clients?page_size&#x3D;50&amp;page_token&#x3D;...&gt;; rel&#x3D;\&quot;first\&quot;,&lt;/admin/clients?page_size&#x3D;50&amp;page_token&#x3D;...&gt;; rel&#x3D;\&quot;next\&quot;  To get the next page, request the &#x60;next&#x60; link or pass its &#x60;page_token&#x60;. <br>  |
**400** | The request is invalid. |  -  |
**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **o_auth2_authorize**
> str o_auth2_authorize(resource=resource, response_type=response_type, client_id=client_id, redirect_uri=redirect_uri, scope=scope, state=state, nonce=nonce, code_challenge=code_challenge, code_challenge_method=code_challenge_method, response_mode=response_mode, audience=audience, prompt=prompt, max_age=max_age, id_token_hint=id_token_hint, login_hint=login_hint, acr_values=acr_values, ui_locales=ui_locales, display=display, request=request, request_uri=request_uri, identity_schema=identity_schema)

OAuth 2.0 Authorize Endpoint

Use an OAuth 2.0 and OpenID Connect library for your programming language instead of the Ory SDK to call this
endpoint. You can find libraries at https://oauth.net/code/. The SDK includes this endpoint only for technical
reasons.

Errors are returned to the client's `redirect_uri` as `error` and `error_description` parameters. If the request
has no valid redirect URI, the end-user is redirected to the error UI instead. The endpoint also accepts the
parameters as a form-encoded POST request.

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
    api_instance = ory_client.OAuth2Api(api_client)
    resource = ['[\"https://api.example.com\"]'] # List[str] | An RFC 8707 resource indicator, repeated for several resources. When resource indicators are enabled (`feature_flags.resource_indicators_enabled`), each value must be an absolute URI without a fragment that exactly matches an entry in the client's `audience` list; otherwise, the request fails with `invalid_target`. The consent request lists the requested resources. When resource indicators are disabled, the parameter is ignored.  URL-encoded in the query: `resource=https%3A%2F%2Fapi.example.com` (optional)
    response_type = 'code' # str | The response type determines the flow. Required. `code` starts the authorization code flow. The values `id_token`, `token`, and their space-delimited combinations with `code` start the implicit and hybrid flows, which require the client to have the `implicit` grant type. (optional)
    client_id = 'f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c' # str | The ID of the OAuth 2.0 client. Required. (optional)
    redirect_uri = 'https://app.example.com/oauth2/callback' # str | The URL to send the authorization response to. It must exactly match one of the client's `redirect_uris`. Required for OpenID Connect requests and for clients with more than one redirect URI. A loopback redirect URI (`http://127.0.0.1` or `http://[::1]`) matches any port.  URL-encoded in the query: `redirect_uri=https%3A%2F%2Fapp.example.com%2Foauth2%2Fcallback` (optional)
    scope = 'openid offline_access' # str | The space-delimited scopes the client requests. Each scope must be allowed for the client. `openid` makes the request an OpenID Connect request, and `offline_access` or `offline` requests a refresh token.  URL-encoded in the query: `scope=openid%20offline_access` (optional)
    state = 'af0ifjsldkj' # str | An opaque value that the authorization response returns unchanged, to protect against cross-site request forgery. Required. It must be at least 8 characters long. (optional)
    nonce = 'n-0S6_WzA2Mj' # str | A value that the ID token returns unchanged, to protect against replay attacks. Required for the implicit and hybrid flows that return an ID token. It must be at least 8 characters long. (optional)
    code_challenge = 'mDapWxPQskVIZyQvWwTeLPJ040lc5ffVvyNOCDaFKfU' # str | The PKCE code challenge (RFC 7636), derived from the `code_verifier` that the client sends to the token endpoint. With `S256`, it is the SHA-256 hash of the verifier, base64url-encoded without padding. With `plain`, it is the verifier itself. Required when the server or the client enforces PKCE. (optional)
    code_challenge_method = 'S256' # str | The PKCE code challenge method. Use `S256`. `plain` works only if the server allows it, as `code_challenge_methods_supported` in the discovery document shows. (optional)
    response_mode = 'query' # str | How the authorization response is returned to the redirect URI: `query`, `fragment`, or `form_post`. The default is `query` for `response_type=code` and `fragment` for all other response types. (optional)
    audience = 'https://api.example.com' # str | The audiences the client requests for the access token, space-delimited or as a repeated parameter. Each audience must match an entry in the client's `audience` list. A URL also matches an entry with the same scheme and host whose path is a prefix of its path.  URL-encoded in the query: `audience=https%3A%2F%2Fapi.example.com` (optional)
    prompt = 'login' # str | Space-delimited values that control the login and consent screens: `none` fails instead of showing a screen, `login` and `select_account` show the login screen even if the end-user is logged in, `consent` shows the consent screen even if the end-user consented before, and `registration` shows the registration screen instead of the login screen if a registration URL is configured. (optional)
    max_age = 3600 # int | The maximum time in seconds since the end-user last authenticated. If it is older, the end-user must log in again. (optional)
    id_token_hint = 'eyJhbGciOiJSUzI1NiIsImtpZCI6ImIyYjZj…' # str | A previously issued ID token of the end-user. If the end-user is logged in as another subject, the request fails with `login_required`. (optional)
    login_hint = 'jane.doe@example.com' # str | A hint about the end-user's login identifier, such as an email address. The login UI receives it in the login request's `oidc_context`.  URL-encoded in the query: `login_hint=jane.doe%40example.com` (optional)
    acr_values = 'aal2' # str | Space-delimited Authentication Context Class Reference values that the client requests, in order of preference. The login UI receives them in the login request's `oidc_context`. (optional)
    ui_locales = 'de-DE en' # str | The end-user's preferred languages for the login and consent screens, as space-delimited BCP 47 language tags in order of preference. The login UI receives them in the login request's `oidc_context`.  URL-encoded in the query: `ui_locales=de-DE%20en` (optional)
    display = 'page' # str | How the login and consent screens are displayed: `page`, `popup`, `touch`, or `wap`. The login UI receives it in the login request's `oidc_context`. (optional)
    request = 'eyJhbGciOiJSUzI1NiIsImtpZCI6ImMxZTNh…' # str | A request object (OpenID Connect Core 1.0, Section 6): a JWT whose claims are authorization request parameters. Its claims override the query parameters of the same name. It is used only if `scope` in the query contains `openid`, and the client must have `jwks` or `jwks_uri` set. It must be signed with the client's key using RS256, RS384, RS512, PS256, PS384, PS512, ES256, ES384, ES512, ML-DSA-44, ML-DSA-65, or ML-DSA-87, or the algorithm in the client's `request_object_signing_alg`. A build with the FIPS 140-3 Go Cryptographic Module v1.0.0 does not support ML-DSA. `none` is accepted for unsigned request objects. (optional)
    request_uri = 'https://app.example.com/oauth2/request.jwt' # str | The URL of a request object, which Ory fetches. It must be one of the client's `request_uris`, and it is used only if `scope` contains `openid`.  URL-encoded in the query: `request_uri=https%3A%2F%2Fapp.example.com%2Foauth2%2Frequest.jwt` (optional)
    identity_schema = 'customer' # str | The ID of the identity schema to use on the login or registration screen. It is passed to the login UI. (optional)

    try:
        # OAuth 2.0 Authorize Endpoint
        api_response = api_instance.o_auth2_authorize(resource=resource, response_type=response_type, client_id=client_id, redirect_uri=redirect_uri, scope=scope, state=state, nonce=nonce, code_challenge=code_challenge, code_challenge_method=code_challenge_method, response_mode=response_mode, audience=audience, prompt=prompt, max_age=max_age, id_token_hint=id_token_hint, login_hint=login_hint, acr_values=acr_values, ui_locales=ui_locales, display=display, request=request, request_uri=request_uri, identity_schema=identity_schema)
        print("The response of OAuth2Api->o_auth2_authorize:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OAuth2Api->o_auth2_authorize: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **resource** | [**List[str]**](str.md)| An RFC 8707 resource indicator, repeated for several resources. When resource indicators are enabled (&#x60;feature_flags.resource_indicators_enabled&#x60;), each value must be an absolute URI without a fragment that exactly matches an entry in the client&#39;s &#x60;audience&#x60; list; otherwise, the request fails with &#x60;invalid_target&#x60;. The consent request lists the requested resources. When resource indicators are disabled, the parameter is ignored.  URL-encoded in the query: &#x60;resource&#x3D;https%3A%2F%2Fapi.example.com&#x60; | [optional] 
 **response_type** | **str**| The response type determines the flow. Required. &#x60;code&#x60; starts the authorization code flow. The values &#x60;id_token&#x60;, &#x60;token&#x60;, and their space-delimited combinations with &#x60;code&#x60; start the implicit and hybrid flows, which require the client to have the &#x60;implicit&#x60; grant type. | [optional] 
 **client_id** | **str**| The ID of the OAuth 2.0 client. Required. | [optional] 
 **redirect_uri** | **str**| The URL to send the authorization response to. It must exactly match one of the client&#39;s &#x60;redirect_uris&#x60;. Required for OpenID Connect requests and for clients with more than one redirect URI. A loopback redirect URI (&#x60;http://127.0.0.1&#x60; or &#x60;http://[::1]&#x60;) matches any port.  URL-encoded in the query: &#x60;redirect_uri&#x3D;https%3A%2F%2Fapp.example.com%2Foauth2%2Fcallback&#x60; | [optional] 
 **scope** | **str**| The space-delimited scopes the client requests. Each scope must be allowed for the client. &#x60;openid&#x60; makes the request an OpenID Connect request, and &#x60;offline_access&#x60; or &#x60;offline&#x60; requests a refresh token.  URL-encoded in the query: &#x60;scope&#x3D;openid%20offline_access&#x60; | [optional] 
 **state** | **str**| An opaque value that the authorization response returns unchanged, to protect against cross-site request forgery. Required. It must be at least 8 characters long. | [optional] 
 **nonce** | **str**| A value that the ID token returns unchanged, to protect against replay attacks. Required for the implicit and hybrid flows that return an ID token. It must be at least 8 characters long. | [optional] 
 **code_challenge** | **str**| The PKCE code challenge (RFC 7636), derived from the &#x60;code_verifier&#x60; that the client sends to the token endpoint. With &#x60;S256&#x60;, it is the SHA-256 hash of the verifier, base64url-encoded without padding. With &#x60;plain&#x60;, it is the verifier itself. Required when the server or the client enforces PKCE. | [optional] 
 **code_challenge_method** | **str**| The PKCE code challenge method. Use &#x60;S256&#x60;. &#x60;plain&#x60; works only if the server allows it, as &#x60;code_challenge_methods_supported&#x60; in the discovery document shows. | [optional] 
 **response_mode** | **str**| How the authorization response is returned to the redirect URI: &#x60;query&#x60;, &#x60;fragment&#x60;, or &#x60;form_post&#x60;. The default is &#x60;query&#x60; for &#x60;response_type&#x3D;code&#x60; and &#x60;fragment&#x60; for all other response types. | [optional] 
 **audience** | **str**| The audiences the client requests for the access token, space-delimited or as a repeated parameter. Each audience must match an entry in the client&#39;s &#x60;audience&#x60; list. A URL also matches an entry with the same scheme and host whose path is a prefix of its path.  URL-encoded in the query: &#x60;audience&#x3D;https%3A%2F%2Fapi.example.com&#x60; | [optional] 
 **prompt** | **str**| Space-delimited values that control the login and consent screens: &#x60;none&#x60; fails instead of showing a screen, &#x60;login&#x60; and &#x60;select_account&#x60; show the login screen even if the end-user is logged in, &#x60;consent&#x60; shows the consent screen even if the end-user consented before, and &#x60;registration&#x60; shows the registration screen instead of the login screen if a registration URL is configured. | [optional] 
 **max_age** | **int**| The maximum time in seconds since the end-user last authenticated. If it is older, the end-user must log in again. | [optional] 
 **id_token_hint** | **str**| A previously issued ID token of the end-user. If the end-user is logged in as another subject, the request fails with &#x60;login_required&#x60;. | [optional] 
 **login_hint** | **str**| A hint about the end-user&#39;s login identifier, such as an email address. The login UI receives it in the login request&#39;s &#x60;oidc_context&#x60;.  URL-encoded in the query: &#x60;login_hint&#x3D;jane.doe%40example.com&#x60; | [optional] 
 **acr_values** | **str**| Space-delimited Authentication Context Class Reference values that the client requests, in order of preference. The login UI receives them in the login request&#39;s &#x60;oidc_context&#x60;. | [optional] 
 **ui_locales** | **str**| The end-user&#39;s preferred languages for the login and consent screens, as space-delimited BCP 47 language tags in order of preference. The login UI receives them in the login request&#39;s &#x60;oidc_context&#x60;.  URL-encoded in the query: &#x60;ui_locales&#x3D;de-DE%20en&#x60; | [optional] 
 **display** | **str**| How the login and consent screens are displayed: &#x60;page&#x60;, &#x60;popup&#x60;, &#x60;touch&#x60;, or &#x60;wap&#x60;. The login UI receives it in the login request&#39;s &#x60;oidc_context&#x60;. | [optional] 
 **request** | **str**| A request object (OpenID Connect Core 1.0, Section 6): a JWT whose claims are authorization request parameters. Its claims override the query parameters of the same name. It is used only if &#x60;scope&#x60; in the query contains &#x60;openid&#x60;, and the client must have &#x60;jwks&#x60; or &#x60;jwks_uri&#x60; set. It must be signed with the client&#39;s key using RS256, RS384, RS512, PS256, PS384, PS512, ES256, ES384, ES512, ML-DSA-44, ML-DSA-65, or ML-DSA-87, or the algorithm in the client&#39;s &#x60;request_object_signing_alg&#x60;. A build with the FIPS 140-3 Go Cryptographic Module v1.0.0 does not support ML-DSA. &#x60;none&#x60; is accepted for unsigned request objects. | [optional] 
 **request_uri** | **str**| The URL of a request object, which Ory fetches. It must be one of the client&#39;s &#x60;request_uris&#x60;, and it is used only if &#x60;scope&#x60; contains &#x60;openid&#x60;.  URL-encoded in the query: &#x60;request_uri&#x3D;https%3A%2F%2Fapp.example.com%2Foauth2%2Frequest.jwt&#x60; | [optional] 
 **identity_schema** | **str**| The ID of the identity schema to use on the login or registration screen. It is passed to the login UI. | [optional] 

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
**200** | The authorization response as an HTML page that posts the result to the client&#39;s redirect URI. Hydra sends it for &#x60;response_mode&#x3D;form_post&#x60;, for both successful and failed authorization requests. |  -  |
**302** | A redirect to the login, registration, consent, or error UI. The &#x60;Location&#x60; header contains the URL. |  * Location - The URL to redirect the browser to. <br>  |
**303** | A redirect to the client&#39;s redirect URI with the authorization response or the error, for &#x60;response_mode&#x3D;query&#x60; or &#x60;response_mode&#x3D;fragment&#x60;. The &#x60;Location&#x60; header contains the URL. |  * Location - The URL to redirect the browser to. <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **o_auth2_device_flow**
> DeviceAuthorization o_auth2_device_flow(client_id, audience=audience, client_assertion=client_assertion, client_assertion_type=client_assertion_type, client_secret=client_secret, resource=resource, scope=scope)

OAuth 2.0 Device Authorization Endpoint

Starts the OAuth 2.0 device authorization grant (RFC 8628). The response contains a device code for the device and
a user code for the end-user to enter at `verification_uri`. The device then polls the token endpoint with the
`urn:ietf:params:oauth:grant-type:device_code` grant, at most once per `interval` seconds. Until the end-user has
finished, the token endpoint returns `authorization_pending`. Use an OAuth 2.0 library instead of the Ory SDK to
call this endpoint.

### Example

* Basic Authentication (basic):

```python
import ory_client
from ory_client.models.device_authorization import DeviceAuthorization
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

# Configure HTTP basic authorization: basic
configuration = ory_client.Configuration(
    username = os.environ["USERNAME"],
    password = os.environ["PASSWORD"]
)

# Enter a context with an instance of the API client
with ory_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ory_client.OAuth2Api(api_client)
    client_id = 'client_id_example' # str | The ID of the OAuth 2.0 client. Required for every client authentication method, including HTTP Basic, and it must match the authenticated client. The client must be allowed to use the `urn:ietf:params:oauth:grant-type:device_code` grant type.
    audience = 'audience_example' # str | The audiences the client requests for the access token, space-delimited or as a repeated parameter. Each audience must match an entry in the client's `audience` list. A URL also matches an entry with the same scheme and host whose path is a prefix of its path. (optional)
    client_assertion = 'client_assertion_example' # str | A JWT signed with the client's private key, for clients that authenticate with `private_key_jwt` (RFC 7523). Its `iss` and `sub` claims are the client ID, its `jti` claim is a unique value that can be used only once, and its `exp` claim is in the future. Its `aud` claim is the issuer URL as the only value. If strict client assertion validation is turned off, `aud` can also contain the token endpoint URL. (optional)
    client_assertion_type = 'client_assertion_type_example' # str | The type of `client_assertion`, for clients that authenticate with `private_key_jwt`. (optional)
    client_secret = 'client_secret_example' # str | The client secret, for clients that authenticate with `client_secret_post`. (optional)
    resource = ['resource_example'] # List[str] | A repeated RFC 8707 resource indicator. When resource indicators are enabled, each value must be an absolute URI without a fragment that is listed in the client's audience. (optional)
    scope = 'scope_example' # str | The space-delimited scopes the client requests. Each scope must be allowed for the client. (optional)

    try:
        # OAuth 2.0 Device Authorization Endpoint
        api_response = api_instance.o_auth2_device_flow(client_id, audience=audience, client_assertion=client_assertion, client_assertion_type=client_assertion_type, client_secret=client_secret, resource=resource, scope=scope)
        print("The response of OAuth2Api->o_auth2_device_flow:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OAuth2Api->o_auth2_device_flow: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **client_id** | **str**| The ID of the OAuth 2.0 client. Required for every client authentication method, including HTTP Basic, and it must match the authenticated client. The client must be allowed to use the &#x60;urn:ietf:params:oauth:grant-type:device_code&#x60; grant type. | 
 **audience** | **str**| The audiences the client requests for the access token, space-delimited or as a repeated parameter. Each audience must match an entry in the client&#39;s &#x60;audience&#x60; list. A URL also matches an entry with the same scheme and host whose path is a prefix of its path. | [optional] 
 **client_assertion** | **str**| A JWT signed with the client&#39;s private key, for clients that authenticate with &#x60;private_key_jwt&#x60; (RFC 7523). Its &#x60;iss&#x60; and &#x60;sub&#x60; claims are the client ID, its &#x60;jti&#x60; claim is a unique value that can be used only once, and its &#x60;exp&#x60; claim is in the future. Its &#x60;aud&#x60; claim is the issuer URL as the only value. If strict client assertion validation is turned off, &#x60;aud&#x60; can also contain the token endpoint URL. | [optional] 
 **client_assertion_type** | **str**| The type of &#x60;client_assertion&#x60;, for clients that authenticate with &#x60;private_key_jwt&#x60;. | [optional] 
 **client_secret** | **str**| The client secret, for clients that authenticate with &#x60;client_secret_post&#x60;. | [optional] 
 **resource** | [**List[str]**](str.md)| A repeated RFC 8707 resource indicator. When resource indicators are enabled, each value must be an absolute URI without a fragment that is listed in the client&#39;s audience. | [optional] 
 **scope** | **str**| The space-delimited scopes the client requests. Each scope must be allowed for the client. | [optional] 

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
**200** | OAuth2 Device Flow |  -  |
**400** | The request is invalid. |  -  |
**401** | The request is not authenticated, or its credentials are invalid. |  -  |
**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **oauth2_token_exchange**
> OAuth2TokenExchange oauth2_token_exchange(grant_type, dpo_p=dpo_p, assertion=assertion, audience=audience, client_assertion=client_assertion, client_assertion_type=client_assertion_type, client_id=client_id, client_secret=client_secret, code=code, code_verifier=code_verifier, device_code=device_code, password=password, redirect_uri=redirect_uri, refresh_token=refresh_token, resource=resource, scope=scope, username=username)

The OAuth 2.0 Token Endpoint

Use an OAuth 2.0 and OpenID Connect library for your programming language instead of the Ory SDK to call this
endpoint. You can find libraries at https://oauth.net/code/. The SDK includes this endpoint only for technical
reasons.

The endpoint returns these errors:

`error` | Status | Cause |
--- | --- | --- |
`invalid_request` | 400 | A parameter is missing, invalid, or repeated, or `grant_type` is unknown. |
`invalid_client` | 401 | Client authentication failed: the client is unknown, sent wrong credentials, or used an authentication method it is not registered for. |
`invalid_grant` | 400 | The authorization code, refresh token, device code, or assertion is invalid, expired, revoked, already used, or was issued to another client, or `redirect_uri` does not match the authorization request. |
`unauthorized_client` | 400 | The client is not registered for the grant type. |
`invalid_scope` | 400 | The client is not allowed to request a scope in `scope`. |
`invalid_target` | 400 | The client is not allowed to request a `resource`. |
`authorization_pending` | 400 | The end-user has not finished the device authorization yet. Poll again after the polling interval. |
`access_denied` | 403 | The end-user denied the device authorization, or the token webhook denied the request. |
`scope_not_granted` | 403 | The `refresh_token` grant needs an authorization that includes the `offline_access` or `offline` scope. |
`expired_token` | 400 | The device code expired. Start a new device authorization. |
`server_error` | 500 | Ory could not handle the request. |

### Example

* Basic Authentication (basic):

```python
import ory_client
from ory_client.models.o_auth2_token_exchange import OAuth2TokenExchange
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

# Configure HTTP basic authorization: basic
configuration = ory_client.Configuration(
    username = os.environ["USERNAME"],
    password = os.environ["PASSWORD"]
)

# Enter a context with an instance of the API client
with ory_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ory_client.OAuth2Api(api_client)
    grant_type = 'grant_type_example' # str | The grant type: `authorization_code`, `refresh_token`, `client_credentials`, `urn:ietf:params:oauth:grant-type:jwt-bearer`, `urn:ietf:params:oauth:grant-type:device_code`, or `password` where the resource owner password credentials grant is available. The client must be allowed to use the grant type.
    dpo_p = 'eyJ0eXAiOiJkcG9wK2p3dCIsImFsZyI6IkVT…' # str | A DPoP proof JWT (RFC 9449) that binds the issued tokens to the client's key. When DPoP is enabled and the proof is valid, the response's `token_type` is `DPoP`. (optional)
    assertion = 'assertion_example' # str | A JWT that a trusted issuer signed (RFC 7523). Required for the `urn:ietf:params:oauth:grant-type:jwt-bearer` grant. (optional)
    audience = 'audience_example' # str | The audiences the client requests for the access token, space-delimited or as a repeated parameter, for the `client_credentials`, `urn:ietf:params:oauth:grant-type:jwt-bearer` and `password` grants. Each audience must match an entry in the client's `audience` list. A URL also matches an entry with the same scheme and host whose path is a prefix of its path. Tokens from the `password` grant get all of the client's audiences unless `resource` is set. (optional)
    client_assertion = 'client_assertion_example' # str | A JWT signed with the client's private key, for clients that authenticate with `private_key_jwt` (RFC 7523). Its `iss` and `sub` claims are the client ID, its `jti` claim is a unique value that can be used only once, and its `exp` claim is in the future. Its `aud` claim is the issuer URL as the only value. If strict client assertion validation is turned off, `aud` can also contain the token endpoint URL. (optional)
    client_assertion_type = 'client_assertion_type_example' # str | The type of `client_assertion`, for clients that authenticate with `private_key_jwt`. (optional)
    client_id = 'client_id_example' # str | The ID of the OAuth 2.0 client. Required for public clients (`token_endpoint_auth_method` is `none`) and for clients that authenticate with `client_secret_post`. Clients that use `client_secret_basic` send it in the `Authorization` header instead. (optional)
    client_secret = 'client_secret_example' # str | The client secret, for clients that authenticate with `client_secret_post`. (optional)
    code = 'code_example' # str | The authorization code from the authorization response. Required for the `authorization_code` grant. (optional)
    code_verifier = 'code_verifier_example' # str | The PKCE code verifier (RFC 7636): the secret from which the client derived the `code_challenge` of the authorization request. Required for the `authorization_code` grant when the authorization request contained a code challenge. (optional)
    device_code = 'device_code_example' # str | The device code from the device authorization response. Required for the `urn:ietf:params:oauth:grant-type:device_code` grant. (optional)
    password = 'password_example' # str | The resource owner's password. Required for the `password` grant. (optional)
    redirect_uri = 'redirect_uri_example' # str | The redirect URI of the authorization request. Required for the `authorization_code` grant when the authorization request contained it, and must then be identical. (optional)
    refresh_token = 'refresh_token_example' # str | The refresh token. Required for the `refresh_token` grant. (optional)
    resource = ['resource_example'] # List[str] | A repeated RFC 8707 resource indicator. When resource indicators are enabled, each value must be an absolute URI without a fragment. The access token audience is narrowed to the exact authorized resource values. Invalid or unauthorized values return invalid_target. (optional)
    scope = 'scope_example' # str | The space-delimited scopes the client requests, for the `client_credentials`, `urn:ietf:params:oauth:grant-type:jwt-bearer` and `password` grants. The other grants use the scopes that were granted before. With `client_credentials` and no `scope`, the client gets no scopes unless the server is configured to grant all allowed scopes by default. (optional)
    username = 'username_example' # str | The resource owner's username. Required for the `password` grant. (optional)

    try:
        # The OAuth 2.0 Token Endpoint
        api_response = api_instance.oauth2_token_exchange(grant_type, dpo_p=dpo_p, assertion=assertion, audience=audience, client_assertion=client_assertion, client_assertion_type=client_assertion_type, client_id=client_id, client_secret=client_secret, code=code, code_verifier=code_verifier, device_code=device_code, password=password, redirect_uri=redirect_uri, refresh_token=refresh_token, resource=resource, scope=scope, username=username)
        print("The response of OAuth2Api->oauth2_token_exchange:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OAuth2Api->oauth2_token_exchange: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **grant_type** | **str**| The grant type: &#x60;authorization_code&#x60;, &#x60;refresh_token&#x60;, &#x60;client_credentials&#x60;, &#x60;urn:ietf:params:oauth:grant-type:jwt-bearer&#x60;, &#x60;urn:ietf:params:oauth:grant-type:device_code&#x60;, or &#x60;password&#x60; where the resource owner password credentials grant is available. The client must be allowed to use the grant type. | 
 **dpo_p** | **str**| A DPoP proof JWT (RFC 9449) that binds the issued tokens to the client&#39;s key. When DPoP is enabled and the proof is valid, the response&#39;s &#x60;token_type&#x60; is &#x60;DPoP&#x60;. | [optional] 
 **assertion** | **str**| A JWT that a trusted issuer signed (RFC 7523). Required for the &#x60;urn:ietf:params:oauth:grant-type:jwt-bearer&#x60; grant. | [optional] 
 **audience** | **str**| The audiences the client requests for the access token, space-delimited or as a repeated parameter, for the &#x60;client_credentials&#x60;, &#x60;urn:ietf:params:oauth:grant-type:jwt-bearer&#x60; and &#x60;password&#x60; grants. Each audience must match an entry in the client&#39;s &#x60;audience&#x60; list. A URL also matches an entry with the same scheme and host whose path is a prefix of its path. Tokens from the &#x60;password&#x60; grant get all of the client&#39;s audiences unless &#x60;resource&#x60; is set. | [optional] 
 **client_assertion** | **str**| A JWT signed with the client&#39;s private key, for clients that authenticate with &#x60;private_key_jwt&#x60; (RFC 7523). Its &#x60;iss&#x60; and &#x60;sub&#x60; claims are the client ID, its &#x60;jti&#x60; claim is a unique value that can be used only once, and its &#x60;exp&#x60; claim is in the future. Its &#x60;aud&#x60; claim is the issuer URL as the only value. If strict client assertion validation is turned off, &#x60;aud&#x60; can also contain the token endpoint URL. | [optional] 
 **client_assertion_type** | **str**| The type of &#x60;client_assertion&#x60;, for clients that authenticate with &#x60;private_key_jwt&#x60;. | [optional] 
 **client_id** | **str**| The ID of the OAuth 2.0 client. Required for public clients (&#x60;token_endpoint_auth_method&#x60; is &#x60;none&#x60;) and for clients that authenticate with &#x60;client_secret_post&#x60;. Clients that use &#x60;client_secret_basic&#x60; send it in the &#x60;Authorization&#x60; header instead. | [optional] 
 **client_secret** | **str**| The client secret, for clients that authenticate with &#x60;client_secret_post&#x60;. | [optional] 
 **code** | **str**| The authorization code from the authorization response. Required for the &#x60;authorization_code&#x60; grant. | [optional] 
 **code_verifier** | **str**| The PKCE code verifier (RFC 7636): the secret from which the client derived the &#x60;code_challenge&#x60; of the authorization request. Required for the &#x60;authorization_code&#x60; grant when the authorization request contained a code challenge. | [optional] 
 **device_code** | **str**| The device code from the device authorization response. Required for the &#x60;urn:ietf:params:oauth:grant-type:device_code&#x60; grant. | [optional] 
 **password** | **str**| The resource owner&#39;s password. Required for the &#x60;password&#x60; grant. | [optional] 
 **redirect_uri** | **str**| The redirect URI of the authorization request. Required for the &#x60;authorization_code&#x60; grant when the authorization request contained it, and must then be identical. | [optional] 
 **refresh_token** | **str**| The refresh token. Required for the &#x60;refresh_token&#x60; grant. | [optional] 
 **resource** | [**List[str]**](str.md)| A repeated RFC 8707 resource indicator. When resource indicators are enabled, each value must be an absolute URI without a fragment. The access token audience is narrowed to the exact authorized resource values. Invalid or unauthorized values return invalid_target. | [optional] 
 **scope** | **str**| The space-delimited scopes the client requests, for the &#x60;client_credentials&#x60;, &#x60;urn:ietf:params:oauth:grant-type:jwt-bearer&#x60; and &#x60;password&#x60; grants. The other grants use the scopes that were granted before. With &#x60;client_credentials&#x60; and no &#x60;scope&#x60;, the client gets no scopes unless the server is configured to grant all allowed scopes by default. | [optional] 
 **username** | **str**| The resource owner&#39;s username. Required for the &#x60;password&#x60; grant. | [optional] 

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
**200** | The response of the OAuth 2.0 token endpoint. |  -  |
**400** | The request is invalid, or the grant cannot be used. |  -  |
**401** | Client authentication failed. |  -  |
**403** | The end-user or the token webhook denied the request, or the authorization does not allow a refresh. |  -  |
**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **patch_o_auth2_client**
> OAuth2Client patch_o_auth2_client(id, json_patch, client_id=client_id)

Patch OAuth 2.0 Client

Patch an existing OAuth 2.0 Client using JSON Patch. Ory supports the operations `add`, `remove`, and
`replace`; other operations fail with `400`. If you update `client_secret`, the secret will be updated and
returned via the API. This is the only time you will be able to retrieve the client secret. Passing a new
`client_secret` will clear all rotated secrets.

To perform a seamless client secret rotation, use the `rotateOAuth2ClientSecret` endpoint instead.

Updating a client with this endpoint invalidates its registration access token for OpenID Connect Dynamic Client
Registration.

### Example

* Bearer Authentication (oryAccessToken):

```python
import ory_client
from ory_client.models.json_patch import JsonPatch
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

# Configure Bearer authorization: oryAccessToken
configuration = ory_client.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with ory_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ory_client.OAuth2Api(api_client)
    id = 'f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c' # str | The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to `-` and send the ID in the `client_id` query parameter.
    json_patch = [ory_client.JsonPatch()] # List[JsonPatch] | OAuth 2.0 Client JSON Patch Body
    client_id = 'https://app.example.com/oauth2/client-metadata.json' # str | The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the `id` path parameter to `-` and send the client ID in this parameter. If you set `id` to another value, both must name the same client, or the request fails with `400`. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: `client_id=https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json` (optional)

    try:
        # Patch OAuth 2.0 Client
        api_response = api_instance.patch_o_auth2_client(id, json_patch, client_id=client_id)
        print("The response of OAuth2Api->patch_o_auth2_client:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OAuth2Api->patch_o_auth2_client: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**| The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to &#x60;-&#x60; and send the ID in the &#x60;client_id&#x60; query parameter. | 
 **json_patch** | [**List[JsonPatch]**](JsonPatch.md)| OAuth 2.0 Client JSON Patch Body | 
 **client_id** | **str**| The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the &#x60;id&#x60; path parameter to &#x60;-&#x60; and send the client ID in this parameter. If you set &#x60;id&#x60; to another value, both must name the same client, or the request fails with &#x60;400&#x60;. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: &#x60;client_id&#x3D;https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json&#x60; | [optional] 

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
**200** | OAuth 2.0 Client |  -  |
**400** | The request is invalid. |  -  |
**404** | The requested resource does not exist. |  -  |
**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **perform_o_auth2_device_verification_flow**
> perform_o_auth2_device_verification_flow(user_code=user_code, client_id=client_id, device_verifier=device_verifier, login_verifier=login_verifier, consent_verifier=consent_verifier)

OAuth 2.0 Device Verification Endpoint

This is the device user verification endpoint. The user is redirected here when trying to log in using the device flow.

Without verifiers, the endpoint redirects to the device verification UI with a `device_challenge`. After each step
of the flow (user code, login, consent), the UI's accept call returns a URL back to this endpoint with the
matching verifier, until the device code is authorized. When the flow completes, the endpoint redirects to the
device success page. Errors redirect the end-user to the error UI with `error` and `error_description` query
parameters. The end-user's browser opens this endpoint, so don't call it through the Ory SDK.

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
    api_instance = ory_client.OAuth2Api(api_client)
    user_code = 'kT7pGx3M' # str | The user code that the device shows. The device verification UI receives it with the device challenge and can prefill its form with it. (optional)
    client_id = 'f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c' # str | The ID of the OAuth 2.0 client. Ory adds it to the URL together with the verifiers. (optional)
    device_verifier = 'TZqU1_a2ESdf_lPxnfBsm6JgD-ZuJIquRSTALjpX3d8Hu9RX9i8Go7PH_4ruexsH' # str | The device verifier. Ory adds it to the URL when the device verification UI accepts the user code. Do not set it yourself. (optional)
    login_verifier = 'cgHj8xdOHXgeSc6atcg-5MPJ6tT2zalHKXX5sfXVcB5JLVmjVPDfekohIdzG8tIc' # str | The login verifier. Ory adds it to the URL when the login UI accepts the login request. Do not set it yourself. (optional)
    consent_verifier = 'em2O8vQESLEXFJYfzqpMcFdQ0kebeCKh4K-S65oXAjDMfJQMRKZvLXhBwJTdjphD' # str | The consent verifier. Ory adds it to the URL when the consent UI accepts the consent request. Do not set it yourself. (optional)

    try:
        # OAuth 2.0 Device Verification Endpoint
        api_instance.perform_o_auth2_device_verification_flow(user_code=user_code, client_id=client_id, device_verifier=device_verifier, login_verifier=login_verifier, consent_verifier=consent_verifier)
    except Exception as e:
        print("Exception when calling OAuth2Api->perform_o_auth2_device_verification_flow: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **user_code** | **str**| The user code that the device shows. The device verification UI receives it with the device challenge and can prefill its form with it. | [optional] 
 **client_id** | **str**| The ID of the OAuth 2.0 client. Ory adds it to the URL together with the verifiers. | [optional] 
 **device_verifier** | **str**| The device verifier. Ory adds it to the URL when the device verification UI accepts the user code. Do not set it yourself. | [optional] 
 **login_verifier** | **str**| The login verifier. Ory adds it to the URL when the login UI accepts the login request. Do not set it yourself. | [optional] 
 **consent_verifier** | **str**| The consent verifier. Ory adds it to the URL when the consent UI accepts the consent request. Do not set it yourself. | [optional] 

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**302** | A redirect to the device verification UI, the login or consent UI, the device success page, or the error UI. The &#x60;Location&#x60; header contains the URL. |  * Location - The URL to redirect the browser to. <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **reject_o_auth2_consent_request**
> OAuth2RedirectTo reject_o_auth2_consent_request(consent_challenge, reject_o_auth2_request=reject_o_auth2_request)

Reject OAuth 2.0 Consent Request

After the end-user logged in, Ory redirects the browser to your consent UI with a `consent_challenge` query
parameter. The consent UI uses the challenge to fetch the consent request, asks the end-user whether the OAuth 2.0
client that started the flow may access resources on their behalf, and then accepts or rejects the request.

A consent challenge is valid until `ttl.login_consent_request` (30 minutes by default) after the authorization
request started. An expired challenge returns `401` with the error `request_unauthorized`, and an unknown challenge
returns `404`.

This endpoint tells Ory that the end-user did not authorize the OAuth 2.0 client, with the reason in the request
body. Send at least an empty JSON object. The response contains the URL to redirect the browser to; Ory then
returns the error to the OAuth 2.0 client.

In Ory Network, the Ory Account Experience is the default consent UI.

### Example

* Bearer Authentication (oryAccessToken):

```python
import ory_client
from ory_client.models.o_auth2_redirect_to import OAuth2RedirectTo
from ory_client.models.reject_o_auth2_request import RejectOAuth2Request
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

# Configure Bearer authorization: oryAccessToken
configuration = ory_client.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with ory_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ory_client.OAuth2Api(api_client)
    consent_challenge = 'Yiou_TZPgW3E8p3aL7zNJWM3AOCGkqL5IOETK9cUYuLArlTFuXnrjCeud7Zo38p-' # str | OAuth 2.0 Consent Request Challenge
    reject_o_auth2_request = ory_client.RejectOAuth2Request() # RejectOAuth2Request |  (optional)

    try:
        # Reject OAuth 2.0 Consent Request
        api_response = api_instance.reject_o_auth2_consent_request(consent_challenge, reject_o_auth2_request=reject_o_auth2_request)
        print("The response of OAuth2Api->reject_o_auth2_consent_request:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OAuth2Api->reject_o_auth2_consent_request: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **consent_challenge** | **str**| OAuth 2.0 Consent Request Challenge | 
 **reject_o_auth2_request** | [**RejectOAuth2Request**](RejectOAuth2Request.md)|  | [optional] 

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
**200** | OAuth 2.0 Redirect Browser To |  -  |
**400** | The request is invalid. |  -  |
**401** | The request is not authenticated, or its credentials are invalid. |  -  |
**404** | The requested resource does not exist. |  -  |
**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **reject_o_auth2_login_request**
> OAuth2RedirectTo reject_o_auth2_login_request(login_challenge, reject_o_auth2_request=reject_o_auth2_request)

Reject OAuth 2.0 Login Request

When an authorization code, hybrid, implicit, or device flow starts, Ory redirects the end-user's browser to your
login UI with a `login_challenge` query parameter. The login UI uses the challenge to fetch the login request,
authenticates the end-user, and then accepts or rejects the request.

A login challenge is valid until `ttl.login_consent_request` (30 minutes by default) after the authorization request
started. An expired challenge returns `401` with the error `request_unauthorized`, and an unknown challenge returns
`404`.

This endpoint tells Ory that the end-user did not authenticate, with the reason in the request body. Send at least
an empty JSON object. The response contains the URL to redirect the browser to; Ory then returns the error to the
OAuth 2.0 client.

### Example

* Bearer Authentication (oryAccessToken):

```python
import ory_client
from ory_client.models.o_auth2_redirect_to import OAuth2RedirectTo
from ory_client.models.reject_o_auth2_request import RejectOAuth2Request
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

# Configure Bearer authorization: oryAccessToken
configuration = ory_client.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with ory_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ory_client.OAuth2Api(api_client)
    login_challenge = 'GvF-I-LLmN7vHXkbvI29eI4gPsLSA2YC8ODmBOTJ9Wmqdw2moMTC_1DCPZWvdAl0' # str | OAuth 2.0 Login Request Challenge
    reject_o_auth2_request = ory_client.RejectOAuth2Request() # RejectOAuth2Request |  (optional)

    try:
        # Reject OAuth 2.0 Login Request
        api_response = api_instance.reject_o_auth2_login_request(login_challenge, reject_o_auth2_request=reject_o_auth2_request)
        print("The response of OAuth2Api->reject_o_auth2_login_request:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OAuth2Api->reject_o_auth2_login_request: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **login_challenge** | **str**| OAuth 2.0 Login Request Challenge | 
 **reject_o_auth2_request** | [**RejectOAuth2Request**](RejectOAuth2Request.md)|  | [optional] 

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
**200** | OAuth 2.0 Redirect Browser To |  -  |
**400** | The request is invalid. |  -  |
**401** | The request is not authenticated, or its credentials are invalid. |  -  |
**404** | The requested resource does not exist. |  -  |
**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **reject_o_auth2_logout_request**
> reject_o_auth2_logout_request(logout_challenge)

Reject OAuth 2.0 Session Logout Request

Tells Ory that the end-user did not confirm the logout. Ory doesn't change any session. No request body is
required, and the response is empty: your logout UI decides where to send the end-user next.

### Example

* Bearer Authentication (oryAccessToken):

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

# Configure Bearer authorization: oryAccessToken
configuration = ory_client.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with ory_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ory_client.OAuth2Api(api_client)
    logout_challenge = 'KHlGmYy1En25m1UTuYwwdtIRFq8gHXcdxGDDH79POY220qMiZekUi_IvwVzl8pzK' # str | OAuth 2.0 Logout Request Challenge

    try:
        # Reject OAuth 2.0 Session Logout Request
        api_instance.reject_o_auth2_logout_request(logout_challenge)
    except Exception as e:
        print("Exception when calling OAuth2Api->reject_o_auth2_logout_request: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **logout_challenge** | **str**| OAuth 2.0 Logout Request Challenge | 

### Return type

void (empty response body)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | The request succeeded. The response has no body. |  -  |
**401** | The request is not authenticated, or its credentials are invalid. |  -  |
**404** | The requested resource does not exist. |  -  |
**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **revoke_o_auth2_consent_sessions**
> revoke_o_auth2_consent_sessions(subject=subject, client=client, consent_request_id=consent_request_id, all=all)

Revoke OAuth 2.0 Consent Sessions of a Subject

This endpoint revokes consent sessions and everything issued under them: access tokens, refresh tokens, unused
authorization codes, and pending device codes. The end-user must grant consent again on the next authorization
request. Login sessions stay valid, and no logout notifications are sent.

Send one of these combinations of query parameters:

- `consent_request_id`, without `subject` and `client`, to revoke one consent session.
- `subject` and `client` to revoke the consent sessions of a subject with one OAuth 2.0 Client.
- `subject` and `all=true` to revoke all consent sessions of a subject.

Other combinations return `400`. The endpoint returns `204` even if nothing matched. When you revoke by `subject`,
Ory also revokes tokens from grants that don't use consent: with `client`, the subject's tokens for that client,
and with `all=true`, all of the subject's tokens.

### Example

* Bearer Authentication (oryAccessToken):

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

# Configure Bearer authorization: oryAccessToken
configuration = ory_client.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with ory_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ory_client.OAuth2Api(api_client)
    subject = 'd7ef54b1-ec15-46e6-bccb-524b82c035e6' # str | The subject whose consent sessions should be deleted. (optional)
    client = 'f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c' # str | If set, deletes only those consent sessions that have been granted to the specified OAuth 2.0 Client ID. (optional)
    consent_request_id = '7c1e5a3f9b2d4c6e8a0f1b3d5e7c9a2b' # str | If set, revoke all token chains derived from this particular consent request ID. (optional)
    all = true # bool | If set to `true` deletes all consent sessions by the Subject that have been granted. (optional)

    try:
        # Revoke OAuth 2.0 Consent Sessions of a Subject
        api_instance.revoke_o_auth2_consent_sessions(subject=subject, client=client, consent_request_id=consent_request_id, all=all)
    except Exception as e:
        print("Exception when calling OAuth2Api->revoke_o_auth2_consent_sessions: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **subject** | **str**| The subject whose consent sessions should be deleted. | [optional] 
 **client** | **str**| If set, deletes only those consent sessions that have been granted to the specified OAuth 2.0 Client ID. | [optional] 
 **consent_request_id** | **str**| If set, revoke all token chains derived from this particular consent request ID. | [optional] 
 **all** | **bool**| If set to &#x60;true&#x60; deletes all consent sessions by the Subject that have been granted. | [optional] 

### Return type

void (empty response body)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | The request succeeded. The response has no body. |  -  |
**400** | The request is invalid. |  -  |
**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **revoke_o_auth2_login_sessions**
> revoke_o_auth2_login_sessions(subject=subject, sid=sid)

Revoke OAuth 2.0 Login Sessions by Subject or Session ID

This endpoint revokes login sessions, so the end-user must log in again on the next authorization request. It
does not revoke any tokens.

Send `subject` to revoke all login sessions of that subject. No OpenID Connect front-channel or back-channel logout
is performed in this case.

Alternatively, send `sid` to revoke one login session. If the session is remembered and not expired, Ory deletes it,
sends OpenID Connect back-channel logout requests to the clients that took part in the session and have a
`backchannel_logout_uri`, and ends the identity provider session that was set as `identity_provider_session_id` when
the login request was accepted. Otherwise, the call does nothing. If you send both parameters, Ory uses `sid`.

### Example

* Bearer Authentication (oryAccessToken):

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

# Configure Bearer authorization: oryAccessToken
configuration = ory_client.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with ory_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ory_client.OAuth2Api(api_client)
    subject = 'd7ef54b1-ec15-46e6-bccb-524b82c035e6' # str | The subject to revoke authentication sessions for. (optional)
    sid = '3f1b5d7e-9a2c-4b6d-8e0f-1a3c5e7b9d2f' # str | The login session to revoke. (optional)

    try:
        # Revoke OAuth 2.0 Login Sessions by Subject or Session ID
        api_instance.revoke_o_auth2_login_sessions(subject=subject, sid=sid)
    except Exception as e:
        print("Exception when calling OAuth2Api->revoke_o_auth2_login_sessions: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **subject** | **str**| The subject to revoke authentication sessions for. | [optional] 
 **sid** | **str**| The login session to revoke. | [optional] 

### Return type

void (empty response body)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | The request succeeded. The response has no body. |  -  |
**400** | The request is invalid. |  -  |
**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **revoke_o_auth2_token**
> revoke_o_auth2_token(token, client_assertion=client_assertion, client_assertion_type=client_assertion_type, client_id=client_id, client_secret=client_secret, token_type_hint=token_type_hint)

Revoke OAuth 2.0 Access or Refresh Token

Revokes an access or refresh token. Revoking either token also revokes all other access and refresh tokens issued
for the same authorization, including tokens issued by refreshing it. Only the client that the token was issued to
can revoke it. The endpoint returns status 200 if the token is unknown, already revoked, or was issued to another
client, as RFC 7009 requires. A JWT access token remains valid for resource servers that verify it without
introspection until it expires.

If the endpoint returns status 503, the token may still be active. Retry the request later.

Use an OAuth 2.0 library for your programming language instead of the Ory SDK to call this endpoint. You can find
libraries at https://oauth.net/code/.

### Example

* Basic Authentication (basic):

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

# Configure HTTP basic authorization: basic
configuration = ory_client.Configuration(
    username = os.environ["USERNAME"],
    password = os.environ["PASSWORD"]
)

# Enter a context with an instance of the API client
with ory_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ory_client.OAuth2Api(api_client)
    token = 'token_example' # str | The access or refresh token to revoke.
    client_assertion = 'client_assertion_example' # str | A JWT signed with the client's private key, for clients that authenticate with `private_key_jwt` (RFC 7523). Its `iss` and `sub` claims are the client ID, its `jti` claim is a unique value that can be used only once, and its `exp` claim is in the future. Its `aud` claim is the issuer URL as the only value. If strict client assertion validation is turned off, `aud` can also contain the token endpoint URL. (optional)
    client_assertion_type = 'client_assertion_type_example' # str | The type of `client_assertion`, for clients that authenticate with `private_key_jwt`. (optional)
    client_id = 'client_id_example' # str | The ID of the OAuth 2.0 client. Required for public clients (`token_endpoint_auth_method` is `none`) and for clients that authenticate with `client_secret_post`. Clients that use `client_secret_basic` send it in the `Authorization` header instead. (optional)
    client_secret = 'client_secret_example' # str | The client secret, for clients that authenticate with `client_secret_post`. (optional)
    token_type_hint = 'token_type_hint_example' # str | The type of the token, `access_token` or `refresh_token`. The server uses it to look up the token faster and still revokes a token of the other type. (optional)

    try:
        # Revoke OAuth 2.0 Access or Refresh Token
        api_instance.revoke_o_auth2_token(token, client_assertion=client_assertion, client_assertion_type=client_assertion_type, client_id=client_id, client_secret=client_secret, token_type_hint=token_type_hint)
    except Exception as e:
        print("Exception when calling OAuth2Api->revoke_o_auth2_token: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **token** | **str**| The access or refresh token to revoke. | 
 **client_assertion** | **str**| A JWT signed with the client&#39;s private key, for clients that authenticate with &#x60;private_key_jwt&#x60; (RFC 7523). Its &#x60;iss&#x60; and &#x60;sub&#x60; claims are the client ID, its &#x60;jti&#x60; claim is a unique value that can be used only once, and its &#x60;exp&#x60; claim is in the future. Its &#x60;aud&#x60; claim is the issuer URL as the only value. If strict client assertion validation is turned off, &#x60;aud&#x60; can also contain the token endpoint URL. | [optional] 
 **client_assertion_type** | **str**| The type of &#x60;client_assertion&#x60;, for clients that authenticate with &#x60;private_key_jwt&#x60;. | [optional] 
 **client_id** | **str**| The ID of the OAuth 2.0 client. Required for public clients (&#x60;token_endpoint_auth_method&#x60; is &#x60;none&#x60;) and for clients that authenticate with &#x60;client_secret_post&#x60;. Clients that use &#x60;client_secret_basic&#x60; send it in the &#x60;Authorization&#x60; header instead. | [optional] 
 **client_secret** | **str**| The client secret, for clients that authenticate with &#x60;client_secret_post&#x60;. | [optional] 
 **token_type_hint** | **str**| The type of the token, &#x60;access_token&#x60; or &#x60;refresh_token&#x60;. The server uses it to look up the token faster and still revokes a token of the other type. | [optional] 

### Return type

void (empty response body)

### Authorization

[basic](../README.md#basic)

### HTTP request headers

 - **Content-Type**: application/x-www-form-urlencoded
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The request succeeded. The response has no body. |  -  |
**400** | The request is invalid. |  -  |
**401** | The request is not authenticated, or its credentials are invalid. |  -  |
**503** | The server is temporarily unable to handle the request. Retry it later. |  -  |
**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **rotate_o_auth2_client_secret**
> OAuth2Client rotate_o_auth2_client_secret(id, client_id=client_id, rotate_o_auth2_client_secret_body=rotate_o_auth2_client_secret_body)

Rotate OAuth 2.0 Client Secret

Rotates an OAuth 2.0 client's secrets. The old secret will remain valid for
authentication, allowing for zero-downtime secret rotations. A new secret
will be generated and returned in the response.

Up to five rotated secrets are retained. Use the
`deleteRotatedOAuth2ClientSecrets` endpoint to remove old rotated secrets
when they are no longer needed.

Supply `client_secret` in the request body to rotate to a specific value
instead of a generated one. The request body is optional.

Only clients that use the `client_secret_basic` or `client_secret_post` authentication method can rotate their
secret; for other clients, the request fails with `400`.

### Example

* Bearer Authentication (oryAccessToken):

```python
import ory_client
from ory_client.models.o_auth2_client import OAuth2Client
from ory_client.models.rotate_o_auth2_client_secret_body import RotateOAuth2ClientSecretBody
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

# Configure Bearer authorization: oryAccessToken
configuration = ory_client.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with ory_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ory_client.OAuth2Api(api_client)
    id = 'f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c' # str | The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to `-` and send the ID in the `client_id` query parameter.
    client_id = 'https://app.example.com/oauth2/client-metadata.json' # str | The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the `id` path parameter to `-` and send the client ID in this parameter. If you set `id` to another value, both must name the same client, or the request fails with `400`. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: `client_id=https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json` (optional)
    rotate_o_auth2_client_secret_body = ory_client.RotateOAuth2ClientSecretBody() # RotateOAuth2ClientSecretBody |  (optional)

    try:
        # Rotate OAuth 2.0 Client Secret
        api_response = api_instance.rotate_o_auth2_client_secret(id, client_id=client_id, rotate_o_auth2_client_secret_body=rotate_o_auth2_client_secret_body)
        print("The response of OAuth2Api->rotate_o_auth2_client_secret:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OAuth2Api->rotate_o_auth2_client_secret: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**| The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to &#x60;-&#x60; and send the ID in the &#x60;client_id&#x60; query parameter. | 
 **client_id** | **str**| The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the &#x60;id&#x60; path parameter to &#x60;-&#x60; and send the client ID in this parameter. If you set &#x60;id&#x60; to another value, both must name the same client, or the request fails with &#x60;400&#x60;. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: &#x60;client_id&#x3D;https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json&#x60; | [optional] 
 **rotate_o_auth2_client_secret_body** | [**RotateOAuth2ClientSecretBody**](RotateOAuth2ClientSecretBody.md)|  | [optional] 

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
**200** | OAuth 2.0 Client |  -  |
**400** | The request is invalid. |  -  |
**404** | The requested resource does not exist. |  -  |
**409** | The request conflicts with an existing resource. |  -  |
**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **set_o_auth2_client**
> OAuth2Client set_o_auth2_client(id, o_auth2_client, client_id=client_id)

Set OAuth 2.0 Client

Replaces an existing OAuth 2.0 Client with the payload you send. If you pass `client_secret` the secret is used,
otherwise the existing secret is used. Rotated secrets will be cleared if you pass a new `client_secret`.

If set, the secret is echoed in the response. It is not possible to retrieve it later on.

To perform a seamless client secret rotation, use the `rotateOAuth2ClientSecret` endpoint instead.

Updating a client with this endpoint invalidates its registration access token for OpenID Connect Dynamic Client
Registration.

### Example

* Bearer Authentication (oryAccessToken):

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

# Configure Bearer authorization: oryAccessToken
configuration = ory_client.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with ory_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ory_client.OAuth2Api(api_client)
    id = 'f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c' # str | The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to `-` and send the ID in the `client_id` query parameter.
    o_auth2_client = ory_client.OAuth2Client() # OAuth2Client | OAuth 2.0 Client Request Body
    client_id = 'https://app.example.com/oauth2/client-metadata.json' # str | The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the `id` path parameter to `-` and send the client ID in this parameter. If you set `id` to another value, both must name the same client, or the request fails with `400`. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: `client_id=https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json` (optional)

    try:
        # Set OAuth 2.0 Client
        api_response = api_instance.set_o_auth2_client(id, o_auth2_client, client_id=client_id)
        print("The response of OAuth2Api->set_o_auth2_client:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OAuth2Api->set_o_auth2_client: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**| The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to &#x60;-&#x60; and send the ID in the &#x60;client_id&#x60; query parameter. | 
 **o_auth2_client** | [**OAuth2Client**](OAuth2Client.md)| OAuth 2.0 Client Request Body | 
 **client_id** | **str**| The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the &#x60;id&#x60; path parameter to &#x60;-&#x60; and send the client ID in this parameter. If you set &#x60;id&#x60; to another value, both must name the same client, or the request fails with &#x60;400&#x60;. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: &#x60;client_id&#x3D;https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json&#x60; | [optional] 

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
**200** | OAuth 2.0 Client |  -  |
**400** | The request is invalid. |  -  |
**404** | The requested resource does not exist. |  -  |
**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **set_o_auth2_client_lifespans**
> OAuth2Client set_o_auth2_client_lifespans(id, client_id=client_id, o_auth2_client_token_lifespans=o_auth2_client_token_lifespans)

Set OAuth 2.0 Client Token Lifespans

Replaces the token lifespans of an OAuth 2.0 client. Lifespans you omit or set to `null` use the server-wide
lifespan. Other client fields don't change. Send at least an empty JSON object.

### Example

* Bearer Authentication (oryAccessToken):

```python
import ory_client
from ory_client.models.o_auth2_client import OAuth2Client
from ory_client.models.o_auth2_client_token_lifespans import OAuth2ClientTokenLifespans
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

# Configure Bearer authorization: oryAccessToken
configuration = ory_client.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with ory_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ory_client.OAuth2Api(api_client)
    id = 'f6b1c3a4-8d2e-4f7a-9c5b-1e3d5f7a9b2c' # str | The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to `-` and send the ID in the `client_id` query parameter.
    client_id = 'https://app.example.com/oauth2/client-metadata.json' # str | The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the `id` path parameter to `-` and send the client ID in this parameter. If you set `id` to another value, both must name the same client, or the request fails with `400`. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: `client_id=https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json` (optional)
    o_auth2_client_token_lifespans = ory_client.OAuth2ClientTokenLifespans() # OAuth2ClientTokenLifespans |  (optional)

    try:
        # Set OAuth 2.0 Client Token Lifespans
        api_response = api_instance.set_o_auth2_client_lifespans(id, client_id=client_id, o_auth2_client_token_lifespans=o_auth2_client_token_lifespans)
        print("The response of OAuth2Api->set_o_auth2_client_lifespans:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OAuth2Api->set_o_auth2_client_lifespans: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**| The ID of the OAuth 2.0 client. For an ID that is a URL or has other special characters, set this to &#x60;-&#x60; and send the ID in the &#x60;client_id&#x60; query parameter. | 
 **client_id** | **str**| The ID of the OAuth 2.0 client, for IDs with special characters, such as URLs, that proxies may reject when they are encoded in the URL path. Set the &#x60;id&#x60; path parameter to &#x60;-&#x60; and send the client ID in this parameter. If you set &#x60;id&#x60; to another value, both must name the same client, or the request fails with &#x60;400&#x60;. See [Address a client whose ID is a URL](https://www.ory.com/docs/hydra/guides/oauth2-clients#address-a-client-whose-id-is-a-url).  URL-encoded in the query: &#x60;client_id&#x3D;https%3A%2F%2Fapp.example.com%2Foauth2%2Fclient-metadata.json&#x60; | [optional] 
 **o_auth2_client_token_lifespans** | [**OAuth2ClientTokenLifespans**](OAuth2ClientTokenLifespans.md)|  | [optional] 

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
**200** | OAuth 2.0 Client |  -  |
**400** | The request is invalid. |  -  |
**404** | The requested resource does not exist. |  -  |
**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **trust_o_auth2_jwt_grant_issuer**
> TrustedOAuth2JwtGrantIssuer trust_o_auth2_jwt_grant_issuer(trust_o_auth2_jwt_grant_issuer=trust_o_auth2_jwt_grant_issuer)

Trust OAuth2 JWT Bearer Grant Type Issuer

Use this endpoint to trust a JWT issuer for the JSON Web Token (JWT) Profile for OAuth 2.0 Authorization Grants
([RFC 7523](https://datatracker.ietf.org/doc/html/rfc7523)). A client can then exchange a JWT assertion that this
issuer signed for an access token, using the grant type `urn:ietf:params:oauth:grant-type:jwt-bearer`.

Set either `subject` or `allow_any_subject`, but not both. The public key in `jwk` must have a `kid`. Ory stores it
in the JSON Web Key Set named after `issuer`. A trust relationship for the same `issuer`, `subject`, and key ID can
exist only once; a second one fails with `409`.

### Example

* Bearer Authentication (oryAccessToken):

```python
import ory_client
from ory_client.models.trust_o_auth2_jwt_grant_issuer import TrustOAuth2JwtGrantIssuer
from ory_client.models.trusted_o_auth2_jwt_grant_issuer import TrustedOAuth2JwtGrantIssuer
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

# Configure Bearer authorization: oryAccessToken
configuration = ory_client.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with ory_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = ory_client.OAuth2Api(api_client)
    trust_o_auth2_jwt_grant_issuer = ory_client.TrustOAuth2JwtGrantIssuer() # TrustOAuth2JwtGrantIssuer |  (optional)

    try:
        # Trust OAuth2 JWT Bearer Grant Type Issuer
        api_response = api_instance.trust_o_auth2_jwt_grant_issuer(trust_o_auth2_jwt_grant_issuer=trust_o_auth2_jwt_grant_issuer)
        print("The response of OAuth2Api->trust_o_auth2_jwt_grant_issuer:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OAuth2Api->trust_o_auth2_jwt_grant_issuer: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **trust_o_auth2_jwt_grant_issuer** | [**TrustOAuth2JwtGrantIssuer**](TrustOAuth2JwtGrantIssuer.md)|  | [optional] 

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
**201** | OAuth2 JWT Bearer Grant Type Issuer Trust Relationship |  -  |
**400** | The request is invalid. |  -  |
**409** | The request conflicts with an existing resource. |  -  |
**0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

