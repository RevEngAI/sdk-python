# WSClientMessage

A frame a client sends on /v3/ws. `type` selects the variant.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**after_seq** | **int** | Send events with a seq greater than this. Pass the last seq the client has, or the investigation&#39;s head_seq to receive only new events. | 
**investigation_id** | **int** |  | 
**type** | **str** |  | 

## Example

```python
from revengai.models.ws_client_message import WSClientMessage

# TODO update the JSON string below
json = "{}"
# create an instance of WSClientMessage from a JSON string
ws_client_message_instance = WSClientMessage.from_json(json)
# print the JSON string representation of the object
print(WSClientMessage.to_json())

# convert the object into a dict
ws_client_message_dict = ws_client_message_instance.to_dict()
# create an instance of WSClientMessage from a dict
ws_client_message_from_dict = WSClientMessage.from_dict(ws_client_message_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


