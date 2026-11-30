# ProgressPass


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ended_at** | **datetime** | When the pass reached a final state | [optional] 
**kind** | **str** | What the pass does. Known: repair, quick_repair, refine, fallback. New kinds may appear; show unknown ones generically. | 
**outcome** | **str** | For done passes. accepted: the pass rewrote the result and it was stored. declined: it left it unchanged. pending_save: it rewrote the result, which is not stored yet. New values may appear. | [optional] 
**reason** | **str** | Stable code saying why a pass was skipped, failed or stopped. Known: not_requested, no_call_sites, nothing_to_fix, not_needed, not_applicable, no_time_left, earlier_failed, stopped, error, not_saved, cancelled, fallback_unavailable. New codes may appear. | [optional] 
**started_at** | **datetime** | When the pass started running | [optional] 
**state** | **str** | pending, running, done, skipped, failed, stopped. New states may appear; show unknown ones generically. | 
**step** | **str** | Workflow step the pass belongs to | 

## Example

```python
from revengai.models.progress_pass import ProgressPass

# TODO update the JSON string below
json = "{}"
# create an instance of ProgressPass from a JSON string
progress_pass_instance = ProgressPass.from_json(json)
# print the JSON string representation of the object
print(ProgressPass.to_json())

# convert the object into a dict
progress_pass_dict = progress_pass_instance.to_dict()
# create an instance of ProgressPass from a dict
progress_pass_from_dict = ProgressPass.from_dict(progress_pass_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


