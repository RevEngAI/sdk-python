# ToolConfirmationAnsweredData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**approved** | **bool** |  | 
**tool_call_id** | **str** |  | 

## Example

```python
from revengai.models.tool_confirmation_answered_data import ToolConfirmationAnsweredData

# TODO update the JSON string below
json = "{}"
# create an instance of ToolConfirmationAnsweredData from a JSON string
tool_confirmation_answered_data_instance = ToolConfirmationAnsweredData.from_json(json)
# print the JSON string representation of the object
print(ToolConfirmationAnsweredData.to_json())

# convert the object into a dict
tool_confirmation_answered_data_dict = tool_confirmation_answered_data_instance.to_dict()
# create an instance of ToolConfirmationAnsweredData from a dict
tool_confirmation_answered_data_from_dict = ToolConfirmationAnsweredData.from_dict(tool_confirmation_answered_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


