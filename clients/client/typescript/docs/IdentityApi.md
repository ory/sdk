# IdentityApi

All URIs are relative to *https://playground.projects.oryapis.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**batchPatchIdentities**](#batchpatchidentities) | **PATCH** /admin/identities | Create multiple identities|
|[**createIdentity**](#createidentity) | **POST** /admin/identities | Create an Identity|
|[**createRecoveryCodeForIdentity**](#createrecoverycodeforidentity) | **POST** /admin/recovery/code | Create a Recovery Code|
|[**createRecoveryLinkForIdentity**](#createrecoverylinkforidentity) | **POST** /admin/recovery/link | Create a Recovery Link|
|[**createTestLoginFlow**](#createtestloginflow) | **POST** /admin/test-login-flows | Create a test OIDC login flow|
|[**deleteIdentity**](#deleteidentity) | **DELETE** /admin/identities/{id} | Delete an Identity|
|[**deleteIdentityCredentials**](#deleteidentitycredentials) | **DELETE** /admin/identities/{id}/credentials/{type} | Delete a credential for a specific identity|
|[**deleteIdentitySessions**](#deleteidentitysessions) | **DELETE** /admin/identities/{id}/sessions | Delete &amp; Invalidate an Identity\&#39;s Sessions|
|[**disableSession**](#disablesession) | **DELETE** /admin/sessions/{id} | Deactivate a Session|
|[**extendSession**](#extendsession) | **PATCH** /admin/sessions/{id}/extend | Extend a Session|
|[**getIdentity**](#getidentity) | **GET** /admin/identities/{id} | Get an Identity|
|[**getIdentityByExternalID**](#getidentitybyexternalid) | **GET** /admin/identities/by/external/{externalID} | Get an Identity by its External ID|
|[**getIdentitySchema**](#getidentityschema) | **GET** /schemas/{id} | Get Identity JSON Schema|
|[**getSession**](#getsession) | **GET** /admin/sessions/{id} | Get Session|
|[**listIdentities**](#listidentities) | **GET** /admin/identities | List Identities|
|[**listIdentitySchemas**](#listidentityschemas) | **GET** /schemas | Get all Identity Schemas|
|[**listIdentitySessions**](#listidentitysessions) | **GET** /admin/identities/{id}/sessions | List an Identity\&#39;s Sessions|
|[**listSessions**](#listsessions) | **GET** /admin/sessions | List All Sessions|
|[**manageSessions**](#managesessions) | **POST** /admin/sessions | Manage sessions in bulk|
|[**patchIdentity**](#patchidentity) | **PATCH** /admin/identities/{id} | Patch an Identity|
|[**updateIdentity**](#updateidentity) | **PUT** /admin/identities/{id} | Update an Identity|

# **batchPatchIdentities**
> BatchPatchIdentitiesResponse batchPatchIdentities()

Creates multiple [identities](https://www.ory.com/docs/kratos/concepts/identity-user-model).  You can also use this endpoint to [import credentials](https://www.ory.com/docs/kratos/manage-identities/import-user-accounts-identities), including passwords, social sign-in settings, and multi-factor authentication methods.  If the patch includes hashed passwords you can import up to 1,000 identities per request.  If the patch includes at least one plaintext password you can import up to 200 identities per request.  Avoid importing large batches with plaintext passwords. They can cause timeouts as the passwords need to be hashed before they are stored.  By default, the response is 200 OK, also when no identity is imported, unless the whole request fails as listed below. It lists the result of each identity: its ID if it was imported, or the error that stopped it, such as 409 Conflict for an identity that conflicts with an existing one.  Set `with_partial_inserts` to false to import the batch as a single unit instead, in exchange for a considerably faster import: one conflict then fails the whole request with 409 Conflict and no identity is created.  Apart from server errors, only the following errors fail the whole request, and then no identity is imported: - 400 Bad Request: The request payload is invalid or improperly formatted. - 409 Conflict: The batch has a single identity, and it conflicts with an existing identity. - 409 Conflict: `with_partial_inserts` is false, and an identity conflicts with an existing identity or with another identity in the batch. Self-hosted Ory Kratos on MySQL does not support partial inserts, so there a conflict also fails the whole request when the batch has more than one valid identity.  If you get a 504 Gateway Timeout: - Reduce the batch size - Avoid duplicate identities - Pre-hash passwords with BCrypt  If the issue persists, contact support.

### Example

```typescript
import {
    IdentityApi,
    Configuration,
    PatchIdentitiesBody
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new IdentityApi(configuration);

let patchIdentitiesBody: PatchIdentitiesBody; // (optional)

const { status, data } = await apiInstance.batchPatchIdentities(
    patchIdentitiesBody
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **patchIdentitiesBody** | **PatchIdentitiesBody**|  | |


### Return type

**BatchPatchIdentitiesResponse**

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Patch identities response |  -  |
|**400** | JSON API Error Response |  -  |
|**409** | JSON API Error Response |  -  |
|**0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **createIdentity**
> Identity createIdentity()

Create an [identity](https://www.ory.com/docs/kratos/concepts/identity-user-model).  This endpoint can also be used to [import credentials](https://www.ory.com/docs/kratos/manage-identities/import-user-accounts-identities) for instance passwords, social sign in configurations, or multifactor methods.

### Example

```typescript
import {
    IdentityApi,
    Configuration,
    CreateIdentityBody
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new IdentityApi(configuration);

let createIdentityBody: CreateIdentityBody; // (optional)

const { status, data } = await apiInstance.createIdentity(
    createIdentityBody
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **createIdentityBody** | **CreateIdentityBody**|  | |


### Return type

**Identity**

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**201** | Identity represents an Ory Kratos identity |  -  |
|**400** | JSON API Error Response |  -  |
|**409** | JSON API Error Response |  -  |
|**0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **createRecoveryCodeForIdentity**
> RecoveryCodeForIdentity createRecoveryCodeForIdentity()

This endpoint creates a recovery code which should be given to the user in order for them to recover (or activate) their account.

### Example

```typescript
import {
    IdentityApi,
    Configuration,
    CreateRecoveryCodeForIdentityBody
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new IdentityApi(configuration);

let createRecoveryCodeForIdentityBody: CreateRecoveryCodeForIdentityBody; // (optional)

const { status, data } = await apiInstance.createRecoveryCodeForIdentity(
    createRecoveryCodeForIdentityBody
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **createRecoveryCodeForIdentityBody** | **CreateRecoveryCodeForIdentityBody**|  | |


### Return type

**RecoveryCodeForIdentity**

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**201** | Recovery Code for Identity |  -  |
|**400** | JSON API Error Response |  -  |
|**404** | JSON API Error Response |  -  |
|**0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **createRecoveryLinkForIdentity**
> RecoveryLinkForIdentity createRecoveryLinkForIdentity()

This endpoint creates a recovery link which should be given to the user in order for them to recover (or activate) their account.

### Example

```typescript
import {
    IdentityApi,
    Configuration,
    CreateRecoveryLinkForIdentityBody
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new IdentityApi(configuration);

let returnTo: string; // (optional) (default to undefined)
let createRecoveryLinkForIdentityBody: CreateRecoveryLinkForIdentityBody; // (optional)

const { status, data } = await apiInstance.createRecoveryLinkForIdentity(
    returnTo,
    createRecoveryLinkForIdentityBody
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **createRecoveryLinkForIdentityBody** | **CreateRecoveryLinkForIdentityBody**|  | |
| **returnTo** | [**string**] |  | (optional) defaults to undefined|


### Return type

**RecoveryLinkForIdentity**

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Identity Recovery Link |  -  |
|**400** | JSON API Error Response |  -  |
|**404** | JSON API Error Response |  -  |
|**0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **createTestLoginFlow**
> LoginFlow createTestLoginFlow(createTestLoginFlowBody)

Creates a dry-run OIDC test login flow pre-scoped to one provider. The returned flow carries a single-submit UI and a CSRF bearer token. No identity is persisted and no session is issued when the flow completes; the captured debug data is returned in the flow\'s test_context.

### Example

```typescript
import {
    IdentityApi,
    Configuration,
    CreateTestLoginFlowBody
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new IdentityApi(configuration);

let createTestLoginFlowBody: CreateTestLoginFlowBody; //

const { status, data } = await apiInstance.createTestLoginFlow(
    createTestLoginFlowBody
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **createTestLoginFlowBody** | **CreateTestLoginFlowBody**|  | |


### Return type

**LoginFlow**

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**201** | Login Flow |  -  |
|**400** | JSON API Error Response |  -  |
|**404** | JSON API Error Response |  -  |
|**0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **deleteIdentity**
> deleteIdentity()

Calling this endpoint irrecoverably and permanently deletes the [identity](https://www.ory.com/docs/kratos/concepts/identity-user-model) given its ID. This action can not be undone. This endpoint returns 204 when the identity was deleted or 404 if the identity was not found.

### Example

```typescript
import {
    IdentityApi,
    Configuration
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new IdentityApi(configuration);

let id: string; //ID is the identity\'s ID. (default to undefined)

const { status, data } = await apiInstance.deleteIdentity(
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] | ID is the identity\&#39;s ID. | defaults to undefined|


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
|**204** | Empty responses are sent when, for example, resources are deleted. The HTTP status code for empty responses is typically 201. |  -  |
|**404** | JSON API Error Response |  -  |
|**0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **deleteIdentityCredentials**
> deleteIdentityCredentials()

Delete an [identity](https://www.ory.com/docs/kratos/concepts/identity-user-model) credential by its type. You cannot delete passkeys or code auth credentials through this API.

### Example

```typescript
import {
    IdentityApi,
    Configuration
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new IdentityApi(configuration);

let id: string; //ID is the identity\'s ID. (default to undefined)
let type: 'password' | 'oidc' | 'totp' | 'lookup_secret' | 'webauthn' | 'code' | 'passkey' | 'profile' | 'saml' | 'deviceauthn' | 'identifier_first' | 'link_recovery' | 'code_recovery'; //Type is the type of credentials to delete. password CredentialsTypePassword oidc CredentialsTypeOIDC totp CredentialsTypeTOTP lookup_secret CredentialsTypeLookup webauthn CredentialsTypeWebAuthn code CredentialsTypeCodeAuth passkey CredentialsTypePasskey profile CredentialsTypeProfile saml CredentialsTypeSAML deviceauthn CredentialsTypeDeviceAuthn identifier_first CredentialsTypeIdentifierFirst link_recovery CredentialsTypeRecoveryLink is a special credential type linked to the link strategy (recovery flow).  It is not used within the credentials object itself. code_recovery CredentialsTypeRecoveryCode (default to undefined)
let identifier: string; //Identifier is the identifier of the credential to delete. It is required for the `oidc`, `saml`, and `deviceauthn` credential types: for `oidc` and `saml` it selects the provider link to remove, for `deviceauthn` it is the `client_key_id` of the device key to revoke. Find the identifier by calling the `GET /admin/identities/{id}?include_credential={type}` endpoint. (optional) (default to undefined)

const { status, data } = await apiInstance.deleteIdentityCredentials(
    id,
    type,
    identifier
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] | ID is the identity\&#39;s ID. | defaults to undefined|
| **type** | [**&#39;password&#39; | &#39;oidc&#39; | &#39;totp&#39; | &#39;lookup_secret&#39; | &#39;webauthn&#39; | &#39;code&#39; | &#39;passkey&#39; | &#39;profile&#39; | &#39;saml&#39; | &#39;deviceauthn&#39; | &#39;identifier_first&#39; | &#39;link_recovery&#39; | &#39;code_recovery&#39;**]**Array<&#39;password&#39; &#124; &#39;oidc&#39; &#124; &#39;totp&#39; &#124; &#39;lookup_secret&#39; &#124; &#39;webauthn&#39; &#124; &#39;code&#39; &#124; &#39;passkey&#39; &#124; &#39;profile&#39; &#124; &#39;saml&#39; &#124; &#39;deviceauthn&#39; &#124; &#39;identifier_first&#39; &#124; &#39;link_recovery&#39; &#124; &#39;code_recovery&#39; &#124; &#39;11184809&#39;>** | Type is the type of credentials to delete. password CredentialsTypePassword oidc CredentialsTypeOIDC totp CredentialsTypeTOTP lookup_secret CredentialsTypeLookup webauthn CredentialsTypeWebAuthn code CredentialsTypeCodeAuth passkey CredentialsTypePasskey profile CredentialsTypeProfile saml CredentialsTypeSAML deviceauthn CredentialsTypeDeviceAuthn identifier_first CredentialsTypeIdentifierFirst link_recovery CredentialsTypeRecoveryLink is a special credential type linked to the link strategy (recovery flow).  It is not used within the credentials object itself. code_recovery CredentialsTypeRecoveryCode | defaults to undefined|
| **identifier** | [**string**] | Identifier is the identifier of the credential to delete. It is required for the &#x60;oidc&#x60;, &#x60;saml&#x60;, and &#x60;deviceauthn&#x60; credential types: for &#x60;oidc&#x60; and &#x60;saml&#x60; it selects the provider link to remove, for &#x60;deviceauthn&#x60; it is the &#x60;client_key_id&#x60; of the device key to revoke. Find the identifier by calling the &#x60;GET /admin/identities/{id}?include_credential&#x3D;{type}&#x60; endpoint. | (optional) defaults to undefined|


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
|**204** | Empty responses are sent when, for example, resources are deleted. The HTTP status code for empty responses is typically 201. |  -  |
|**400** | JSON API Error Response |  -  |
|**404** | JSON API Error Response |  -  |
|**0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **deleteIdentitySessions**
> deleteIdentitySessions()

Calling this endpoint irrecoverably and permanently deletes and invalidates all sessions that belong to the given Identity.

### Example

```typescript
import {
    IdentityApi,
    Configuration
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new IdentityApi(configuration);

let id: string; //ID is the identity\'s ID. (default to undefined)

const { status, data } = await apiInstance.deleteIdentitySessions(
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] | ID is the identity\&#39;s ID. | defaults to undefined|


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
|**204** | Empty responses are sent when, for example, resources are deleted. The HTTP status code for empty responses is typically 201. |  -  |
|**400** | JSON API Error Response |  -  |
|**401** | JSON API Error Response |  -  |
|**404** | JSON API Error Response |  -  |
|**0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **disableSession**
> disableSession()

Calling this endpoint deactivates the specified session. Session data is not deleted.

### Example

```typescript
import {
    IdentityApi,
    Configuration
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new IdentityApi(configuration);

let id: string; //ID is the session\'s ID. (default to undefined)

const { status, data } = await apiInstance.disableSession(
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] | ID is the session\&#39;s ID. | defaults to undefined|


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
|**204** | Empty responses are sent when, for example, resources are deleted. The HTTP status code for empty responses is typically 201. |  -  |
|**400** | JSON API Error Response |  -  |
|**401** | JSON API Error Response |  -  |
|**0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **extendSession**
> Session extendSession()

Calling this endpoint extends the given session ID. If `session.earliest_possible_extend` is set it will only extend the session after the specified time has passed.  This endpoint returns per default a 204 No Content response on success. Older Ory Network projects may return a 200 OK response with the session in the body. Returning the session as part of the response will be deprecated in the future and should not be relied upon.  This endpoint returns a success response without extending the session if the session is not yet due for an extension, including when a consecutive or concurrent request already extended it. This endpoint returns a 404 error if the session does not exist.  Retrieve the session ID from the `/sessions/whoami` endpoint / `toSession` SDK method.

### Example

```typescript
import {
    IdentityApi,
    Configuration
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new IdentityApi(configuration);

let id: string; //ID is the session\'s ID. (default to undefined)

const { status, data } = await apiInstance.extendSession(
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] | ID is the session\&#39;s ID. | defaults to undefined|


### Return type

**Session**

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | A Session. For requests from an origin in &#x60;security.restricted_origins&#x60;, public endpoints return only &#x60;id&#x60; and &#x60;active&#x60;. |  -  |
|**204** | Empty responses are sent when, for example, resources are deleted. The HTTP status code for empty responses is typically 201. |  -  |
|**400** | JSON API Error Response |  -  |
|**404** | JSON API Error Response |  -  |
|**0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getIdentity**
> Identity getIdentity()

Return an [identity](https://www.ory.com/docs/kratos/concepts/identity-user-model) by its ID. You can optionally include credentials (e.g. social sign in connections) in the response by using the `include_credential` query parameter.

### Example

```typescript
import {
    IdentityApi,
    Configuration
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new IdentityApi(configuration);

let id: string; //ID must be set to the ID of identity you want to get (default to undefined)
let includeCredential: Array<'password' | 'oidc' | 'totp' | 'lookup_secret' | 'webauthn' | 'code' | 'passkey' | 'profile' | 'saml' | 'deviceauthn' | 'identifier_first' | 'link_recovery' | 'code_recovery'>; //Include Credentials in Response  Include any credential, for example `password` or `oidc`, in the response. When set to `oidc`, This will return the initial OAuth 2.0 Access Token, OAuth 2.0 Refresh Token, and the OpenID Connect ID Token if available. (optional) (default to undefined)

const { status, data } = await apiInstance.getIdentity(
    id,
    includeCredential
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] | ID must be set to the ID of identity you want to get | defaults to undefined|
| **includeCredential** | **Array<&#39;password&#39; &#124; &#39;oidc&#39; &#124; &#39;totp&#39; &#124; &#39;lookup_secret&#39; &#124; &#39;webauthn&#39; &#124; &#39;code&#39; &#124; &#39;passkey&#39; &#124; &#39;profile&#39; &#124; &#39;saml&#39; &#124; &#39;deviceauthn&#39; &#124; &#39;identifier_first&#39; &#124; &#39;link_recovery&#39; &#124; &#39;code_recovery&#39; &#124; &#39;11184809&#39;>** | Include Credentials in Response  Include any credential, for example &#x60;password&#x60; or &#x60;oidc&#x60;, in the response. When set to &#x60;oidc&#x60;, This will return the initial OAuth 2.0 Access Token, OAuth 2.0 Refresh Token, and the OpenID Connect ID Token if available. | (optional) defaults to undefined|


### Return type

**Identity**

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Identity represents an Ory Kratos identity |  -  |
|**404** | JSON API Error Response |  -  |
|**0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getIdentityByExternalID**
> Identity getIdentityByExternalID()

Return an [identity](https://www.ory.com/docs/kratos/concepts/identity-user-model) by its external ID. You can optionally include credentials (e.g. social sign in connections) in the response by using the `include_credential` query parameter.  Proxies commonly reject a slash (`/`) in a URL path even when it is percent-encoded. To look up an external ID that contains a slash, use the `external_ids` filter of the list identities endpoint instead.

### Example

```typescript
import {
    IdentityApi,
    Configuration
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new IdentityApi(configuration);

let externalID: string; //ExternalID must be set to the ID of identity you want to get (default to undefined)
let includeCredential: Array<'password' | 'oidc' | 'totp' | 'lookup_secret' | 'webauthn' | 'code' | 'passkey' | 'profile' | 'saml' | 'deviceauthn' | 'identifier_first' | 'link_recovery' | 'code_recovery'>; //Include Credentials in Response  Include any credential, for example `password` or `oidc`, in the response. When set to `oidc`, This will return the initial OAuth 2.0 Access Token, OAuth 2.0 Refresh Token, and the OpenID Connect ID Token if available. (optional) (default to undefined)

const { status, data } = await apiInstance.getIdentityByExternalID(
    externalID,
    includeCredential
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **externalID** | [**string**] | ExternalID must be set to the ID of identity you want to get | defaults to undefined|
| **includeCredential** | **Array<&#39;password&#39; &#124; &#39;oidc&#39; &#124; &#39;totp&#39; &#124; &#39;lookup_secret&#39; &#124; &#39;webauthn&#39; &#124; &#39;code&#39; &#124; &#39;passkey&#39; &#124; &#39;profile&#39; &#124; &#39;saml&#39; &#124; &#39;deviceauthn&#39; &#124; &#39;identifier_first&#39; &#124; &#39;link_recovery&#39; &#124; &#39;code_recovery&#39; &#124; &#39;11184809&#39;>** | Include Credentials in Response  Include any credential, for example &#x60;password&#x60; or &#x60;oidc&#x60;, in the response. When set to &#x60;oidc&#x60;, This will return the initial OAuth 2.0 Access Token, OAuth 2.0 Refresh Token, and the OpenID Connect ID Token if available. | (optional) defaults to undefined|


### Return type

**Identity**

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Identity represents an Ory Kratos identity |  -  |
|**404** | JSON API Error Response |  -  |
|**0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getIdentitySchema**
> object getIdentitySchema()

Return a specific identity schema.

### Example

```typescript
import {
    IdentityApi,
    Configuration
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new IdentityApi(configuration);

let id: string; //ID must be set to the ID of schema you want to get (default to undefined)

const { status, data } = await apiInstance.getIdentitySchema(
    id
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] | ID must be set to the ID of schema you want to get | defaults to undefined|


### Return type

**object**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Raw JSON Schema |  -  |
|**404** | JSON API Error Response |  -  |
|**0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getSession**
> Session getSession()

This endpoint is useful for:  - Getting a session object with all specified expandables that exist in an administrative context.

### Example

```typescript
import {
    IdentityApi,
    Configuration
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new IdentityApi(configuration);

let id: string; //ID is the session\'s ID. (default to undefined)
let expand: Array<'identity' | 'devices'>; //ExpandOptions is a query parameter encoded list of all properties that must be expanded in the Session. Example - ?expand=Identity&expand=Devices If no value is provided, the expandable properties are skipped. (optional) (default to undefined)

const { status, data } = await apiInstance.getSession(
    id,
    expand
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] | ID is the session\&#39;s ID. | defaults to undefined|
| **expand** | **Array<&#39;identity&#39; &#124; &#39;devices&#39; &#124; &#39;11184809&#39;>** | ExpandOptions is a query parameter encoded list of all properties that must be expanded in the Session. Example - ?expand&#x3D;Identity&amp;expand&#x3D;Devices If no value is provided, the expandable properties are skipped. | (optional) defaults to undefined|


### Return type

**Session**

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | A Session. For requests from an origin in &#x60;security.restricted_origins&#x60;, public endpoints return only &#x60;id&#x60; and &#x60;active&#x60;. |  -  |
|**400** | JSON API Error Response |  -  |
|**0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **listIdentities**
> Array<Identity> listIdentities()

Lists all [identities](https://www.ory.com/docs/kratos/concepts/identity-user-model) in the system. Note: filters cannot be combined.

### Example

```typescript
import {
    IdentityApi,
    Configuration
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new IdentityApi(configuration);

let perPage: number; //Deprecated Items per Page  DEPRECATED: Please use `page_token` instead. This parameter will be removed in the future.  This is the number of items per page. (optional) (default to 250)
let page: number; //Deprecated Pagination Page  DEPRECATED: Please use `page_token` instead. This parameter will be removed in the future.  This value is currently an integer, but it is not sequential. The value is not the page number, but a reference. The next page can be any number and some numbers might return an empty list.  For example, page 2 might not follow after page 1. And even if page 3 and 5 exist, but page 4 might not exist. The first page can be retrieved by omitting this parameter. Following page pointers will be returned in the `Link` header. (optional) (default to undefined)
let pageSize: number; //Page Size  This is the number of items per page to return. A larger value is capped at the maximum, so a response can contain fewer items than requested while more items exist. Follow the `next` link in the `Link` header to fetch the rest. For details on pagination please head over to the [pagination documentation](https://www.ory.com/docs/ecosystem/api-design#pagination). (optional) (default to 250)
let pageToken: string; //Next Page Token  The next page token. For details on pagination please head over to the [pagination documentation](https://www.ory.com/docs/ecosystem/api-design#pagination). (optional) (default to undefined)
let consistency: '' | 'strong' | 'eventual'; //Read Consistency Level (preview)  The read consistency level determines the consistency guarantee for reads:  - strong (slow): The read is guaranteed to return the most recent data committed at the start of the read. - eventual (very fast): The result will return data that is about 4.8 seconds old.  The default consistency guarantee can be changed in the Ory Network Console or using the Ory CLI with `ory patch project --replace \'/previews/default_read_consistency_level=\"strong\"\'`.  Setting the default consistency level to `eventual` may cause regressions in the future as we add consistency controls to more APIs. Currently, the following APIs will be affected by this setting:  - `GET /admin/identities`  This feature is in preview and only available in Ory Network.  ConsistencyLevelUnset is the unset / default consistency level. strong ConsistencyLevelStrong is the strong consistency level. eventual ConsistencyLevelEventual is the eventual consistency level using follower read timestamps. (optional) (default to undefined)
let ids: Array<string>; //Retrieve multiple identities by their IDs.  This parameter has the following limitations:  - Duplicate or non-existent IDs are ignored. - The order of returned IDs may be different from the request. - This filter does not support pagination. You must implement your own pagination as the maximum number of items returned by this endpoint may not exceed a certain threshold (currently 500). (optional) (default to undefined)
let externalIds: Array<string>; //Retrieve multiple identities by their external IDs.  Unlike the `/admin/identities/by/external/{externalID}` endpoint, this filter also works for external IDs that contain a slash (`/`), which proxies commonly reject in URL paths even when percent-encoded.  This parameter has the following limitations:  - Duplicate or non-existent external IDs are ignored. - The order of returned identities may be different from the request. - This filter does not support pagination. You must implement your own pagination as the maximum number of items returned by this endpoint may not exceed a certain threshold (currently 500). (optional) (default to undefined)
let credentialsIdentifier: string; //CredentialsIdentifier is the identifier (username, email) of the credentials to look up using exact match. Only one of CredentialsIdentifier and CredentialsIdentifierSimilar can be used. (optional) (default to undefined)
let previewCredentialsIdentifierSimilar: string; //This is an EXPERIMENTAL parameter that WILL CHANGE. Do NOT rely on consistent, deterministic behavior. THIS PARAMETER WILL BE REMOVED IN AN UPCOMING RELEASE WITHOUT ANY MIGRATION PATH.  CredentialsIdentifierSimilar is the (partial) identifier (username, email) of the credentials to look up using similarity search. Only one of CredentialsIdentifier and CredentialsIdentifierSimilar can be used. (optional) (default to undefined)
let includeCredential: Array<string>; //Include Credentials in Response  Include any credential, for example `password` or `oidc`, in the response. When set to `oidc`, This will return the initial OAuth 2.0 Access Token, OAuth 2.0 Refresh Token, and the OpenID Connect ID Token if available. (optional) (default to undefined)
let organizationId: string; //List identities that belong to a specific organization. (optional) (default to undefined)

const { status, data } = await apiInstance.listIdentities(
    perPage,
    page,
    pageSize,
    pageToken,
    consistency,
    ids,
    externalIds,
    credentialsIdentifier,
    previewCredentialsIdentifierSimilar,
    includeCredential,
    organizationId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **perPage** | [**number**] | Deprecated Items per Page  DEPRECATED: Please use &#x60;page_token&#x60; instead. This parameter will be removed in the future.  This is the number of items per page. | (optional) defaults to 250|
| **page** | [**number**] | Deprecated Pagination Page  DEPRECATED: Please use &#x60;page_token&#x60; instead. This parameter will be removed in the future.  This value is currently an integer, but it is not sequential. The value is not the page number, but a reference. The next page can be any number and some numbers might return an empty list.  For example, page 2 might not follow after page 1. And even if page 3 and 5 exist, but page 4 might not exist. The first page can be retrieved by omitting this parameter. Following page pointers will be returned in the &#x60;Link&#x60; header. | (optional) defaults to undefined|
| **pageSize** | [**number**] | Page Size  This is the number of items per page to return. A larger value is capped at the maximum, so a response can contain fewer items than requested while more items exist. Follow the &#x60;next&#x60; link in the &#x60;Link&#x60; header to fetch the rest. For details on pagination please head over to the [pagination documentation](https://www.ory.com/docs/ecosystem/api-design#pagination). | (optional) defaults to 250|
| **pageToken** | [**string**] | Next Page Token  The next page token. For details on pagination please head over to the [pagination documentation](https://www.ory.com/docs/ecosystem/api-design#pagination). | (optional) defaults to undefined|
| **consistency** | [**&#39;&#39; | &#39;strong&#39; | &#39;eventual&#39;**]**Array<&#39;&#39; &#124; &#39;strong&#39; &#124; &#39;eventual&#39; &#124; &#39;11184809&#39;>** | Read Consistency Level (preview)  The read consistency level determines the consistency guarantee for reads:  - strong (slow): The read is guaranteed to return the most recent data committed at the start of the read. - eventual (very fast): The result will return data that is about 4.8 seconds old.  The default consistency guarantee can be changed in the Ory Network Console or using the Ory CLI with &#x60;ory patch project --replace \&#39;/previews/default_read_consistency_level&#x3D;\&quot;strong\&quot;\&#39;&#x60;.  Setting the default consistency level to &#x60;eventual&#x60; may cause regressions in the future as we add consistency controls to more APIs. Currently, the following APIs will be affected by this setting:  - &#x60;GET /admin/identities&#x60;  This feature is in preview and only available in Ory Network.  ConsistencyLevelUnset is the unset / default consistency level. strong ConsistencyLevelStrong is the strong consistency level. eventual ConsistencyLevelEventual is the eventual consistency level using follower read timestamps. | (optional) defaults to undefined|
| **ids** | **Array&lt;string&gt;** | Retrieve multiple identities by their IDs.  This parameter has the following limitations:  - Duplicate or non-existent IDs are ignored. - The order of returned IDs may be different from the request. - This filter does not support pagination. You must implement your own pagination as the maximum number of items returned by this endpoint may not exceed a certain threshold (currently 500). | (optional) defaults to undefined|
| **externalIds** | **Array&lt;string&gt;** | Retrieve multiple identities by their external IDs.  Unlike the &#x60;/admin/identities/by/external/{externalID}&#x60; endpoint, this filter also works for external IDs that contain a slash (&#x60;/&#x60;), which proxies commonly reject in URL paths even when percent-encoded.  This parameter has the following limitations:  - Duplicate or non-existent external IDs are ignored. - The order of returned identities may be different from the request. - This filter does not support pagination. You must implement your own pagination as the maximum number of items returned by this endpoint may not exceed a certain threshold (currently 500). | (optional) defaults to undefined|
| **credentialsIdentifier** | [**string**] | CredentialsIdentifier is the identifier (username, email) of the credentials to look up using exact match. Only one of CredentialsIdentifier and CredentialsIdentifierSimilar can be used. | (optional) defaults to undefined|
| **previewCredentialsIdentifierSimilar** | [**string**] | This is an EXPERIMENTAL parameter that WILL CHANGE. Do NOT rely on consistent, deterministic behavior. THIS PARAMETER WILL BE REMOVED IN AN UPCOMING RELEASE WITHOUT ANY MIGRATION PATH.  CredentialsIdentifierSimilar is the (partial) identifier (username, email) of the credentials to look up using similarity search. Only one of CredentialsIdentifier and CredentialsIdentifierSimilar can be used. | (optional) defaults to undefined|
| **includeCredential** | **Array&lt;string&gt;** | Include Credentials in Response  Include any credential, for example &#x60;password&#x60; or &#x60;oidc&#x60;, in the response. When set to &#x60;oidc&#x60;, This will return the initial OAuth 2.0 Access Token, OAuth 2.0 Refresh Token, and the OpenID Connect ID Token if available. | (optional) defaults to undefined|
| **organizationId** | [**string**] | List identities that belong to a specific organization. | (optional) defaults to undefined|


### Return type

**Array<Identity>**

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Paginated Identity List Response |  -  |
|**0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **listIdentitySchemas**
> Array<IdentitySchemaContainer> listIdentitySchemas()

Returns a list of all identity schemas currently in use.

### Example

```typescript
import {
    IdentityApi,
    Configuration
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new IdentityApi(configuration);

let perPage: number; //Deprecated Items per Page  DEPRECATED: Please use `page_token` instead. This parameter will be removed in the future.  This is the number of items per page. (optional) (default to 250)
let page: number; //Deprecated Pagination Page  DEPRECATED: Please use `page_token` instead. This parameter will be removed in the future.  This value is currently an integer, but it is not sequential. The value is not the page number, but a reference. The next page can be any number and some numbers might return an empty list.  For example, page 2 might not follow after page 1. And even if page 3 and 5 exist, but page 4 might not exist. The first page can be retrieved by omitting this parameter. Following page pointers will be returned in the `Link` header. (optional) (default to undefined)
let pageSize: number; //Page Size  This is the number of items per page to return. For details on pagination please head over to the [pagination documentation](https://www.ory.com/docs/ecosystem/api-design#pagination). (optional) (default to 250)
let pageToken: string; //Next Page Token  The next page token. For details on pagination please head over to the [pagination documentation](https://www.ory.com/docs/ecosystem/api-design#pagination). (optional) (default to undefined)

const { status, data } = await apiInstance.listIdentitySchemas(
    perPage,
    page,
    pageSize,
    pageToken
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **perPage** | [**number**] | Deprecated Items per Page  DEPRECATED: Please use &#x60;page_token&#x60; instead. This parameter will be removed in the future.  This is the number of items per page. | (optional) defaults to 250|
| **page** | [**number**] | Deprecated Pagination Page  DEPRECATED: Please use &#x60;page_token&#x60; instead. This parameter will be removed in the future.  This value is currently an integer, but it is not sequential. The value is not the page number, but a reference. The next page can be any number and some numbers might return an empty list.  For example, page 2 might not follow after page 1. And even if page 3 and 5 exist, but page 4 might not exist. The first page can be retrieved by omitting this parameter. Following page pointers will be returned in the &#x60;Link&#x60; header. | (optional) defaults to undefined|
| **pageSize** | [**number**] | Page Size  This is the number of items per page to return. For details on pagination please head over to the [pagination documentation](https://www.ory.com/docs/ecosystem/api-design#pagination). | (optional) defaults to 250|
| **pageToken** | [**string**] | Next Page Token  The next page token. For details on pagination please head over to the [pagination documentation](https://www.ory.com/docs/ecosystem/api-design#pagination). | (optional) defaults to undefined|


### Return type

**Array<IdentitySchemaContainer>**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | List Identity JSON Schemas Response |  -  |
|**0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **listIdentitySessions**
> Array<Session> listIdentitySessions()

This endpoint returns all sessions that belong to the given Identity.

### Example

```typescript
import {
    IdentityApi,
    Configuration
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new IdentityApi(configuration);

let id: string; //ID is the identity\'s ID. (default to undefined)
let perPage: number; //Deprecated Items per Page  DEPRECATED: Please use `page_token` instead. This parameter will be removed in the future.  This is the number of items per page. (optional) (default to 250)
let page: number; //Deprecated Pagination Page  DEPRECATED: Please use `page_token` instead. This parameter will be removed in the future.  This value is currently an integer, but it is not sequential. The value is not the page number, but a reference. The next page can be any number and some numbers might return an empty list.  For example, page 2 might not follow after page 1. And even if page 3 and 5 exist, but page 4 might not exist. The first page can be retrieved by omitting this parameter. Following page pointers will be returned in the `Link` header. (optional) (default to undefined)
let pageSize: number; //Page Size  This is the number of items per page to return. For details on pagination please head over to the [pagination documentation](https://www.ory.com/docs/ecosystem/api-design#pagination). (optional) (default to 250)
let pageToken: string; //Next Page Token  The next page token. For details on pagination please head over to the [pagination documentation](https://www.ory.com/docs/ecosystem/api-design#pagination). (optional) (default to undefined)
let active: boolean; //Active is a boolean flag that filters out sessions based on the state. If no value is provided, all sessions are returned. (optional) (default to undefined)

const { status, data } = await apiInstance.listIdentitySessions(
    id,
    perPage,
    page,
    pageSize,
    pageToken,
    active
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **id** | [**string**] | ID is the identity\&#39;s ID. | defaults to undefined|
| **perPage** | [**number**] | Deprecated Items per Page  DEPRECATED: Please use &#x60;page_token&#x60; instead. This parameter will be removed in the future.  This is the number of items per page. | (optional) defaults to 250|
| **page** | [**number**] | Deprecated Pagination Page  DEPRECATED: Please use &#x60;page_token&#x60; instead. This parameter will be removed in the future.  This value is currently an integer, but it is not sequential. The value is not the page number, but a reference. The next page can be any number and some numbers might return an empty list.  For example, page 2 might not follow after page 1. And even if page 3 and 5 exist, but page 4 might not exist. The first page can be retrieved by omitting this parameter. Following page pointers will be returned in the &#x60;Link&#x60; header. | (optional) defaults to undefined|
| **pageSize** | [**number**] | Page Size  This is the number of items per page to return. For details on pagination please head over to the [pagination documentation](https://www.ory.com/docs/ecosystem/api-design#pagination). | (optional) defaults to 250|
| **pageToken** | [**string**] | Next Page Token  The next page token. For details on pagination please head over to the [pagination documentation](https://www.ory.com/docs/ecosystem/api-design#pagination). | (optional) defaults to undefined|
| **active** | [**boolean**] | Active is a boolean flag that filters out sessions based on the state. If no value is provided, all sessions are returned. | (optional) defaults to undefined|


### Return type

**Array<Session>**

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | List Identity Sessions Response |  -  |
|**400** | JSON API Error Response |  -  |
|**404** | JSON API Error Response |  -  |
|**0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **listSessions**
> Array<Session> listSessions()

Listing all sessions that exist.

### Example

```typescript
import {
    IdentityApi,
    Configuration
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new IdentityApi(configuration);

let pageSize: number; //Items per Page  This is the number of items per page to return. For details on pagination please head over to the [pagination documentation](https://www.ory.com/docs/ecosystem/api-design#pagination). (optional) (default to 250)
let pageToken: string; //Next Page Token  The next page token. For details on pagination please head over to the [pagination documentation](https://www.ory.com/docs/ecosystem/api-design#pagination). (optional) (default to undefined)
let active: boolean; //Active is a boolean flag that filters out sessions based on the state. If no value is provided, all sessions are returned. (optional) (default to undefined)
let expand: Array<'identity' | 'devices'>; //ExpandOptions is a query parameter encoded list of all properties that must be expanded in the Session. If no value is provided, the expandable properties are skipped. (optional) (default to undefined)

const { status, data } = await apiInstance.listSessions(
    pageSize,
    pageToken,
    active,
    expand
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **pageSize** | [**number**] | Items per Page  This is the number of items per page to return. For details on pagination please head over to the [pagination documentation](https://www.ory.com/docs/ecosystem/api-design#pagination). | (optional) defaults to 250|
| **pageToken** | [**string**] | Next Page Token  The next page token. For details on pagination please head over to the [pagination documentation](https://www.ory.com/docs/ecosystem/api-design#pagination). | (optional) defaults to undefined|
| **active** | [**boolean**] | Active is a boolean flag that filters out sessions based on the state. If no value is provided, all sessions are returned. | (optional) defaults to undefined|
| **expand** | **Array<&#39;identity&#39; &#124; &#39;devices&#39; &#124; &#39;11184809&#39;>** | ExpandOptions is a query parameter encoded list of all properties that must be expanded in the Session. If no value is provided, the expandable properties are skipped. | (optional) defaults to undefined|


### Return type

**Array<Session>**

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Session List Response  The response given when listing sessions in an administrative context. |  -  |
|**400** | JSON API Error Response |  -  |
|**0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **manageSessions**
> ManageSessionsResponse manageSessions(manageSessionsBody)

Disable or delete sessions for a list of identities or a list of sessions in a single call. The `action` field selects the operation:  - `disable` — deactivate matching sessions (sets `active = false`, preserves audit data). - `delete` — permanently delete matching sessions.  Exactly one of `identities` or `sessions` must be provided. To scope the operation to every session in the network, pass `identities: [\"*\"]`; the wildcard is not accepted in the `sessions` field. Up to 500 explicit IDs are accepted per call.  All requests return `200 OK` with `{processed, more}`. `processed` reports how many rows the call affected; for `disable` it counts only sessions that were active before the call. `more` is `true` only when a wildcard request reached the per-call batch limit and additional rows may remain; callers drain the network by re-issuing the same request while `more` is `true`. Explicit-IDs requests always return `more: false`.

### Example

```typescript
import {
    IdentityApi,
    Configuration,
    ManageSessionsBody
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new IdentityApi(configuration);

let manageSessionsBody: ManageSessionsBody; //

const { status, data } = await apiInstance.manageSessions(
    manageSessionsBody
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **manageSessionsBody** | **ManageSessionsBody**|  | |


### Return type

**ManageSessionsResponse**

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Manage Sessions Response |  -  |
|**400** | JSON API Error Response |  -  |
|**401** | JSON API Error Response |  -  |
|**0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **patchIdentity**
> Identity patchIdentity()

Partially updates an [identity\'s](https://www.ory.com/docs/kratos/concepts/identity-user-model) field using [JSON Patch](https://jsonpatch.com/). The fields `id`, `stateChangedAt` and `credentials` can not be updated using this method.

### Example

```typescript
import {
    IdentityApi,
    Configuration
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new IdentityApi(configuration);

let id: string; //ID must be set to the ID of identity you want to update (default to undefined)
let jsonPatch: Array<JsonPatch>; // (optional)

const { status, data } = await apiInstance.patchIdentity(
    id,
    jsonPatch
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **jsonPatch** | **Array<JsonPatch>**|  | |
| **id** | [**string**] | ID must be set to the ID of identity you want to update | defaults to undefined|


### Return type

**Identity**

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Identity represents an Ory Kratos identity |  -  |
|**400** | JSON API Error Response |  -  |
|**404** | JSON API Error Response |  -  |
|**409** | JSON API Error Response |  -  |
|**0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **updateIdentity**
> Identity updateIdentity()

This endpoint updates an [identity](https://www.ory.com/docs/kratos/concepts/identity-user-model). The full identity payload (except credentials) is expected.  It is possible to update the identity\'s credentials as well. Using this operation, credentials will not be overwritten but instead added to the list. For example, if a user has a social sign in connection set up, updating the credentials will keep the social sign in connection and add the new credentials to the list. This prevents accidentally overwriting credentials and locking out users. A complete view of all credential types is here:  - `password`: The existing password credential will be completely replaced with the new configuration. You can provide either a hashed password, a plaintext password (which will be hashed), or enable the password migration hook. - `oidc`, `saml`: The existing OIDC and SAML credentials will be kept and the new credentials will be added to the list. - `totp`: The existing TOTP credentials will be replaced with the new configuration. - `lookup_secret`: The existing Lookup Secret codes will be kept and the new codes will be added to the list. A code that is already stored is not added again, but if the imported code has `used_at` set, the stored code is marked as used. An identity can have at most 1000 Lookup Secret codes, including used ones. If a request would store more, it fails with a 400 Bad Request error. - `webauthn`, `passkey`: The existing credentials are preserved, new credentials are added, and credentials with matching IDs are updated with new values. If a new `user_handle` is provided, it\'s added to the identity\'s identifiers list while preserving previous user handles. - `code`: To import code credentials, configure your identity schema to use one of the identity traits as an identifier source (`{\"ory.sh/kratos\":{\"code\":{\"identifier\":true\", \"via\":\"email\"}}}`).

### Example

```typescript
import {
    IdentityApi,
    Configuration,
    UpdateIdentityBody
} from '@ory/client';

const configuration = new Configuration();
const apiInstance = new IdentityApi(configuration);

let id: string; //ID must be set to the ID of identity you want to update (default to undefined)
let updateIdentityBody: UpdateIdentityBody; // (optional)

const { status, data } = await apiInstance.updateIdentity(
    id,
    updateIdentityBody
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **updateIdentityBody** | **UpdateIdentityBody**|  | |
| **id** | [**string**] | ID must be set to the ID of identity you want to update | defaults to undefined|


### Return type

**Identity**

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Identity represents an Ory Kratos identity |  -  |
|**400** | JSON API Error Response |  -  |
|**404** | JSON API Error Response |  -  |
|**409** | JSON API Error Response |  -  |
|**0** | JSON API Error Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

