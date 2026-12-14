# FunctionGroupMemberBody


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**added_at** | **datetime** |  | 
**function_id** | **int** |  | 

## Example

```python
from revengai.models.function_group_member_body import FunctionGroupMemberBody

# TODO update the JSON string below
json = "{}"
# create an instance of FunctionGroupMemberBody from a JSON string
function_group_member_body_instance = FunctionGroupMemberBody.from_json(json)
# print the JSON string representation of the object
print(FunctionGroupMemberBody.to_json())

# convert the object into a dict
function_group_member_body_dict = function_group_member_body_instance.to_dict()
# create an instance of FunctionGroupMemberBody from a dict
function_group_member_body_from_dict = FunctionGroupMemberBody.from_dict(function_group_member_body_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


