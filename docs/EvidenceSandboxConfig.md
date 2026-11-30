# EvidenceSandboxConfig


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**archive_entry_path** | **str** | The entry to run when the file is an archive. | [optional] 
**archive_password** | **str** |  | [optional] 
**command_line_args** | **str** |  | [optional] 
**start_method** | **str** |  | [optional] 
**timeout** | **int** |  | [optional] [default to 120]

## Example

```python
from revengai.models.evidence_sandbox_config import EvidenceSandboxConfig

# TODO update the JSON string below
json = "{}"
# create an instance of EvidenceSandboxConfig from a JSON string
evidence_sandbox_config_instance = EvidenceSandboxConfig.from_json(json)
# print the JSON string representation of the object
print(EvidenceSandboxConfig.to_json())

# convert the object into a dict
evidence_sandbox_config_dict = evidence_sandbox_config_instance.to_dict()
# create an instance of EvidenceSandboxConfig from a dict
evidence_sandbox_config_from_dict = EvidenceSandboxConfig.from_dict(evidence_sandbox_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


