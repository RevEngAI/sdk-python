# TopFamily


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**collection_id** | **int** | Public collection of the family&#39;s corpus binaries, if one exists | 
**collection_size** | **int** | Number of binaries in that collection | 
**daily_matches** | **int** | Analyses that matched the family in the last 24 hours | 
**name** | **str** | Family name | 
**rank** | **int** | Position in the ranking, from 1 | 
**weekly_matches** | **int** | Analyses that matched the family in the last 7 days | 
**weekly_trend_percent** | **float** | Change of weekly_matches against the 7 days before, in percent; null when those had none | 

## Example

```python
from revengai.models.top_family import TopFamily

# TODO update the JSON string below
json = "{}"
# create an instance of TopFamily from a JSON string
top_family_instance = TopFamily.from_json(json)
# print the JSON string representation of the object
print(TopFamily.to_json())

# convert the object into a dict
top_family_dict = top_family_instance.to_dict()
# create an instance of TopFamily from a dict
top_family_from_dict = TopFamily.from_dict(top_family_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


