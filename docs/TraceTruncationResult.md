# TraceTruncationResult


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**first_unseen_vaddr** | **int** | Address of the first instruction the decompiler did not see. Null when unknown. | 
**kind** | **str** | line: the function was longer than the decompiler can read and was cut. possibly: it may have been; the counts are unknown. encoder: it was longer than the decompiler&#39;s input limit and was cut; the counts are unknown. | 
**total_instructions** | **int** | Instructions in the whole function. Null when unknown. | 
**unseen_instructions** | **int** | Instructions the decompiler did not see. Null when unknown. | 
**unseen_ranges** | [**List[VaddrRange]**](VaddrRange.md) | Address ranges the decompiler did not see. Null when unknown. | 

## Example

```python
from revengai.models.trace_truncation_result import TraceTruncationResult

# TODO update the JSON string below
json = "{}"
# create an instance of TraceTruncationResult from a JSON string
trace_truncation_result_instance = TraceTruncationResult.from_json(json)
# print the JSON string representation of the object
print(TraceTruncationResult.to_json())

# convert the object into a dict
trace_truncation_result_dict = trace_truncation_result_instance.to_dict()
# create an instance of TraceTruncationResult from a dict
trace_truncation_result_from_dict = TraceTruncationResult.from_dict(trace_truncation_result_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


