# ListedTeam


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**members_count** | **int** | Number of users in the team. Returned only to platform administrators listing all teams. | [optional] 
**organisation_id** | **int** | Organisation this team belongs to, if any | [optional] 
**plan** | **str** |  | 
**team_id** | **int** |  | 
**team_name** | **str** |  | 

## Example

```python
from revengai.models.listed_team import ListedTeam

# TODO update the JSON string below
json = "{}"
# create an instance of ListedTeam from a JSON string
listed_team_instance = ListedTeam.from_json(json)
# print the JSON string representation of the object
print(ListedTeam.to_json())

# convert the object into a dict
listed_team_dict = listed_team_instance.to_dict()
# create an instance of ListedTeam from a dict
listed_team_from_dict = ListedTeam.from_dict(listed_team_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


