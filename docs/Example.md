# Example


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**analysis_id** | **int** | Analysis ID | 
**analysis_scope** | **str** | Scope of the analysis (always PUBLIC for examples) | 
**binary_id** | **int** | Binary ID | 
**binary_name** | **str** | Binary filename | 
**binary_size** | **int** | Binary size in bytes | 
**creation** | **datetime** | When the analysis was created | 
**detected_architecture** | **str** | Detected instruction-set architecture; empty when unavailable | 
**detected_binary_type** | **str** | Detected operating-system platform; empty when unavailable | 
**is_owner** | **bool** | True when the caller owns the analysis | 
**model_id** | **int** | Model ID | 
**model_name** | **str** | Model name | 
**sha_256_hash** | **str** | SHA-256 hash of the binary | 
**status** | **str** | Analysis status | 
**supplied_architecture** | **str** | User-supplied instruction-set architecture; \&quot;AUTO\&quot; when not overridden | 
**supplied_binary_type** | **str** | User-supplied operating-system platform; \&quot;AUTO\&quot; when not overridden | 
**tags** | **List[Optional[str]]** | Tags associated with this binary | 
**username** | **str** | Username of the analysis owner | 

## Example

```python
from revengai.models.example import Example

# TODO update the JSON string below
json = "{}"
# create an instance of Example from a JSON string
example_instance = Example.from_json(json)
# print the JSON string representation of the object
print(Example.to_json())

# convert the object into a dict
example_dict = example_instance.to_dict()
# create an instance of Example from a dict
example_from_dict = Example.from_dict(example_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


