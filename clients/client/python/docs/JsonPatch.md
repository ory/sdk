# JsonPatch

A JSONPatch document as defined by RFC 6902

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_from** | **str** | The JSON Pointer to the source location of the \&quot;move\&quot; and \&quot;copy\&quot; operations, which are not supported. | [optional] 
**op** | **str** | The operation to perform: \&quot;add\&quot;, \&quot;remove\&quot;, or \&quot;replace\&quot;. The operations \&quot;move\&quot;, \&quot;copy\&quot;, and \&quot;test\&quot; are not supported and fail the request. | 
**path** | **str** | The JSON Pointer to the target location, for example &#x60;/name&#x60;.  Learn more [about JSON Pointers](https://datatracker.ietf.org/doc/html/rfc6901#section-5). | 
**value** | **object** | The value to add or to replace the target with. Not used by the \&quot;remove\&quot; operation. | [optional] 

## Example

```python
from ory_client.models.json_patch import JsonPatch

# TODO update the JSON string below
json = "{}"
# create an instance of JsonPatch from a JSON string
json_patch_instance = JsonPatch.from_json(json)
# print the JSON string representation of the object
print(JsonPatch.to_json())

# convert the object into a dict
json_patch_dict = json_patch_instance.to_dict()
# create an instance of JsonPatch from a dict
json_patch_from_dict = JsonPatch.from_dict(json_patch_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


