# UnsubscribedMessage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**investigation_id** | **int** |  | 
**reason** | **str** | access_revoked: the caller can no longer see the investigation. | 
**type** | **str** |  | 

## Example

```python
from revengai.models.unsubscribed_message import UnsubscribedMessage

# TODO update the JSON string below
json = "{}"
# create an instance of UnsubscribedMessage from a JSON string
unsubscribed_message_instance = UnsubscribedMessage.from_json(json)
# print the JSON string representation of the object
print(UnsubscribedMessage.to_json())

# convert the object into a dict
unsubscribed_message_dict = unsubscribed_message_instance.to_dict()
# create an instance of UnsubscribedMessage from a dict
unsubscribed_message_from_dict = UnsubscribedMessage.from_dict(unsubscribed_message_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


