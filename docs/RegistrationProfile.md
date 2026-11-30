# RegistrationProfile


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**company_size** | **str** | Company size | [optional] 
**country** | **str** | ISO 3166-1 alpha-2 country code | 
**current_tooling** | **List[str]** | Reverse engineering tools in use | [optional] 
**job_title** | **str** | Job title | 
**marketing_consent** | **bool** | Whether the user opted in to product updates and news | 
**organisation** | **str** | Organisation name, or Independent / not affiliated | 
**primary_use_case** | **str** | Primary use case | 
**referral_source** | **str** | How the user heard about RevEng.AI | 
**sector** | **str** | Sector | [optional] 

## Example

```python
from revengai.models.registration_profile import RegistrationProfile

# TODO update the JSON string below
json = "{}"
# create an instance of RegistrationProfile from a JSON string
registration_profile_instance = RegistrationProfile.from_json(json)
# print the JSON string representation of the object
print(RegistrationProfile.to_json())

# convert the object into a dict
registration_profile_dict = registration_profile_instance.to_dict()
# create an instance of RegistrationProfile from a dict
registration_profile_from_dict = RegistrationProfile.from_dict(registration_profile_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


