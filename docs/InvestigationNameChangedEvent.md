# InvestigationNameChangedEvent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**actor** | [**EventActorBody**](EventActorBody.md) |  | 
**analysis_id** | **int** | Analysis the event is about. | [optional] 
**created_at** | **datetime** |  | 
**data** | [**InvestigationNameChangedData**](InvestigationNameChangedData.md) |  | 
**evidence_id** | **int** | Evidence the event is about. | [optional] 
**seq** | **int** | Position in the investigation&#39;s event stream. | 
**task_id** | **str** | Task the event is about. | [optional] 
**type** | **str** |  | 

## Example

```python
from revengai.models.investigation_name_changed_event import InvestigationNameChangedEvent

# TODO update the JSON string below
json = "{}"
# create an instance of InvestigationNameChangedEvent from a JSON string
investigation_name_changed_event_instance = InvestigationNameChangedEvent.from_json(json)
# print the JSON string representation of the object
print(InvestigationNameChangedEvent.to_json())

# convert the object into a dict
investigation_name_changed_event_dict = investigation_name_changed_event_instance.to_dict()
# create an instance of InvestigationNameChangedEvent from a dict
investigation_name_changed_event_from_dict = InvestigationNameChangedEvent.from_dict(investigation_name_changed_event_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


