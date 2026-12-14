# AgentRunUpdatedEvent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**actor** | [**EventActorBody**](EventActorBody.md) |  | 
**analysis_id** | **int** | Analysis the event is about. | [optional] 
**created_at** | **datetime** |  | 
**data** | [**AgentRunUpdatedData**](AgentRunUpdatedData.md) |  | 
**evidence_id** | **int** | Evidence the event is about. | [optional] 
**seq** | **int** | Position in the investigation&#39;s event stream. | 
**task_id** | **str** | Task the event is about. | [optional] 
**type** | **str** |  | 

## Example

```python
from revengai.models.agent_run_updated_event import AgentRunUpdatedEvent

# TODO update the JSON string below
json = "{}"
# create an instance of AgentRunUpdatedEvent from a JSON string
agent_run_updated_event_instance = AgentRunUpdatedEvent.from_json(json)
# print the JSON string representation of the object
print(AgentRunUpdatedEvent.to_json())

# convert the object into a dict
agent_run_updated_event_dict = agent_run_updated_event_instance.to_dict()
# create an instance of AgentRunUpdatedEvent from a dict
agent_run_updated_event_from_dict = AgentRunUpdatedEvent.from_dict(agent_run_updated_event_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


