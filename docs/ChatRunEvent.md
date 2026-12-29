# ChatRunEvent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**actor** | [**EventActorBody**](EventActorBody.md) |  | 
**analysis_id** | **int** | Analysis the event is about. | [optional] 
**created_at** | **datetime** |  | 
**data** | [**ChatRunData**](ChatRunData.md) |  | 
**evidence_id** | **int** | Evidence the event is about. | [optional] 
**seq** | **int** | Position in the investigation&#39;s event stream. | 
**task_id** | **str** | Task the event is about. | [optional] 
**type** | **str** |  | 

## Example

```python
from revengai.models.chat_run_event import ChatRunEvent

# TODO update the JSON string below
json = "{}"
# create an instance of ChatRunEvent from a JSON string
chat_run_event_instance = ChatRunEvent.from_json(json)
# print the JSON string representation of the object
print(ChatRunEvent.to_json())

# convert the object into a dict
chat_run_event_dict = chat_run_event_instance.to_dict()
# create an instance of ChatRunEvent from a dict
chat_run_event_from_dict = ChatRunEvent.from_dict(chat_run_event_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


