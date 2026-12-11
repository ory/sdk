# Ory.Client.Model.ClientJsonPatch
A JSONPatch document as defined by RFC 6902

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Op** | **string** | The operation to perform: \&quot;add\&quot;, \&quot;remove\&quot;, or \&quot;replace\&quot;. The operations \&quot;move\&quot;, \&quot;copy\&quot;, and \&quot;test\&quot; are not supported and fail the request. | 
**Path** | **string** | The JSON Pointer to the target location, for example &#x60;/name&#x60;.  Learn more [about JSON Pointers](https://datatracker.ietf.org/doc/html/rfc6901#section-5). | 
**From** | **string** | The JSON Pointer to the source location of the \&quot;move\&quot; and \&quot;copy\&quot; operations, which are not supported. | [optional] 
**Value** | **Object** | The value to add or to replace the target with. Not used by the \&quot;remove\&quot; operation. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

