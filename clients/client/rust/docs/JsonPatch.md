# JsonPatch

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**from** | Option<**String**> | The JSON Pointer to the source location of the \"move\" and \"copy\" operations, which are not supported. | [optional]
**op** | **String** | The operation to perform: \"add\", \"remove\", or \"replace\". The operations \"move\", \"copy\", and \"test\" are not supported and fail the request. | 
**path** | **String** | The JSON Pointer to the target location, for example `/name`.  Learn more [about JSON Pointers](https://datatracker.ietf.org/doc/html/rfc6901#section-5). | 
**value** | Option<[**serde_json::Value**](.md)> | The value to add or to replace the target with. Not used by the \"remove\" operation. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


