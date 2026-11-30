# VaddrRange


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**end** | **int** | First address after the range. | 
**start** | **int** | First address in the range. | 

## Example

```python
from revengai.models.vaddr_range import VaddrRange

# TODO update the JSON string below
json = "{}"
# create an instance of VaddrRange from a JSON string
vaddr_range_instance = VaddrRange.from_json(json)
# print the JSON string representation of the object
print(VaddrRange.to_json())

# convert the object into a dict
vaddr_range_dict = vaddr_range_instance.to_dict()
# create an instance of VaddrRange from a dict
vaddr_range_from_dict = VaddrRange.from_dict(vaddr_range_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


