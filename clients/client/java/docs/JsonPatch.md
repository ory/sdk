

# JsonPatch

A JSONPatch document as defined by RFC 6902

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**from** | **String** | The JSON Pointer to the source location of the \&quot;move\&quot; and \&quot;copy\&quot; operations, which are not supported. |  [optional] |
|**op** | [**OpEnum**](#OpEnum) | The operation to perform: \&quot;add\&quot;, \&quot;remove\&quot;, or \&quot;replace\&quot;. The operations \&quot;move\&quot;, \&quot;copy\&quot;, and \&quot;test\&quot; are not supported and fail the request. |  |
|**path** | **String** | The JSON Pointer to the target location, for example &#x60;/name&#x60;.  Learn more [about JSON Pointers](https://datatracker.ietf.org/doc/html/rfc6901#section-5). |  |
|**value** | **Object** | The value to add or to replace the target with. Not used by the \&quot;remove\&quot; operation. |  [optional] |



## Enum: OpEnum

| Name | Value |
|---- | -----|
| ADD | &quot;add&quot; |
| REMOVE | &quot;remove&quot; |
| REPLACE | &quot;replace&quot; |
| MOVE | &quot;move&quot; |
| COPY | &quot;copy&quot; |
| TEST | &quot;test&quot; |



