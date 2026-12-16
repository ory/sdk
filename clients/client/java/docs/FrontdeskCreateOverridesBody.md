

# FrontdeskCreateOverridesBody


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**dryRun** | **Boolean** |  |  [optional] |
|**overrides** | [**List&lt;FrontdeskOverrideInput&gt;**](FrontdeskOverrideInput.md) | Overrides are created together or not at all. A feature and environment must not be listed more than once. |  |
|**reference** | **String** |  |  |
|**start** | **OffsetDateTime** | Start is when the overrides start, now by default. Overrides for the same feature in different environments start a microsecond apart. |  [optional] |



