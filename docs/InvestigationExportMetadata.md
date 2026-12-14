# InvestigationExportMetadata


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**investigation_id** | **int** | Investigation ID | 

## Example

```python
from revengai.models.investigation_export_metadata import InvestigationExportMetadata

# TODO update the JSON string below
json = "{}"
# create an instance of InvestigationExportMetadata from a JSON string
investigation_export_metadata_instance = InvestigationExportMetadata.from_json(json)
# print the JSON string representation of the object
print(InvestigationExportMetadata.to_json())

# convert the object into a dict
investigation_export_metadata_dict = investigation_export_metadata_instance.to_dict()
# create an instance of InvestigationExportMetadata from a dict
investigation_export_metadata_from_dict = InvestigationExportMetadata.from_dict(investigation_export_metadata_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


