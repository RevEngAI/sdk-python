# OperationInvestigationExportMetadataInvestigationExportResult


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**done** | **bool** | Whether the operation has reached a terminal state. | 
**error** | [**Status**](Status.md) | Failure detail, populated only when done is true and the operation failed. | [optional] 
**metadata** | [**InvestigationExportMetadata**](InvestigationExportMetadata.md) | In-flight information and details. | [optional] 
**name** | **str** | API resource name. | 
**response** | [**InvestigationExportResult**](InvestigationExportResult.md) | Result, set only when done is true and the operation succeeded. | [optional] 

## Example

```python
from revengai.models.operation_investigation_export_metadata_investigation_export_result import OperationInvestigationExportMetadataInvestigationExportResult

# TODO update the JSON string below
json = "{}"
# create an instance of OperationInvestigationExportMetadataInvestigationExportResult from a JSON string
operation_investigation_export_metadata_investigation_export_result_instance = OperationInvestigationExportMetadataInvestigationExportResult.from_json(json)
# print the JSON string representation of the object
print(OperationInvestigationExportMetadataInvestigationExportResult.to_json())

# convert the object into a dict
operation_investigation_export_metadata_investigation_export_result_dict = operation_investigation_export_metadata_investigation_export_result_instance.to_dict()
# create an instance of OperationInvestigationExportMetadataInvestigationExportResult from a dict
operation_investigation_export_metadata_investigation_export_result_from_dict = OperationInvestigationExportMetadataInvestigationExportResult.from_dict(operation_investigation_export_metadata_investigation_export_result_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


