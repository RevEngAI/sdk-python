# ChatRunData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error** | **str** |  | [optional] 
**state** | **str** |  | 

## Example

```python
from revengai.models.chat_run_data import ChatRunData

# TODO update the JSON string below
json = "{}"
# create an instance of ChatRunData from a JSON string
chat_run_data_instance = ChatRunData.from_json(json)
# print the JSON string representation of the object
print(ChatRunData.to_json())

# convert the object into a dict
chat_run_data_dict = chat_run_data_instance.to_dict()
# create an instance of ChatRunData from a dict
chat_run_data_from_dict = ChatRunData.from_dict(chat_run_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


