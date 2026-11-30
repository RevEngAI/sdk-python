# ListEvidenceOutputBody


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**results** | [**List[EvidenceBody]**](EvidenceBody.md) |  | 

## Example

```python
from revengai.models.list_evidence_output_body import ListEvidenceOutputBody

# TODO update the JSON string below
json = "{}"
# create an instance of ListEvidenceOutputBody from a JSON string
list_evidence_output_body_instance = ListEvidenceOutputBody.from_json(json)
# print the JSON string representation of the object
print(ListEvidenceOutputBody.to_json())

# convert the object into a dict
list_evidence_output_body_dict = list_evidence_output_body_instance.to_dict()
# create an instance of ListEvidenceOutputBody from a dict
list_evidence_output_body_from_dict = ListEvidenceOutputBody.from_dict(list_evidence_output_body_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


