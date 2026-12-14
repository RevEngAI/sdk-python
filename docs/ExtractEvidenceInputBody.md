# ExtractEvidenceInputBody


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**password** | **str** | The archive&#39;s password, used only to open the archive and any archives inside it. When omitted, the archive is tried with no password and then with the password infected. | [optional] 

## Example

```python
from revengai.models.extract_evidence_input_body import ExtractEvidenceInputBody

# TODO update the JSON string below
json = "{}"
# create an instance of ExtractEvidenceInputBody from a JSON string
extract_evidence_input_body_instance = ExtractEvidenceInputBody.from_json(json)
# print the JSON string representation of the object
print(ExtractEvidenceInputBody.to_json())

# convert the object into a dict
extract_evidence_input_body_dict = extract_evidence_input_body_instance.to_dict()
# create an instance of ExtractEvidenceInputBody from a dict
extract_evidence_input_body_from_dict = ExtractEvidenceInputBody.from_dict(extract_evidence_input_body_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


