# ListTopLibrariesOutputBody


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**computed_at** | **datetime** | When the figures were computed; null when no library has matches | 
**libraries** | [**List[TopFamily]**](TopFamily.md) | Libraries most matched first, ties by name | 

## Example

```python
from revengai.models.list_top_libraries_output_body import ListTopLibrariesOutputBody

# TODO update the JSON string below
json = "{}"
# create an instance of ListTopLibrariesOutputBody from a JSON string
list_top_libraries_output_body_instance = ListTopLibrariesOutputBody.from_json(json)
# print the JSON string representation of the object
print(ListTopLibrariesOutputBody.to_json())

# convert the object into a dict
list_top_libraries_output_body_dict = list_top_libraries_output_body_instance.to_dict()
# create an instance of ListTopLibrariesOutputBody from a dict
list_top_libraries_output_body_from_dict = ListTopLibrariesOutputBody.from_dict(list_top_libraries_output_body_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


