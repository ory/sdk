

# FrontdeskEffectiveFeature


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**additionalPrice** | **Long** |  |  [optional] |
|**additionalPriceUnit** | **String** |  |  [optional] |
|**booleanUsage** | **Boolean** |  |  [optional] |
|**includedUsage** | **Long** |  |  [optional] |
|**source** | [**SourceEnum**](#SourceEnum) | Source tells where the value comes from. In an environment, shared_plan and shared_override mark a shared value that applies because the environment has no value of its own. |  |
|**stringUsage** | **String** |  |  [optional] |



## Enum: SourceEnum

| Name | Value |
|---- | -----|
| PLAN | &quot;plan&quot; |
| OVERRIDE | &quot;override&quot; |
| SHARED_PLAN | &quot;shared_plan&quot; |
| SHARED_OVERRIDE | &quot;shared_override&quot; |



