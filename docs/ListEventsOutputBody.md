# ListEventsOutputBody


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[InvestigationEventItem]**](InvestigationEventItem.md) |  | 
**next_after** | **int** | Pass as after to fetch the next page. Absent on the last page. | [optional] 

## Example

```python
from revengai.models.list_events_output_body import ListEventsOutputBody

# TODO update the JSON string below
json = "{}"
# create an instance of ListEventsOutputBody from a JSON string
list_events_output_body_instance = ListEventsOutputBody.from_json(json)
# print the JSON string representation of the object
print(ListEventsOutputBody.to_json())

# convert the object into a dict
list_events_output_body_dict = list_events_output_body_instance.to_dict()
# create an instance of ListEventsOutputBody from a dict
list_events_output_body_from_dict = ListEventsOutputBody.from_dict(list_events_output_body_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


