# ChatMessageEvent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**actor** | [**EventActorBody**](EventActorBody.md) |  | 
**analysis_id** | **int** | Analysis the event is about. | [optional] 
**created_at** | **datetime** |  | 
**data** | [**ChatMessageData**](ChatMessageData.md) |  | 
**evidence_id** | **int** | Evidence the event is about. | [optional] 
**seq** | **int** | Position in the investigation&#39;s event stream. | 
**task_id** | **str** | Task the event is about. | [optional] 
**type** | **str** |  | 

## Example

```python
from revengai.models.chat_message_event import ChatMessageEvent

# TODO update the JSON string below
json = "{}"
# create an instance of ChatMessageEvent from a JSON string
chat_message_event_instance = ChatMessageEvent.from_json(json)
# print the JSON string representation of the object
print(ChatMessageEvent.to_json())

# convert the object into a dict
chat_message_event_dict = chat_message_event_instance.to_dict()
# create an instance of ChatMessageEvent from a dict
chat_message_event_from_dict = ChatMessageEvent.from_dict(chat_message_event_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


