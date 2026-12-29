# EvidenceRenamedEvent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**actor** | [**EventActorBody**](EventActorBody.md) |  | 
**analysis_id** | **int** | Analysis the event is about. | [optional] 
**created_at** | **datetime** |  | 
**data** | [**EvidenceRenamedData**](EvidenceRenamedData.md) |  | 
**evidence_id** | **int** | Evidence the event is about. | [optional] 
**seq** | **int** | Position in the investigation&#39;s event stream. | 
**task_id** | **str** | Task the event is about. | [optional] 
**type** | **str** |  | 

## Example

```python
from revengai.models.evidence_renamed_event import EvidenceRenamedEvent

# TODO update the JSON string below
json = "{}"
# create an instance of EvidenceRenamedEvent from a JSON string
evidence_renamed_event_instance = EvidenceRenamedEvent.from_json(json)
# print the JSON string representation of the object
print(EvidenceRenamedEvent.to_json())

# convert the object into a dict
evidence_renamed_event_dict = evidence_renamed_event_instance.to_dict()
# create an instance of EvidenceRenamedEvent from a dict
evidence_renamed_event_from_dict = EvidenceRenamedEvent.from_dict(evidence_renamed_event_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


