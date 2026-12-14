# GlobalVariableVersion


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**updated_at** | **datetime** | When this version was written. Absent on a version that predates the recorded history. | [optional] 
**updated_by** | [**HistoryActor**](HistoryActor.md) | Who wrote this version. Absent on a version that predates the recorded history. | [optional] 
**value** | [**GlobalVariable**](GlobalVariable.md) | The global as it stood in this version. | 

## Example

```python
from revengai.models.global_variable_version import GlobalVariableVersion

# TODO update the JSON string below
json = "{}"
# create an instance of GlobalVariableVersion from a JSON string
global_variable_version_instance = GlobalVariableVersion.from_json(json)
# print the JSON string representation of the object
print(GlobalVariableVersion.to_json())

# convert the object into a dict
global_variable_version_dict = global_variable_version_instance.to_dict()
# create an instance of GlobalVariableVersion from a dict
global_variable_version_from_dict = GlobalVariableVersion.from_dict(global_variable_version_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


