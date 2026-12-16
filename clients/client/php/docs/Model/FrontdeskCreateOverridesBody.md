# # FrontdeskCreateOverridesBody

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**dryRun** | **bool** |  | [optional]
**overrides** | [**\Ory\Client\Model\FrontdeskOverrideInput[]**](FrontdeskOverrideInput.md) | Overrides are created together or not at all. A feature and environment must not be listed more than once. |
**reference** | **string** |  |
**start** | **\DateTime** | Start is when the overrides start, now by default. Overrides for the same feature in different environments start a microsecond apart. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
