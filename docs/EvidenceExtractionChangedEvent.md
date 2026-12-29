# EvidenceExtractionChangedEvent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**actor** | [**EventActorBody**](EventActorBody.md) |  | 
**analysis_id** | **int** | Analysis the event is about. | [optional] 
**created_at** | **datetime** |  | 
**data** | [**EvidenceExtractionChangedData**](EvidenceExtractionChangedData.md) |  | 
**evidence_id** | **int** | Evidence the event is about. | [optional] 
**seq** | **int** | Position in the investigation&#39;s event stream. | 
**task_id** | **str** | Task the event is about. | [optional] 
**type** | **str** |  | 

## Example

```python
from revengai.models.evidence_extraction_changed_event import EvidenceExtractionChangedEvent

# TODO update the JSON string below
json = "{}"
# create an instance of EvidenceExtractionChangedEvent from a JSON string
evidence_extraction_changed_event_instance = EvidenceExtractionChangedEvent.from_json(json)
# print the JSON string representation of the object
print(EvidenceExtractionChangedEvent.to_json())

# convert the object into a dict
evidence_extraction_changed_event_dict = evidence_extraction_changed_event_instance.to_dict()
# create an instance of EvidenceExtractionChangedEvent from a dict
evidence_extraction_changed_event_from_dict = EvidenceExtractionChangedEvent.from_dict(evidence_extraction_changed_event_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


