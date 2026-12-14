# InvestigationCreatedEvent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**actor** | [**EventActorBody**](EventActorBody.md) |  | 
**analysis_id** | **int** | Analysis the event is about. | [optional] 
**created_at** | **datetime** |  | 
**data** | [**InvestigationCreatedData**](InvestigationCreatedData.md) |  | 
**evidence_id** | **int** | Evidence the event is about. | [optional] 
**seq** | **int** | Position in the investigation&#39;s event stream. | 
**task_id** | **str** | Task the event is about. | [optional] 
**type** | **str** |  | 

## Example

```python
from revengai.models.investigation_created_event import InvestigationCreatedEvent

# TODO update the JSON string below
json = "{}"
# create an instance of InvestigationCreatedEvent from a JSON string
investigation_created_event_instance = InvestigationCreatedEvent.from_json(json)
# print the JSON string representation of the object
print(InvestigationCreatedEvent.to_json())

# convert the object into a dict
investigation_created_event_dict = investigation_created_event_instance.to_dict()
# create an instance of InvestigationCreatedEvent from a dict
investigation_created_event_from_dict = InvestigationCreatedEvent.from_dict(investigation_created_event_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


