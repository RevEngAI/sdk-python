# ChatToolResultData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**is_error** | **bool** |  | 
**result** | **str** |  | 
**tool_call_id** | **str** |  | 
**updated** | [**List[EntityUpdate]**](EntityUpdate.md) |  | [optional] 

## Example

```python
from revengai.models.chat_tool_result_data import ChatToolResultData

# TODO update the JSON string below
json = "{}"
# create an instance of ChatToolResultData from a JSON string
chat_tool_result_data_instance = ChatToolResultData.from_json(json)
# print the JSON string representation of the object
print(ChatToolResultData.to_json())

# convert the object into a dict
chat_tool_result_data_dict = chat_tool_result_data_instance.to_dict()
# create an instance of ChatToolResultData from a dict
chat_tool_result_data_from_dict = ChatToolResultData.from_dict(chat_tool_result_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


