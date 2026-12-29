# ChatMessageData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message_id** | **str** |  | 
**role** | **str** |  | 
**text** | **str** |  | 

## Example

```python
from revengai.models.chat_message_data import ChatMessageData

# TODO update the JSON string below
json = "{}"
# create an instance of ChatMessageData from a JSON string
chat_message_data_instance = ChatMessageData.from_json(json)
# print the JSON string representation of the object
print(ChatMessageData.to_json())

# convert the object into a dict
chat_message_data_dict = chat_message_data_instance.to_dict()
# create an instance of ChatMessageData from a dict
chat_message_data_from_dict = ChatMessageData.from_dict(chat_message_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


