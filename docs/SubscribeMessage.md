# SubscribeMessage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**after_seq** | **int** | Send events with a seq greater than this. Pass the last seq the client has, or the investigation&#39;s head_seq to receive only new events. | 
**investigation_id** | **int** |  | 
**type** | **str** |  | 

## Example

```python
from revengai.models.subscribe_message import SubscribeMessage

# TODO update the JSON string below
json = "{}"
# create an instance of SubscribeMessage from a JSON string
subscribe_message_instance = SubscribeMessage.from_json(json)
# print the JSON string representation of the object
print(SubscribeMessage.to_json())

# convert the object into a dict
subscribe_message_dict = subscribe_message_instance.to_dict()
# create an instance of SubscribeMessage from a dict
subscribe_message_from_dict = SubscribeMessage.from_dict(subscribe_message_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


