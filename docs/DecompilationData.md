# DecompilationData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**decompilation** | **str** | Source code with placeholders replaced | [optional] 
**source** | **str** | What produced the decompilation: model, the decompiler model alone; model_repaired_by_llm, the model&#39;s output repaired by an LLM; llm_fallback and llm_repaired, an LLM in the model&#39;s place. Absent until a run has succeeded. | [optional] 
**status** | **str** | Task status | 
**truncation** | [**TraceTruncationResult**](TraceTruncationResult.md) | Set when the function was longer than the decompiler can read, so the decompilation covers only its first part. Absent when the decompiler saw the whole function, until a run has succeeded, and for runs that predate the check. | [optional] 

## Example

```python
from revengai.models.decompilation_data import DecompilationData

# TODO update the JSON string below
json = "{}"
# create an instance of DecompilationData from a JSON string
decompilation_data_instance = DecompilationData.from_json(json)
# print the JSON string representation of the object
print(DecompilationData.to_json())

# convert the object into a dict
decompilation_data_dict = decompilation_data_instance.to_dict()
# create an instance of DecompilationData from a dict
decompilation_data_from_dict = DecompilationData.from_dict(decompilation_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


