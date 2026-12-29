# AnalysisIOC


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**description** | **str** | What the indicator means | 
**function_id** | **int** | ID of the function it was found in. Null when the source does not resolve to one. | 
**function_name** | **str** | Name of the function it was found in. Null when the source does not resolve to one. | 
**id** | **int** | ID of the indicator | 
**source** | **str** | Where in the binary it was found, usually a hex address. Null when none was recorded. | 
**source_type** | **str** | Whether the report-analysis agent found the indicator or a user added it | 
**type** | **str** | Indicator type | 
**value** | **str** | The indicator itself | 

## Example

```python
from revengai.models.analysis_ioc import AnalysisIOC

# TODO update the JSON string below
json = "{}"
# create an instance of AnalysisIOC from a JSON string
analysis_ioc_instance = AnalysisIOC.from_json(json)
# print the JSON string representation of the object
print(AnalysisIOC.to_json())

# convert the object into a dict
analysis_ioc_dict = analysis_ioc_instance.to_dict()
# create an instance of AnalysisIOC from a dict
analysis_ioc_from_dict = AnalysisIOC.from_dict(analysis_ioc_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


