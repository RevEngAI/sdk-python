# ListAllAnalysesOutputBody


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**next_page_token** | **str** | Opaque cursor to fetch the next page; empty on the last page | [optional] 
**page_size** | **int** | Number of results in this page | 
**results** | [**List[AllAnalysesRecordBody]**](AllAnalysesRecordBody.md) | The page of matching analyses | 
**total_size** | **int** | Number of analyses matching the filters across every page | 

## Example

```python
from revengai.models.list_all_analyses_output_body import ListAllAnalysesOutputBody

# TODO update the JSON string below
json = "{}"
# create an instance of ListAllAnalysesOutputBody from a JSON string
list_all_analyses_output_body_instance = ListAllAnalysesOutputBody.from_json(json)
# print the JSON string representation of the object
print(ListAllAnalysesOutputBody.to_json())

# convert the object into a dict
list_all_analyses_output_body_dict = list_all_analyses_output_body_instance.to_dict()
# create an instance of ListAllAnalysesOutputBody from a dict
list_all_analyses_output_body_from_dict = ListAllAnalysesOutputBody.from_dict(list_all_analyses_output_body_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


