# EvidenceAddedEvent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**actor** | [**EventActorBody**](EventActorBody.md) |  | 
**analysis_id** | **int** | Analysis the event is about. | [optional] 
**created_at** | **datetime** |  | 
**data** | **object** |  | 
**evidence_id** | **int** | Evidence the event is about. | [optional] 
**seq** | **int** | Position in the investigation&#39;s event stream. | 
**task_id** | **str** | Task the event is about. | [optional] 
**type** | **str** |  | 

## Example

```python
from revengai.models.evidence_added_event import EvidenceAddedEvent

# TODO update the JSON string below
json = "{}"
# create an instance of EvidenceAddedEvent from a JSON string
evidence_added_event_instance = EvidenceAddedEvent.from_json(json)
# print the JSON string representation of the object
print(EvidenceAddedEvent.to_json())

# convert the object into a dict
evidence_added_event_dict = evidence_added_event_instance.to_dict()
# create an instance of EvidenceAddedEvent from a dict
evidence_added_event_from_dict = EvidenceAddedEvent.from_dict(evidence_added_event_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


