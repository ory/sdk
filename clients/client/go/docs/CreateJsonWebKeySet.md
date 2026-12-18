# CreateJsonWebKeySet

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Alg** | **string** | The algorithm of the key to generate: &#x60;RS256&#x60;, &#x60;RS384&#x60;, &#x60;RS512&#x60; (4096-bit RSA), &#x60;PS256&#x60;, &#x60;PS384&#x60;, &#x60;PS512&#x60; (2048-bit RSA), &#x60;ES256&#x60; (P-256), &#x60;ES384&#x60; (P-384), &#x60;ES512&#x60; (P-521), &#x60;EdDSA&#x60; (Ed25519), &#x60;ML-DSA-44&#x60;, &#x60;ML-DSA-65&#x60;, or &#x60;ML-DSA-87&#x60;. A Hardware Security Module (HSM) supports only &#x60;RS256&#x60;, &#x60;ES256&#x60;, and &#x60;ES512&#x60;. A build with the FIPS 140-3 Go Cryptographic Module v1.0.0 does not support ML-DSA. | 
**Kid** | **string** | The key ID of the generated key. If empty, Ory Hydra uses a random UUID. | 
**Use** | **string** | The \&quot;use\&quot; (public key use) parameter of the generated key. Ory Hydra generates key pairs for the signature algorithms listed in &#x60;alg&#x60; only, so use &#x60;sig&#x60;, the default. Ory Hydra stores the value as given. | 

## Methods

### NewCreateJsonWebKeySet

`func NewCreateJsonWebKeySet(alg string, kid string, use string, ) *CreateJsonWebKeySet`

NewCreateJsonWebKeySet instantiates a new CreateJsonWebKeySet object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateJsonWebKeySetWithDefaults

`func NewCreateJsonWebKeySetWithDefaults() *CreateJsonWebKeySet`

NewCreateJsonWebKeySetWithDefaults instantiates a new CreateJsonWebKeySet object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAlg

`func (o *CreateJsonWebKeySet) GetAlg() string`

GetAlg returns the Alg field if non-nil, zero value otherwise.

### GetAlgOk

`func (o *CreateJsonWebKeySet) GetAlgOk() (*string, bool)`

GetAlgOk returns a tuple with the Alg field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAlg

`func (o *CreateJsonWebKeySet) SetAlg(v string)`

SetAlg sets Alg field to given value.


### GetKid

`func (o *CreateJsonWebKeySet) GetKid() string`

GetKid returns the Kid field if non-nil, zero value otherwise.

### GetKidOk

`func (o *CreateJsonWebKeySet) GetKidOk() (*string, bool)`

GetKidOk returns a tuple with the Kid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKid

`func (o *CreateJsonWebKeySet) SetKid(v string)`

SetKid sets Kid field to given value.


### GetUse

`func (o *CreateJsonWebKeySet) GetUse() string`

GetUse returns the Use field if non-nil, zero value otherwise.

### GetUseOk

`func (o *CreateJsonWebKeySet) GetUseOk() (*string, bool)`

GetUseOk returns a tuple with the Use field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUse

`func (o *CreateJsonWebKeySet) SetUse(v string)`

SetUse sets Use field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


