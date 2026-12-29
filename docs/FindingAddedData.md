# FindingAddedData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**finding_id** | **int** |  | 
**finding_type** | **str** |  | 
**severity** | **str** |  | 
**title** | **str** |  | 

## Example

```python
from revengai.models.finding_added_data import FindingAddedData

# TODO update the JSON string below
json = "{}"
# create an instance of FindingAddedData from a JSON string
finding_added_data_instance = FindingAddedData.from_json(json)
# print the JSON string representation of the object
print(FindingAddedData.to_json())

# convert the object into a dict
finding_added_data_dict = finding_added_data_instance.to_dict()
# create an instance of FindingAddedData from a dict
finding_added_data_from_dict = FindingAddedData.from_dict(finding_added_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


