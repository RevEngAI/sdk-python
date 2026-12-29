# FindingAddedEvent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**actor** | [**EventActorBody**](EventActorBody.md) |  | 
**analysis_id** | **int** | Analysis the event is about. | [optional] 
**created_at** | **datetime** |  | 
**data** | [**FindingAddedData**](FindingAddedData.md) |  | 
**evidence_id** | **int** | Evidence the event is about. | [optional] 
**seq** | **int** | Position in the investigation&#39;s event stream. | 
**task_id** | **str** | Task the event is about. | [optional] 
**type** | **str** |  | 

## Example

```python
from revengai.models.finding_added_event import FindingAddedEvent

# TODO update the JSON string below
json = "{}"
# create an instance of FindingAddedEvent from a JSON string
finding_added_event_instance = FindingAddedEvent.from_json(json)
# print the JSON string representation of the object
print(FindingAddedEvent.to_json())

# convert the object into a dict
finding_added_event_dict = finding_added_event_instance.to_dict()
# create an instance of FindingAddedEvent from a dict
finding_added_event_from_dict = FindingAddedEvent.from_dict(finding_added_event_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


