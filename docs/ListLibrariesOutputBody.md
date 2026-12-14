# ListLibrariesOutputBody


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**libraries** | [**List[Library]**](Library.md) | Libraries of the requested binaries, sorted by name | 

## Example

```python
from revengai.models.list_libraries_output_body import ListLibrariesOutputBody

# TODO update the JSON string below
json = "{}"
# create an instance of ListLibrariesOutputBody from a JSON string
list_libraries_output_body_instance = ListLibrariesOutputBody.from_json(json)
# print the JSON string representation of the object
print(ListLibrariesOutputBody.to_json())

# convert the object into a dict
list_libraries_output_body_dict = list_libraries_output_body_instance.to_dict()
# create an instance of ListLibrariesOutputBody from a dict
list_libraries_output_body_from_dict = ListLibrariesOutputBody.from_dict(list_libraries_output_body_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


