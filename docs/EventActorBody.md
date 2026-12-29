# EventActorBody


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kind** | **str** |  | 
**task_id** | **str** |  | [optional] 
**user_id** | **int** |  | [optional] 
**username** | **str** | The username of the user in user_id. Absent when there is no user, or the user no longer exists. | [optional] 

## Example

```python
from revengai.models.event_actor_body import EventActorBody

# TODO update the JSON string below
json = "{}"
# create an instance of EventActorBody from a JSON string
event_actor_body_instance = EventActorBody.from_json(json)
# print the JSON string representation of the object
print(EventActorBody.to_json())

# convert the object into a dict
event_actor_body_dict = event_actor_body_instance.to_dict()
# create an instance of EventActorBody from a dict
event_actor_body_from_dict = EventActorBody.from_dict(event_actor_body_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


