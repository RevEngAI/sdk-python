# ListTrialsOutputBody


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**total** | **int** | Number of trials matching the status filter, across all pages | 
**trials** | [**List[TrialWithMembers]**](TrialWithMembers.md) | One page of trials with their current and past members, newest first | 

## Example

```python
from revengai.models.list_trials_output_body import ListTrialsOutputBody

# TODO update the JSON string below
json = "{}"
# create an instance of ListTrialsOutputBody from a JSON string
list_trials_output_body_instance = ListTrialsOutputBody.from_json(json)
# print the JSON string representation of the object
print(ListTrialsOutputBody.to_json())

# convert the object into a dict
list_trials_output_body_dict = list_trials_output_body_instance.to_dict()
# create an instance of ListTrialsOutputBody from a dict
list_trials_output_body_from_dict = ListTrialsOutputBody.from_dict(list_trials_output_body_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


