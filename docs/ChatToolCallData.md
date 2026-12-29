# ChatToolCallData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**args** | **str** | The arguments as the model wrote them, normally a JSON object. | 
**name** | **str** |  | 
**tool_call_id** | **str** |  | 

## Example

```python
from revengai.models.chat_tool_call_data import ChatToolCallData

# TODO update the JSON string below
json = "{}"
# create an instance of ChatToolCallData from a JSON string
chat_tool_call_data_instance = ChatToolCallData.from_json(json)
# print the JSON string representation of the object
print(ChatToolCallData.to_json())

# convert the object into a dict
chat_tool_call_data_dict = chat_tool_call_data_instance.to_dict()
# create an instance of ChatToolCallData from a dict
chat_tool_call_data_from_dict = ChatToolCallData.from_dict(chat_tool_call_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


