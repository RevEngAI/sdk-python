# ChangeTrialEndsAtInputBody


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ends_at** | **datetime** | New end date. A date already passed ends the trial for every member within the hour. | 

## Example

```python
from revengai.models.change_trial_ends_at_input_body import ChangeTrialEndsAtInputBody

# TODO update the JSON string below
json = "{}"
# create an instance of ChangeTrialEndsAtInputBody from a JSON string
change_trial_ends_at_input_body_instance = ChangeTrialEndsAtInputBody.from_json(json)
# print the JSON string representation of the object
print(ChangeTrialEndsAtInputBody.to_json())

# convert the object into a dict
change_trial_ends_at_input_body_dict = change_trial_ends_at_input_body_instance.to_dict()
# create an instance of ChangeTrialEndsAtInputBody from a dict
change_trial_ends_at_input_body_from_dict = ChangeTrialEndsAtInputBody.from_dict(change_trial_ends_at_input_body_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


