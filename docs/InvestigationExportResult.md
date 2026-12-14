# InvestigationExportResult


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**file_name** | **str** | Name to give the downloaded file | 

## Example

```python
from revengai.models.investigation_export_result import InvestigationExportResult

# TODO update the JSON string below
json = "{}"
# create an instance of InvestigationExportResult from a JSON string
investigation_export_result_instance = InvestigationExportResult.from_json(json)
# print the JSON string representation of the object
print(InvestigationExportResult.to_json())

# convert the object into a dict
investigation_export_result_dict = investigation_export_result_instance.to_dict()
# create an instance of InvestigationExportResult from a dict
investigation_export_result_from_dict = InvestigationExportResult.from_dict(investigation_export_result_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


