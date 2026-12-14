# FunctionGroupBody


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**created_at** | **datetime** |  | 
**description** | **str** |  | [optional] 
**id** | **int** |  | 
**name** | **str** |  | 

## Example

```python
from revengai.models.function_group_body import FunctionGroupBody

# TODO update the JSON string below
json = "{}"
# create an instance of FunctionGroupBody from a JSON string
function_group_body_instance = FunctionGroupBody.from_json(json)
# print the JSON string representation of the object
print(FunctionGroupBody.to_json())

# convert the object into a dict
function_group_body_dict = function_group_body_instance.to_dict()
# create an instance of FunctionGroupBody from a dict
function_group_body_from_dict = FunctionGroupBody.from_dict(function_group_body_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


