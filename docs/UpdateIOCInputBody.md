# UpdateIOCInputBody


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**description** | **str** | New description of what the indicator means. Omit to keep the current one. | [optional] 
**source** | **str** | New address in the binary where it was found, usually hex. Omit to keep the current one. | [optional] 
**type** | **str** | New indicator type. Omit to keep the current one. | [optional] 
**value** | **str** | New indicator. Omit to keep the current one. | [optional] 

## Example

```python
from revengai.models.update_ioc_input_body import UpdateIOCInputBody

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateIOCInputBody from a JSON string
update_ioc_input_body_instance = UpdateIOCInputBody.from_json(json)
# print the JSON string representation of the object
print(UpdateIOCInputBody.to_json())

# convert the object into a dict
update_ioc_input_body_dict = update_ioc_input_body_instance.to_dict()
# create an instance of UpdateIOCInputBody from a dict
update_ioc_input_body_from_dict = UpdateIOCInputBody.from_dict(update_ioc_input_body_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


