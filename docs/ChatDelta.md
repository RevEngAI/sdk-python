# ChatDelta


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**delta** | **str** |  | 
**message_id** | **str** |  | 
**offset** | **int** | Where delta starts in the message&#39;s text, in UTF-16 code units. | 

## Example

```python
from revengai.models.chat_delta import ChatDelta

# TODO update the JSON string below
json = "{}"
# create an instance of ChatDelta from a JSON string
chat_delta_instance = ChatDelta.from_json(json)
# print the JSON string representation of the object
print(ChatDelta.to_json())

# convert the object into a dict
chat_delta_dict = chat_delta_instance.to_dict()
# create an instance of ChatDelta from a dict
chat_delta_from_dict = ChatDelta.from_dict(chat_delta_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


