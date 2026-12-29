# TrialSummary


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ends_at** | **datetime** | Date the trial ends. | 

## Example

```python
from revengai.models.trial_summary import TrialSummary

# TODO update the JSON string below
json = "{}"
# create an instance of TrialSummary from a JSON string
trial_summary_instance = TrialSummary.from_json(json)
# print the JSON string representation of the object
print(TrialSummary.to_json())

# convert the object into a dict
trial_summary_dict = trial_summary_instance.to_dict()
# create an instance of TrialSummary from a dict
trial_summary_from_dict = TrialSummary.from_dict(trial_summary_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


