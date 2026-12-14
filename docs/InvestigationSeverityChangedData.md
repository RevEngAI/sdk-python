# InvestigationSeverityChangedData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**new** | **str** |  | 
**old** | **str** |  | 

## Example

```python
from revengai.models.investigation_severity_changed_data import InvestigationSeverityChangedData

# TODO update the JSON string below
json = "{}"
# create an instance of InvestigationSeverityChangedData from a JSON string
investigation_severity_changed_data_instance = InvestigationSeverityChangedData.from_json(json)
# print the JSON string representation of the object
print(InvestigationSeverityChangedData.to_json())

# convert the object into a dict
investigation_severity_changed_data_dict = investigation_severity_changed_data_instance.to_dict()
# create an instance of InvestigationSeverityChangedData from a dict
investigation_severity_changed_data_from_dict = InvestigationSeverityChangedData.from_dict(investigation_severity_changed_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


