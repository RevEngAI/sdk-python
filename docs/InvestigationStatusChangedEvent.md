# InvestigationStatusChangedEvent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**actor** | [**EventActorBody**](EventActorBody.md) |  | 
**analysis_id** | **int** | Analysis the event is about. | [optional] 
**created_at** | **datetime** |  | 
**data** | [**InvestigationStatusChangedData**](InvestigationStatusChangedData.md) |  | 
**evidence_id** | **int** | Evidence the event is about. | [optional] 
**seq** | **int** | Position in the investigation&#39;s event stream. | 
**task_id** | **str** | Task the event is about. | [optional] 
**type** | **str** |  | 

## Example

```python
from revengai.models.investigation_status_changed_event import InvestigationStatusChangedEvent

# TODO update the JSON string below
json = "{}"
# create an instance of InvestigationStatusChangedEvent from a JSON string
investigation_status_changed_event_instance = InvestigationStatusChangedEvent.from_json(json)
# print the JSON string representation of the object
print(InvestigationStatusChangedEvent.to_json())

# convert the object into a dict
investigation_status_changed_event_dict = investigation_status_changed_event_instance.to_dict()
# create an instance of InvestigationStatusChangedEvent from a dict
investigation_status_changed_event_from_dict = InvestigationStatusChangedEvent.from_dict(investigation_status_changed_event_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


