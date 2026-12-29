# InvestigationEventItem

An event of an investigation's stream. `type` selects the variant and so the shape of `data`.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**actor** | [**EventActorBody**](EventActorBody.md) |  | 
**analysis_id** | **int** | Analysis the event is about. | [optional] 
**created_at** | **datetime** |  | 
**data** | [**ChatToolConfirmationData**](ChatToolConfirmationData.md) |  | 
**evidence_id** | **int** | Evidence the event is about. | [optional] 
**seq** | **int** | Position in the investigation&#39;s event stream. | 
**task_id** | **str** | Task the event is about. | [optional] 
**type** | **str** |  | 

## Example

```python
from revengai.models.investigation_event_item import InvestigationEventItem

# TODO update the JSON string below
json = "{}"
# create an instance of InvestigationEventItem from a JSON string
investigation_event_item_instance = InvestigationEventItem.from_json(json)
# print the JSON string representation of the object
print(InvestigationEventItem.to_json())

# convert the object into a dict
investigation_event_item_dict = investigation_event_item_instance.to_dict()
# create an instance of InvestigationEventItem from a dict
investigation_event_item_from_dict = InvestigationEventItem.from_dict(investigation_event_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


