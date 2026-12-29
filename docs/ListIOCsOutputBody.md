# ListIOCsOutputBody


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**iocs** | [**List[AnalysisIOC]**](AnalysisIOC.md) | Indicators of compromise of the analysis&#39;s binary: those the latest report-analysis run found, then those users added. An indicator whose source does not resolve to a function is still listed, without function details. | 

## Example

```python
from revengai.models.list_iocs_output_body import ListIOCsOutputBody

# TODO update the JSON string below
json = "{}"
# create an instance of ListIOCsOutputBody from a JSON string
list_iocs_output_body_instance = ListIOCsOutputBody.from_json(json)
# print the JSON string representation of the object
print(ListIOCsOutputBody.to_json())

# convert the object into a dict
list_iocs_output_body_dict = list_iocs_output_body_instance.to_dict()
# create an instance of ListIOCsOutputBody from a dict
list_iocs_output_body_from_dict = ListIOCsOutputBody.from_dict(list_iocs_output_body_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


