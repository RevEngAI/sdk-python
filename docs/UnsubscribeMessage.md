# UnsubscribeMessage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**investigation_id** | **int** |  | 
**type** | **str** |  | 

## Example

```python
from revengai.models.unsubscribe_message import UnsubscribeMessage

# TODO update the JSON string below
json = "{}"
# create an instance of UnsubscribeMessage from a JSON string
unsubscribe_message_instance = UnsubscribeMessage.from_json(json)
# print the JSON string representation of the object
print(UnsubscribeMessage.to_json())

# convert the object into a dict
unsubscribe_message_dict = unsubscribe_message_instance.to_dict()
# create an instance of UnsubscribeMessage from a dict
unsubscribe_message_from_dict = UnsubscribeMessage.from_dict(unsubscribe_message_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


