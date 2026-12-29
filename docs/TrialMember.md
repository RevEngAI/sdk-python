# TrialMember


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**end_reason** | **str** | Why the membership ended: the trial expired, a superadmin removed the user, or a paid Stripe subscription superseded it; null while it is active | 
**ended_at** | **datetime** | When the membership ended; null while it is active | 
**first_name** | **str** | Member&#39;s first name | 
**joined_at** | **datetime** | When the user joined the trial | 
**last_name** | **str** | Member&#39;s last name | 
**user_id** | **int** | Member&#39;s user ID | 
**username** | **str** | Member&#39;s username | 

## Example

```python
from revengai.models.trial_member import TrialMember

# TODO update the JSON string below
json = "{}"
# create an instance of TrialMember from a JSON string
trial_member_instance = TrialMember.from_json(json)
# print the JSON string representation of the object
print(TrialMember.to_json())

# convert the object into a dict
trial_member_dict = trial_member_instance.to_dict()
# create an instance of TrialMember from a dict
trial_member_from_dict = TrialMember.from_dict(trial_member_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


