# EvidenceBody


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**added_at** | **datetime** |  | 
**analysis_id** | **int** | The analysis held. Set for an analysis. | [optional] 
**can_sandbox_analyse** | **bool** | Whether the file&#39;s format can be run in the Windows sandbox. Describes the file only, not the reader&#39;s plan or access. Set for a file in the evidence list that is not being read as an analysis. | [optional] 
**can_static_analyse** | **bool** | Whether the file&#39;s format can be statically analysed. Describes the file only, not the reader&#39;s plan or access. Set for a file in the evidence list that is not being read as an analysis. | [optional] 
**evidence_id** | **int** |  | 
**evidence_type** | **str** |  | 
**mime** | **str** | Media type of the file. Set whenever the evidence holds a file. | [optional] 
**name** | **str** | The name a file was added under, which it keeps once analysed, or else the binary&#39;s name for an analysis. | 
**sha256** | **str** | SHA-256 of the file. Set whenever the evidence holds a file. | [optional] 
**size_bytes** | **int** | Size of the file. Set whenever the evidence holds a file. | [optional] 

## Example

```python
from revengai.models.evidence_body import EvidenceBody

# TODO update the JSON string below
json = "{}"
# create an instance of EvidenceBody from a JSON string
evidence_body_instance = EvidenceBody.from_json(json)
# print the JSON string representation of the object
print(EvidenceBody.to_json())

# convert the object into a dict
evidence_body_dict = evidence_body_instance.to_dict()
# create an instance of EvidenceBody from a dict
evidence_body_from_dict = EvidenceBody.from_dict(evidence_body_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


