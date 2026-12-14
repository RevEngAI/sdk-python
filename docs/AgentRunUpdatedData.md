# AgentRunUpdatedData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**failure_reason** | **str** |  | 
**new** | **str** |  | 
**old** | **str** |  | 
**task_name** | **str** |  | 

## Example

```python
from revengai.models.agent_run_updated_data import AgentRunUpdatedData

# TODO update the JSON string below
json = "{}"
# create an instance of AgentRunUpdatedData from a JSON string
agent_run_updated_data_instance = AgentRunUpdatedData.from_json(json)
# print the JSON string representation of the object
print(AgentRunUpdatedData.to_json())

# convert the object into a dict
agent_run_updated_data_dict = agent_run_updated_data_instance.to_dict()
# create an instance of AgentRunUpdatedData from a dict
agent_run_updated_data_from_dict = AgentRunUpdatedData.from_dict(agent_run_updated_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


