# AddTrialMembersInputBody


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**user_ids** | **List[int]** | Users to add to the trial | 

## Example

```python
from revengai.models.add_trial_members_input_body import AddTrialMembersInputBody

# TODO update the JSON string below
json = "{}"
# create an instance of AddTrialMembersInputBody from a JSON string
add_trial_members_input_body_instance = AddTrialMembersInputBody.from_json(json)
# print the JSON string representation of the object
print(AddTrialMembersInputBody.to_json())

# convert the object into a dict
add_trial_members_input_body_dict = add_trial_members_input_body_instance.to_dict()
# create an instance of AddTrialMembersInputBody from a dict
add_trial_members_input_body_from_dict = AddTrialMembersInputBody.from_dict(add_trial_members_input_body_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


