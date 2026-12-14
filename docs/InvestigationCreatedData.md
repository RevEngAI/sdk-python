# InvestigationCreatedData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**case_type** | **str** |  | 
**name** | **str** |  | 
**scope** | **str** |  | 
**severity** | **str** |  | 
**status** | **str** |  | 

## Example

```python
from revengai.models.investigation_created_data import InvestigationCreatedData

# TODO update the JSON string below
json = "{}"
# create an instance of InvestigationCreatedData from a JSON string
investigation_created_data_instance = InvestigationCreatedData.from_json(json)
# print the JSON string representation of the object
print(InvestigationCreatedData.to_json())

# convert the object into a dict
investigation_created_data_dict = investigation_created_data_instance.to_dict()
# create an instance of InvestigationCreatedData from a dict
investigation_created_data_from_dict = InvestigationCreatedData.from_dict(investigation_created_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


