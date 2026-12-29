# WSServerMessage

A frame the server sends on /v3/ws about an investigation subscription. `type` selects the variant.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**event** | [**InvestigationEventItem**](InvestigationEventItem.md) |  | 
**investigation_id** | **int** | The investigation the failed frame was about. Absent when the frame could not be read. | 
**type** | **str** |  | 
**data** | [**ChatDelta**](ChatDelta.md) | Part of a chat reply as it is written. Never stored: a client that misses one waits for the reply&#39;s chat.message event. | 
**reason** | **str** | access_revoked: the caller can no longer see the investigation. | 
**code** | **str** |  | 

## Example

```python
from revengai.models.ws_server_message import WSServerMessage

# TODO update the JSON string below
json = "{}"
# create an instance of WSServerMessage from a JSON string
ws_server_message_instance = WSServerMessage.from_json(json)
# print the JSON string representation of the object
print(WSServerMessage.to_json())

# convert the object into a dict
ws_server_message_dict = ws_server_message_instance.to_dict()
# create an instance of WSServerMessage from a dict
ws_server_message_from_dict = WSServerMessage.from_dict(ws_server_message_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


