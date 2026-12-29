# AddIOCInputBody


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**description** | **str** | What the indicator means | 
**source** | **str** | Where in the binary it was found, usually a hex address | [optional] 
**type** | **str** | Indicator type | 
**value** | **str** | The indicator itself | 

## Example

```python
from revengai.models.add_ioc_input_body import AddIOCInputBody

# TODO update the JSON string below
json = "{}"
# create an instance of AddIOCInputBody from a JSON string
add_ioc_input_body_instance = AddIOCInputBody.from_json(json)
# print the JSON string representation of the object
print(AddIOCInputBody.to_json())

# convert the object into a dict
add_ioc_input_body_dict = add_ioc_input_body_instance.to_dict()
# create an instance of AddIOCInputBody from a dict
add_ioc_input_body_from_dict = AddIOCInputBody.from_dict(add_ioc_input_body_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


