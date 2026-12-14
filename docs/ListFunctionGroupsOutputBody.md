# ListFunctionGroupsOutputBody


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**has_next_page** | **bool** |  | 
**results** | [**List[FunctionGroupBody]**](FunctionGroupBody.md) |  | 
**total_count** | **int** | Your Function Groups across all pages. | 

## Example

```python
from revengai.models.list_function_groups_output_body import ListFunctionGroupsOutputBody

# TODO update the JSON string below
json = "{}"
# create an instance of ListFunctionGroupsOutputBody from a JSON string
list_function_groups_output_body_instance = ListFunctionGroupsOutputBody.from_json(json)
# print the JSON string representation of the object
print(ListFunctionGroupsOutputBody.to_json())

# convert the object into a dict
list_function_groups_output_body_dict = list_function_groups_output_body_instance.to_dict()
# create an instance of ListFunctionGroupsOutputBody from a dict
list_function_groups_output_body_from_dict = ListFunctionGroupsOutputBody.from_dict(list_function_groups_output_body_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


