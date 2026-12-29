# AllAnalysesRecordBody


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**analysis_id** | **int** | Analysis ID | 
**analysis_scope** | **str** | Scope of the analysis | 
**base_address** | **int** | Binary base address | 
**binary_id** | **int** | Binary ID | 
**binary_name** | **str** | Binary filename | 
**binary_size** | **int** | Binary size in bytes | 
**creation** | **datetime** | When the analysis was created | 
**credit_cost** | **int** | Credit units charged for the analysis | 
**detected_architecture** | **str** | Detected instruction-set architecture; empty when unavailable | 
**detected_binary_format** | **str** | Detected binary container format; empty when unavailable | 
**detected_binary_type** | **str** | Detected operating-system platform; empty when unavailable | 
**detected_language** | **str** | Detected source language; empty when unavailable | 
**function_boundaries_hash** | **str** | Hash of the binary&#39;s provided function boundaries | 
**model_id** | **int** | Model ID | 
**model_name** | **str** | Model name | 
**model_upgrade_available** | **bool** | True when the analysis ran on a model older than the current one, so its owner can re-analyse it on the latest. Describes the analysis, not the caller&#39;s rights — only the owner may act on it | 
**sha_256_hash** | **str** | SHA-256 hash of the binary | 
**status** | **str** | Analysis status | 
**supplied_architecture** | **str** | User-supplied instruction-set architecture; \&quot;AUTO\&quot; when not overridden | 
**supplied_binary_format** | **str** | User-supplied binary container format; \&quot;AUTO\&quot; when not overridden | 
**supplied_binary_type** | **str** | User-supplied operating-system platform; \&quot;AUTO\&quot; when not overridden | 
**tags** | [**List[AnalysisTagBody]**](AnalysisTagBody.md) | Tags associated with the binary | 
**team_id** | **int** | ID of the team the analysis belongs to, or null | 
**user_id** | **int** | ID of the user who owns the analysis | 
**username** | **str** | Username of the analysis owner | 

## Example

```python
from revengai.models.all_analyses_record_body import AllAnalysesRecordBody

# TODO update the JSON string below
json = "{}"
# create an instance of AllAnalysesRecordBody from a JSON string
all_analyses_record_body_instance = AllAnalysesRecordBody.from_json(json)
# print the JSON string representation of the object
print(AllAnalysesRecordBody.to_json())

# convert the object into a dict
all_analyses_record_body_dict = all_analyses_record_body_instance.to_dict()
# create an instance of AllAnalysesRecordBody from a dict
all_analyses_record_body_from_dict = AllAnalysesRecordBody.from_dict(all_analyses_record_body_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


