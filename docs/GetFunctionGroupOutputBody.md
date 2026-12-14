# GetFunctionGroupOutputBody


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**created_at** | **datetime** |  | 
**description** | **str** |  | [optional] 
**has_next_page** | **bool** |  | 
**id** | **int** |  | 
**member_count** | **int** | Members across all pages. | 
**members** | [**List[FunctionGroupMemberBody]**](FunctionGroupMemberBody.md) |  | 
**name** | **str** |  | 

## Example

```python
from revengai.models.get_function_group_output_body import GetFunctionGroupOutputBody

# TODO update the JSON string below
json = "{}"
# create an instance of GetFunctionGroupOutputBody from a JSON string
get_function_group_output_body_instance = GetFunctionGroupOutputBody.from_json(json)
# print the JSON string representation of the object
print(GetFunctionGroupOutputBody.to_json())

# convert the object into a dict
get_function_group_output_body_dict = get_function_group_output_body_instance.to_dict()
# create an instance of GetFunctionGroupOutputBody from a dict
get_function_group_output_body_from_dict = GetFunctionGroupOutputBody.from_dict(get_function_group_output_body_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


