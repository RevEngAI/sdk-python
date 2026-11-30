# AnalyseEvidenceOperation


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**config** | [**EvidenceSandboxConfig**](EvidenceSandboxConfig.md) | How to run the file in the sandbox. Only accepted on dynamic-execution. | [optional] 
**operation** | **str** |  | 

## Example

```python
from revengai.models.analyse_evidence_operation import AnalyseEvidenceOperation

# TODO update the JSON string below
json = "{}"
# create an instance of AnalyseEvidenceOperation from a JSON string
analyse_evidence_operation_instance = AnalyseEvidenceOperation.from_json(json)
# print the JSON string representation of the object
print(AnalyseEvidenceOperation.to_json())

# convert the object into a dict
analyse_evidence_operation_dict = analyse_evidence_operation_instance.to_dict()
# create an instance of AnalyseEvidenceOperation from a dict
analyse_evidence_operation_from_dict = AnalyseEvidenceOperation.from_dict(analyse_evidence_operation_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


