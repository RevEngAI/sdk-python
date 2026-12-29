# EventTOOLCONFIRMATIONANSWERED


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**SseEventToolConfirmationAnsweredData**](SseEventToolConfirmationAnsweredData.md) |  | 
**event** | **str** | The event name. | 
**id** | **int** | The event ID. | [optional] 
**retry** | **int** | The retry time in milliseconds. | [optional] 

## Example

```python
from revengai.models.event_toolconfirmationanswered import EventTOOLCONFIRMATIONANSWERED

# TODO update the JSON string below
json = "{}"
# create an instance of EventTOOLCONFIRMATIONANSWERED from a JSON string
event_toolconfirmationanswered_instance = EventTOOLCONFIRMATIONANSWERED.from_json(json)
# print the JSON string representation of the object
print(EventTOOLCONFIRMATIONANSWERED.to_json())

# convert the object into a dict
event_toolconfirmationanswered_dict = event_toolconfirmationanswered_instance.to_dict()
# create an instance of EventTOOLCONFIRMATIONANSWERED from a dict
event_toolconfirmationanswered_from_dict = EventTOOLCONFIRMATIONANSWERED.from_dict(event_toolconfirmationanswered_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


