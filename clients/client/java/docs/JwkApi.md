# JwkApi

All URIs are relative to *https://playground.projects.oryapis.com*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**createJsonWebKeySet**](JwkApi.md#createJsonWebKeySet) | **POST** /admin/keys/{set} | Create JSON Web Key |
| [**deleteJsonWebKey**](JwkApi.md#deleteJsonWebKey) | **DELETE** /admin/keys/{set}/{kid} | Delete JSON Web Key |
| [**deleteJsonWebKeySet**](JwkApi.md#deleteJsonWebKeySet) | **DELETE** /admin/keys/{set} | Delete JSON Web Key Set |
| [**getJsonWebKey**](JwkApi.md#getJsonWebKey) | **GET** /admin/keys/{set}/{kid} | Get JSON Web Key |
| [**getJsonWebKeySet**](JwkApi.md#getJsonWebKeySet) | **GET** /admin/keys/{set} | Retrieve a JSON Web Key Set |
| [**setJsonWebKey**](JwkApi.md#setJsonWebKey) | **PUT** /admin/keys/{set}/{kid} | Set JSON Web Key |
| [**setJsonWebKeySet**](JwkApi.md#setJsonWebKeySet) | **PUT** /admin/keys/{set} | Create or Replace a JSON Web Key Set |


<a id="createJsonWebKeySet"></a>
# **createJsonWebKeySet**
> JsonWebKeySet createJsonWebKeySet(set, createJsonWebKeySet)

Create JSON Web Key

This endpoint generates an RSA, ECDSA, or EdDSA key and adds it to a JSON Web Key Set. The &#x60;alg&#x60; field selects the algorithm. If the specified JSON Web Key Set does not exist, it will be created.  If the set already exists, the newly generated key is added to it and all existing keys are kept. This allows you to rotate keys: tokens signed with an older key in the set remain verifiable. Exception: when Ory Hydra is configured to use a Hardware Security Module (HSM), generating a key replaces the set, which then contains only the new key. To replace a set and all of its keys instead, use the &#x60;setJsonWebKeySet&#x60; operation (&#x60;PUT /admin/keys/{set}&#x60;).  The response contains only the generated key, not the whole set. Ory Hydra signs with the newest private key of a set, so a key generated in &#x60;hydra.openid.id-token&#x60; or &#x60;hydra.jwt.access-token&#x60; signs new tokens from then on. If the set already holds a key with the requested &#x60;kid&#x60;, the request fails with &#x60;409&#x60;.  A JSON Web Key (JWK) is a JSON data structure that represents a cryptographic key, and a JSON Web Key Set is a JSON data structure that holds several of them. Ory Hydra identifies a key by its set and key ID. It signs OpenID Connect ID tokens with the key set &#x60;hydra.openid.id-token&#x60; and JWT access tokens with the key set &#x60;hydra.jwt.access-token&#x60;, and you can store your own key sets.  By default, the response includes the private key material of the generated key. In a self-hosted deployment, set &#x60;jwks.admin_api.expose_private_keys&#x60; to &#x60;false&#x60; to return the public key only. Keys stored in a Hardware Security Module (HSM) are always returned as public keys. The generated key is stored in full either way.

### Example
```java
// Import classes:
import sh.ory.ApiClient;
import sh.ory.ApiException;
import sh.ory.Configuration;
import sh.ory.auth.*;
import sh.ory.models.*;
import sh.ory.api.JwkApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://playground.projects.oryapis.com");
    
    // Configure HTTP bearer authorization: oryAccessToken
    HttpBearerAuth oryAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("oryAccessToken");
    oryAccessToken.setBearerToken("BEARER TOKEN");

    JwkApi apiInstance = new JwkApi(defaultClient);
    String set = "my-key-set"; // String | The ID of the JSON Web Key Set.
    CreateJsonWebKeySet createJsonWebKeySet = new CreateJsonWebKeySet(); // CreateJsonWebKeySet | 
    try {
      JsonWebKeySet result = apiInstance.createJsonWebKeySet(set, createJsonWebKeySet);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling JwkApi#createJsonWebKeySet");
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
| **set** | **String**| The ID of the JSON Web Key Set. | |
| **createJsonWebKeySet** | [**CreateJsonWebKeySet**](CreateJsonWebKeySet.md)|  | |

### Return type

[**JsonWebKeySet**](JsonWebKeySet.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | JSON Web Key Set |  -  |
| **400** | The request is invalid. |  -  |
| **409** | The request conflicts with an existing resource. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

<a id="deleteJsonWebKey"></a>
# **deleteJsonWebKey**
> deleteJsonWebKey(set, kid)

Delete JSON Web Key

Use this endpoint to delete a single JSON Web Key.  Deleting a key also deletes the trust relationships of the JWT bearer grant that use it. If you delete the last private key of &#x60;hydra.openid.id-token&#x60; or &#x60;hydra.jwt.access-token&#x60;, Ory Hydra generates a new key pair the next time it needs one, and tokens signed with the deleted key can no longer be verified. Deleting a key that does not exist succeeds with &#x60;204&#x60;.  A JSON Web Key (JWK) is a JSON data structure that represents a cryptographic key, and a JSON Web Key Set is a JSON data structure that holds several of them. Ory Hydra identifies a key by its set and key ID. It signs OpenID Connect ID tokens with the key set &#x60;hydra.openid.id-token&#x60; and JWT access tokens with the key set &#x60;hydra.jwt.access-token&#x60;, and you can store your own key sets.

### Example
```java
// Import classes:
import sh.ory.ApiClient;
import sh.ory.ApiException;
import sh.ory.Configuration;
import sh.ory.auth.*;
import sh.ory.models.*;
import sh.ory.api.JwkApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://playground.projects.oryapis.com");
    
    // Configure HTTP bearer authorization: oryAccessToken
    HttpBearerAuth oryAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("oryAccessToken");
    oryAccessToken.setBearerToken("BEARER TOKEN");

    JwkApi apiInstance = new JwkApi(defaultClient);
    String set = "my-key-set"; // String | The ID of the JSON Web Key Set.
    String kid = "b2b6c3f1-6e0a-4c4f-8a43-1f8c2d9e7a15"; // String | The key ID (`kid`) of the JSON Web Key.
    try {
      apiInstance.deleteJsonWebKey(set, kid);
    } catch (ApiException e) {
      System.err.println("Exception when calling JwkApi#deleteJsonWebKey");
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
| **set** | **String**| The ID of the JSON Web Key Set. | |
| **kid** | **String**| The key ID (&#x60;kid&#x60;) of the JSON Web Key. | |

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
| **204** | Empty responses are sent when, for example, resources are deleted. The HTTP status code for empty responses is typically 201. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

<a id="deleteJsonWebKeySet"></a>
# **deleteJsonWebKeySet**
> deleteJsonWebKeySet(set)

Delete JSON Web Key Set

Use this endpoint to delete a complete JSON Web Key Set and all the keys in that set.  Deleting a key set also deletes the trust relationships of the JWT bearer grant whose keys it holds. If you delete &#x60;hydra.openid.id-token&#x60; or &#x60;hydra.jwt.access-token&#x60;, Ory Hydra generates a new key pair the next time it needs one, and tokens signed with the deleted keys can no longer be verified. Deleting a key set that does not exist succeeds with &#x60;204&#x60;.  A JSON Web Key (JWK) is a JSON data structure that represents a cryptographic key, and a JSON Web Key Set is a JSON data structure that holds several of them. Ory Hydra identifies a key by its set and key ID. It signs OpenID Connect ID tokens with the key set &#x60;hydra.openid.id-token&#x60; and JWT access tokens with the key set &#x60;hydra.jwt.access-token&#x60;, and you can store your own key sets.

### Example
```java
// Import classes:
import sh.ory.ApiClient;
import sh.ory.ApiException;
import sh.ory.Configuration;
import sh.ory.auth.*;
import sh.ory.models.*;
import sh.ory.api.JwkApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://playground.projects.oryapis.com");
    
    // Configure HTTP bearer authorization: oryAccessToken
    HttpBearerAuth oryAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("oryAccessToken");
    oryAccessToken.setBearerToken("BEARER TOKEN");

    JwkApi apiInstance = new JwkApi(defaultClient);
    String set = "my-key-set"; // String | The ID of the JSON Web Key Set.
    try {
      apiInstance.deleteJsonWebKeySet(set);
    } catch (ApiException e) {
      System.err.println("Exception when calling JwkApi#deleteJsonWebKeySet");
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
| **set** | **String**| The ID of the JSON Web Key Set. | |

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
| **204** | Empty responses are sent when, for example, resources are deleted. The HTTP status code for empty responses is typically 201. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

<a id="getJsonWebKey"></a>
# **getJsonWebKey**
> JsonWebKeySet getJsonWebKey(set, kid)

Get JSON Web Key

This endpoint returns a JSON Web Key Set that contains only the key with the given key ID (&#x60;kid&#x60;). If the key has no public part and private keys are withheld, the set is empty.  By default, the response includes the private key material of the keys that Ory Hydra stores in its database. In a self-hosted deployment, set &#x60;jwks.admin_api.expose_private_keys&#x60; to &#x60;false&#x60; to return public keys only; a key that has no public part, such as a symmetric key, is then left out of the response. Keys stored in a Hardware Security Module (HSM) are always returned as public keys.

### Example
```java
// Import classes:
import sh.ory.ApiClient;
import sh.ory.ApiException;
import sh.ory.Configuration;
import sh.ory.auth.*;
import sh.ory.models.*;
import sh.ory.api.JwkApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://playground.projects.oryapis.com");
    
    // Configure HTTP bearer authorization: oryAccessToken
    HttpBearerAuth oryAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("oryAccessToken");
    oryAccessToken.setBearerToken("BEARER TOKEN");

    JwkApi apiInstance = new JwkApi(defaultClient);
    String set = "hydra.openid.id-token"; // String | The ID of the JSON Web Key Set.
    String kid = "b2b6c3f1-6e0a-4c4f-8a43-1f8c2d9e7a15"; // String | The key ID (`kid`) of the JSON Web Key.
    try {
      JsonWebKeySet result = apiInstance.getJsonWebKey(set, kid);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling JwkApi#getJsonWebKey");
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
| **set** | **String**| The ID of the JSON Web Key Set. | |
| **kid** | **String**| The key ID (&#x60;kid&#x60;) of the JSON Web Key. | |

### Return type

[**JsonWebKeySet**](JsonWebKeySet.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | JSON Web Key Set |  -  |
| **404** | The requested resource does not exist. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

<a id="getJsonWebKeySet"></a>
# **getJsonWebKeySet**
> JsonWebKeySet getJsonWebKeySet(set)

Retrieve a JSON Web Key Set

This endpoint returns a JSON Web Key Set. The keys are listed newest first, and Ory Hydra signs with the newest key of a set that has a private key.  A JSON Web Key (JWK) is a JSON data structure that represents a cryptographic key, and a JSON Web Key Set is a JSON data structure that holds several of them. Ory Hydra identifies a key by its set and key ID. It signs OpenID Connect ID tokens with the key set &#x60;hydra.openid.id-token&#x60; and JWT access tokens with the key set &#x60;hydra.jwt.access-token&#x60;, and you can store your own key sets.  By default, the response includes the private key material of the keys that Ory Hydra stores in its database. In a self-hosted deployment, set &#x60;jwks.admin_api.expose_private_keys&#x60; to &#x60;false&#x60; to return public keys only; a key that has no public part, such as a symmetric key, is then left out of the response. Keys stored in a Hardware Security Module (HSM) are always returned as public keys.

### Example
```java
// Import classes:
import sh.ory.ApiClient;
import sh.ory.ApiException;
import sh.ory.Configuration;
import sh.ory.auth.*;
import sh.ory.models.*;
import sh.ory.api.JwkApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://playground.projects.oryapis.com");
    
    // Configure HTTP bearer authorization: oryAccessToken
    HttpBearerAuth oryAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("oryAccessToken");
    oryAccessToken.setBearerToken("BEARER TOKEN");

    JwkApi apiInstance = new JwkApi(defaultClient);
    String set = "hydra.openid.id-token"; // String | The ID of the JSON Web Key Set.
    try {
      JsonWebKeySet result = apiInstance.getJsonWebKeySet(set);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling JwkApi#getJsonWebKeySet");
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
| **set** | **String**| The ID of the JSON Web Key Set. | |

### Return type

[**JsonWebKeySet**](JsonWebKeySet.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | JSON Web Key Set |  -  |
| **404** | The requested resource does not exist. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

<a id="setJsonWebKey"></a>
# **setJsonWebKey**
> JsonWebKey setJsonWebKey(set, kid, jsonWebKey)

Set JSON Web Key

Use this operation to store your own key instead of letting Ory Hydra generate it.  The key is created or updated under the &#x60;{kid}&#x60; path parameter. If the request body carries a &#x60;kid&#x60;, it must equal the path parameter, or the request is rejected with &#x60;400&#x60;. A body without a &#x60;kid&#x60; takes the path parameter as its &#x60;kid&#x60;.  A JSON Web Key (JWK) is a JSON data structure that represents a cryptographic key, and a JSON Web Key Set is a JSON data structure that holds several of them. Ory Hydra identifies a key by its set and key ID. It signs OpenID Connect ID tokens with the key set &#x60;hydra.openid.id-token&#x60; and JWT access tokens with the key set &#x60;hydra.jwt.access-token&#x60;, and you can store your own key sets.  The response echoes the key as it was stored, including any private key material the request carried. &#x60;jwks.admin_api.expose_private_keys&#x60; governs what a read discloses and does not apply here, because this response returns only what the request already contained.  While that setting is disabled, writing a public key over the last private key of a set is rejected with &#x60;400&#x60;, because reading the set returns public keys only and writing that response back would discard the key it signs with.

### Example
```java
// Import classes:
import sh.ory.ApiClient;
import sh.ory.ApiException;
import sh.ory.Configuration;
import sh.ory.auth.*;
import sh.ory.models.*;
import sh.ory.api.JwkApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://playground.projects.oryapis.com");
    
    // Configure HTTP bearer authorization: oryAccessToken
    HttpBearerAuth oryAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("oryAccessToken");
    oryAccessToken.setBearerToken("BEARER TOKEN");

    JwkApi apiInstance = new JwkApi(defaultClient);
    String set = "hydra.openid.id-token"; // String | The ID of the JSON Web Key Set.
    String kid = "b2b6c3f1-6e0a-4c4f-8a43-1f8c2d9e7a15"; // String | The key ID (`kid`) of the JSON Web Key.
    JsonWebKey jsonWebKey = new JsonWebKey(); // JsonWebKey | 
    try {
      JsonWebKey result = apiInstance.setJsonWebKey(set, kid, jsonWebKey);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling JwkApi#setJsonWebKey");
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
| **set** | **String**| The ID of the JSON Web Key Set. | |
| **kid** | **String**| The key ID (&#x60;kid&#x60;) of the JSON Web Key. | |
| **jsonWebKey** | [**JsonWebKey**](JsonWebKey.md)|  | [optional] |

### Return type

[**JsonWebKey**](JsonWebKey.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | The request is invalid. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

<a id="setJsonWebKeySet"></a>
# **setJsonWebKeySet**
> JsonWebKeySet setJsonWebKeySet(set, jsonWebKeySet)

Create or Replace a JSON Web Key Set

Use this operation to store your own keys instead of letting Ory Hydra generate them.  This operation replaces the entire JSON Web Key Set: keys that exist in the set but are not part of the request body are deleted. To add a newly generated key to the set while keeping the existing keys, use the &#x60;createJsonWebKeySet&#x60; operation (&#x60;POST /admin/keys/{set}&#x60;). The keys in the request must have distinct key IDs; otherwise, the request fails with &#x60;409&#x60;.  Removing a key from a set also deletes the trust relationships of the JWT bearer grant that use the key.  A JSON Web Key (JWK) is a JSON data structure that represents a cryptographic key, and a JSON Web Key Set is a JSON data structure that holds several of them. Ory Hydra identifies a key by its set and key ID. It signs OpenID Connect ID tokens with the key set &#x60;hydra.openid.id-token&#x60; and JWT access tokens with the key set &#x60;hydra.jwt.access-token&#x60;, and you can store your own key sets.  The response echoes the key set as it was stored, including any private key material the request carried. &#x60;jwks.admin_api.expose_private_keys&#x60; governs what a read discloses and does not apply here, because this response returns only what the request already contained.  While that setting is disabled, a request that would leave the key set without a private key is rejected with &#x60;400&#x60;. Reading a key set returns public keys only, so writing that response back would discard the private keys the set signs with. Retiring one key to its public half stays possible as long as the set keeps another private key, and a key set is removed with the &#x60;deleteJsonWebKeySet&#x60; operation.

### Example
```java
// Import classes:
import sh.ory.ApiClient;
import sh.ory.ApiException;
import sh.ory.Configuration;
import sh.ory.auth.*;
import sh.ory.models.*;
import sh.ory.api.JwkApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://playground.projects.oryapis.com");
    
    // Configure HTTP bearer authorization: oryAccessToken
    HttpBearerAuth oryAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("oryAccessToken");
    oryAccessToken.setBearerToken("BEARER TOKEN");

    JwkApi apiInstance = new JwkApi(defaultClient);
    String set = "my-key-set"; // String | The ID of the JSON Web Key Set.
    JsonWebKeySet jsonWebKeySet = new JsonWebKeySet(); // JsonWebKeySet | 
    try {
      JsonWebKeySet result = apiInstance.setJsonWebKeySet(set, jsonWebKeySet);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling JwkApi#setJsonWebKeySet");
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
| **set** | **String**| The ID of the JSON Web Key Set. | |
| **jsonWebKeySet** | [**JsonWebKeySet**](JsonWebKeySet.md)|  | [optional] |

### Return type

[**JsonWebKeySet**](JsonWebKeySet.md)

### Authorization

[oryAccessToken](../README.md#oryAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | JSON Web Key Set |  -  |
| **400** | The request is invalid. |  -  |
| **409** | The request conflicts with an existing resource. |  -  |
| **0** | An error occurred. The &#x60;error&#x60; field contains the error code. |  -  |

