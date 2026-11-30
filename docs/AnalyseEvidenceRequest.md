# AnalyseEvidenceRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**analysis_scope** | **str** | Visibility of the new analysis. Defaults to TEAM for an investigation shared with a team, and to PRIVATE otherwise. | [optional] 
**operations** | [**List[AnalyseEvidenceOperation]**](AnalyseEvidenceOperation.md) | Operations to run on the file. Leave out static-analysis to only run it in the sandbox. The server always adds an unpack attempt. Each operation&#39;s prerequisites must also be requested. | 

## Example

```python
from revengai.models.analyse_evidence_request import AnalyseEvidenceRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AnalyseEvidenceRequest from a JSON string
analyse_evidence_request_instance = AnalyseEvidenceRequest.from_json(json)
# print the JSON string representation of the object
print(AnalyseEvidenceRequest.to_json())

# convert the object into a dict
analyse_evidence_request_dict = analyse_evidence_request_instance.to_dict()
# create an instance of AnalyseEvidenceRequest from a dict
analyse_evidence_request_from_dict = AnalyseEvidenceRequest.from_dict(analyse_evidence_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


