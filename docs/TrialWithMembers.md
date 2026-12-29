# TrialWithMembers


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**created_at** | **datetime** | When the trial was started | 
**created_by** | **int** | User who started the trial; null once that user is deleted | 
**ends_at** | **datetime** | When the trial ends for every member | 
**members** | [**List[TrialMember]**](TrialMember.md) | Current and past members, oldest membership first | 
**name** | **str** | Name of the deal the trial is for | 
**tier** | **str** | Tier every member is given | 
**trial_id** | **str** | Trial ID | 

## Example

```python
from revengai.models.trial_with_members import TrialWithMembers

# TODO update the JSON string below
json = "{}"
# create an instance of TrialWithMembers from a JSON string
trial_with_members_instance = TrialWithMembers.from_json(json)
# print the JSON string representation of the object
print(TrialWithMembers.to_json())

# convert the object into a dict
trial_with_members_dict = trial_with_members_instance.to_dict()
# create an instance of TrialWithMembers from a dict
trial_with_members_from_dict = TrialWithMembers.from_dict(trial_with_members_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


