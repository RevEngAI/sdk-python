# Trial


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**created_at** | **datetime** | When the trial was started | 
**created_by** | **int** | User who started the trial; null once that user is deleted | 
**ends_at** | **datetime** | When the trial ends for every member | 
**name** | **str** | Name of the deal the trial is for | 
**tier** | **str** | Tier every member is given | 
**trial_id** | **str** | Trial ID | 

## Example

```python
from revengai.models.trial import Trial

# TODO update the JSON string below
json = "{}"
# create an instance of Trial from a JSON string
trial_instance = Trial.from_json(json)
# print the JSON string representation of the object
print(Trial.to_json())

# convert the object into a dict
trial_dict = trial_instance.to_dict()
# create an instance of Trial from a dict
trial_from_dict = Trial.from_dict(trial_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


