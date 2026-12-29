# EvidenceBody


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**added_at** | **datetime** |  | 
**analysis_id** | **int** | The analysis held. Set for an analysis. | [optional] 
**can_extract** | **bool** | Whether the file is an archive that can be extracted into its files. Describes the file only, not the reader&#39;s access. Set whenever the evidence holds a file. | [optional] 
**can_sandbox_analyse** | **bool** | Whether the file&#39;s format can be run in the Windows sandbox. Describes the file only, not the reader&#39;s plan or access. Set for a file in the evidence list that is not being read as an analysis. | [optional] 
**can_static_analyse** | **bool** | Whether the file&#39;s format can be statically analysed. Describes the file only, not the reader&#39;s plan or access. Set for a file in the evidence list that is not being read as an analysis. | [optional] 
**evidence_id** | **int** |  | 
**evidence_type** | **str** |  | 
**extraction_status** | **str** | How the latest extraction of the archive went: EXTRACTING while it runs, EXTRACTED once its files are added, or why it stopped: PASSWORD_REQUIRED (no password opened it), UNSUPPORTED (not an archive that can be read), TOO_LARGE (over 500 files, a file over the evidence size limit, or too large once unpacked), each adding no files, or FAILED, which may have added some. Set once the archive has started extracting. | [optional] 
**mime** | **str** | Media type of the file. Set whenever the evidence holds a file. | [optional] 
**name** | **str** | The file&#39;s name when the evidence holds a file, analysed or not: the name it was added under, or the one the owner gave it since. Otherwise the name of the analysis&#39;s binary. | 
**parent_evidence_id** | **int** | The evidence this was derived from, in the same investigation. Set only for derived evidence. | [optional] 
**relation_kind** | **str** | How it was derived from its parent. Set whenever parent_evidence_id is. | [optional] 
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


