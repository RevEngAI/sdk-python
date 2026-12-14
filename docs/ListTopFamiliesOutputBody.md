# ListTopFamiliesOutputBody


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**computed_at** | **datetime** | When the figures were computed; null when no family has matches | 
**families** | [**List[TopFamily]**](TopFamily.md) | Families most matched first, ties by name | 

## Example

```python
from revengai.models.list_top_families_output_body import ListTopFamiliesOutputBody

# TODO update the JSON string below
json = "{}"
# create an instance of ListTopFamiliesOutputBody from a JSON string
list_top_families_output_body_instance = ListTopFamiliesOutputBody.from_json(json)
# print the JSON string representation of the object
print(ListTopFamiliesOutputBody.to_json())

# convert the object into a dict
list_top_families_output_body_dict = list_top_families_output_body_instance.to_dict()
# create an instance of ListTopFamiliesOutputBody from a dict
list_top_families_output_body_from_dict = ListTopFamiliesOutputBody.from_dict(list_top_families_output_body_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


