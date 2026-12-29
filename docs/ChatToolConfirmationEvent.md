# ChatToolConfirmationEvent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**actor** | [**EventActorBody**](EventActorBody.md) |  | 
**analysis_id** | **int** | Analysis the event is about. | [optional] 
**created_at** | **datetime** |  | 
**data** | [**ChatToolConfirmationData**](ChatToolConfirmationData.md) |  | 
**evidence_id** | **int** | Evidence the event is about. | [optional] 
**seq** | **int** | Position in the investigation&#39;s event stream. | 
**task_id** | **str** | Task the event is about. | [optional] 
**type** | **str** |  | 

## Example

```python
from revengai.models.chat_tool_confirmation_event import ChatToolConfirmationEvent

# TODO update the JSON string below
json = "{}"
# create an instance of ChatToolConfirmationEvent from a JSON string
chat_tool_confirmation_event_instance = ChatToolConfirmationEvent.from_json(json)
# print the JSON string representation of the object
print(ChatToolConfirmationEvent.to_json())

# convert the object into a dict
chat_tool_confirmation_event_dict = chat_tool_confirmation_event_instance.to_dict()
# create an instance of ChatToolConfirmationEvent from a dict
chat_tool_confirmation_event_from_dict = ChatToolConfirmationEvent.from_dict(chat_tool_confirmation_event_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


