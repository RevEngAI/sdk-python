# LiveMessage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**ChatDelta**](ChatDelta.md) | Part of a chat reply as it is written. Never stored: a client that misses one waits for the reply&#39;s chat.message event. | 
**investigation_id** | **int** |  | 
**type** | **str** |  | 

## Example

```python
from revengai.models.live_message import LiveMessage

# TODO update the JSON string below
json = "{}"
# create an instance of LiveMessage from a JSON string
live_message_instance = LiveMessage.from_json(json)
# print the JSON string representation of the object
print(LiveMessage.to_json())

# convert the object into a dict
live_message_dict = live_message_instance.to_dict()
# create an instance of LiveMessage from a dict
live_message_from_dict = LiveMessage.from_dict(live_message_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


