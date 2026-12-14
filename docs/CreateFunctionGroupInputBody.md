# CreateFunctionGroupInputBody


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**description** | **str** |  | [optional] 
**name** | **str** | Must contain a non-whitespace character. | 

## Example

```python
from revengai.models.create_function_group_input_body import CreateFunctionGroupInputBody

# TODO update the JSON string below
json = "{}"
# create an instance of CreateFunctionGroupInputBody from a JSON string
create_function_group_input_body_instance = CreateFunctionGroupInputBody.from_json(json)
# print the JSON string representation of the object
print(CreateFunctionGroupInputBody.to_json())

# convert the object into a dict
create_function_group_input_body_dict = create_function_group_input_body_instance.to_dict()
# create an instance of CreateFunctionGroupInputBody from a dict
create_function_group_input_body_from_dict = CreateFunctionGroupInputBody.from_dict(create_function_group_input_body_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


