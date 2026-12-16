# FrontdeskCreateOverridesBody

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**dry_run** | Option<**bool**> |  | [optional]
**overrides** | [**Vec<models::FrontdeskOverrideInput>**](frontdeskOverrideInput.md) | Overrides are created together or not at all. A feature and environment must not be listed more than once. | 
**reference** | **String** |  | 
**start** | Option<**String**> | Start is when the overrides start, now by default. Overrides for the same feature in different environments start a microsecond apart. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


