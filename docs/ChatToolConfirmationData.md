# ChatToolConfirmationData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message** | **str** |  | [optional] 
**state** | **str** |  | 
**tool_call_id** | **str** |  | 

## Example

```python
from revengai.models.chat_tool_confirmation_data import ChatToolConfirmationData

# TODO update the JSON string below
json = "{}"
# create an instance of ChatToolConfirmationData from a JSON string
chat_tool_confirmation_data_instance = ChatToolConfirmationData.from_json(json)
# print the JSON string representation of the object
print(ChatToolConfirmationData.to_json())

# convert the object into a dict
chat_tool_confirmation_data_dict = chat_tool_confirmation_data_instance.to_dict()
# create an instance of ChatToolConfirmationData from a dict
chat_tool_confirmation_data_from_dict = ChatToolConfirmationData.from_dict(chat_tool_confirmation_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


