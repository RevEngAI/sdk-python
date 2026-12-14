# SubscribedMessage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**investigation_id** | **int** |  | 
**type** | **str** |  | 

## Example

```python
from revengai.models.subscribed_message import SubscribedMessage

# TODO update the JSON string below
json = "{}"
# create an instance of SubscribedMessage from a JSON string
subscribed_message_instance = SubscribedMessage.from_json(json)
# print the JSON string representation of the object
print(SubscribedMessage.to_json())

# convert the object into a dict
subscribed_message_dict = subscribed_message_instance.to_dict()
# create an instance of SubscribedMessage from a dict
subscribed_message_from_dict = SubscribedMessage.from_dict(subscribed_message_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


