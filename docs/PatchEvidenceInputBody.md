# PatchEvidenceInputBody


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | New name of the evidence. | 

## Example

```python
from revengai.models.patch_evidence_input_body import PatchEvidenceInputBody

# TODO update the JSON string below
json = "{}"
# create an instance of PatchEvidenceInputBody from a JSON string
patch_evidence_input_body_instance = PatchEvidenceInputBody.from_json(json)
# print the JSON string representation of the object
print(PatchEvidenceInputBody.to_json())

# convert the object into a dict
patch_evidence_input_body_dict = patch_evidence_input_body_instance.to_dict()
# create an instance of PatchEvidenceInputBody from a dict
patch_evidence_input_body_from_dict = PatchEvidenceInputBody.from_dict(patch_evidence_input_body_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


