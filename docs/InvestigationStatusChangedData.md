# InvestigationStatusChangedData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**new** | **str** |  | 
**old** | **str** |  | 

## Example

```python
from revengai.models.investigation_status_changed_data import InvestigationStatusChangedData

# TODO update the JSON string below
json = "{}"
# create an instance of InvestigationStatusChangedData from a JSON string
investigation_status_changed_data_instance = InvestigationStatusChangedData.from_json(json)
# print the JSON string representation of the object
print(InvestigationStatusChangedData.to_json())

# convert the object into a dict
investigation_status_changed_data_dict = investigation_status_changed_data_instance.to_dict()
# create an instance of InvestigationStatusChangedData from a dict
investigation_status_changed_data_from_dict = InvestigationStatusChangedData.from_dict(investigation_status_changed_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


