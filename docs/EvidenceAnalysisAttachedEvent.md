# EvidenceAnalysisAttachedEvent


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
from revengai.models.evidence_analysis_attached_event import EvidenceAnalysisAttachedEvent

# TODO update the JSON string below
json = "{}"
# create an instance of EvidenceAnalysisAttachedEvent from a JSON string
evidence_analysis_attached_event_instance = EvidenceAnalysisAttachedEvent.from_json(json)
# print the JSON string representation of the object
print(EvidenceAnalysisAttachedEvent.to_json())

# convert the object into a dict
evidence_analysis_attached_event_dict = evidence_analysis_attached_event_instance.to_dict()
# create an instance of EvidenceAnalysisAttachedEvent from a dict
evidence_analysis_attached_event_from_dict = EvidenceAnalysisAttachedEvent.from_dict(evidence_analysis_attached_event_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


