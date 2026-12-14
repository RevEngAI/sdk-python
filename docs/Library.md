# Library


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**binary_ids** | **List[int]** | Every binary in the RevEng.AI library corpus of this library, matched or not | 
**collection_id** | **int** | Public collection of this library&#39;s corpus binaries, if one exists | 
**matched_binary_ids** | **List[int]** | Requested binaries of this library | 
**name** | **str** | Library name, derived from the binary name | 

## Example

```python
from revengai.models.library import Library

# TODO update the JSON string below
json = "{}"
# create an instance of Library from a JSON string
library_instance = Library.from_json(json)
# print the JSON string representation of the object
print(Library.to_json())

# convert the object into a dict
library_dict = library_instance.to_dict()
# create an instance of Library from a dict
library_from_dict = Library.from_dict(library_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


