# StartTrialInputBody


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ends_at** | **datetime** | When the trial ends; must be in the future | 
**name** | **str** | Name of the deal the trial is for | 
**tier** | **str** | Tier to give every member | 
**user_ids** | **List[int]** | Users to put in the trial | 

## Example

```python
from revengai.models.start_trial_input_body import StartTrialInputBody

# TODO update the JSON string below
json = "{}"
# create an instance of StartTrialInputBody from a JSON string
start_trial_input_body_instance = StartTrialInputBody.from_json(json)
# print the JSON string representation of the object
print(StartTrialInputBody.to_json())

# convert the object into a dict
start_trial_input_body_dict = start_trial_input_body_instance.to_dict()
# create an instance of StartTrialInputBody from a dict
start_trial_input_body_from_dict = StartTrialInputBody.from_dict(start_trial_input_body_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


