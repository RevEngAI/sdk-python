# revengai.InvestigationsApi

All URIs are relative to *https://api.reveng.ai*

Method | HTTP request | Description
------------- | ------------- | -------------
[**v3_analyse_investigation_evidence**](InvestigationsApi.md#v3_analyse_investigation_evidence) | **POST** /v3/investigations/{investigation_id}/evidence/{evidence_id}/analyse | Analyse a file held as evidence of an investigation.
[**v3_create_investigation**](InvestigationsApi.md#v3_create_investigation) | **POST** /v3/investigations | Create an investigation.
[**v3_create_investigation_conversation**](InvestigationsApi.md#v3_create_investigation_conversation) | **POST** /v3/investigations/{investigation_id}/conversations | Get or start the conversation of an investigation.
[**v3_delete_investigation**](InvestigationsApi.md#v3_delete_investigation) | **DELETE** /v3/investigations/{investigation_id} | Delete an investigation.
[**v3_delete_investigation_evidence**](InvestigationsApi.md#v3_delete_investigation_evidence) | **DELETE** /v3/investigations/{investigation_id}/evidence/{evidence_id} | Remove a piece of evidence from an investigation.
[**v3_download_investigation_evidence**](InvestigationsApi.md#v3_download_investigation_evidence) | **GET** /v3/investigations/{investigation_id}/evidence/{evidence_id}/download | Download a piece of evidence of an investigation.
[**v3_download_investigation_export**](InvestigationsApi.md#v3_download_investigation_export) | **GET** /v3/investigations/{investigation_id}/export/{task_id} | Download an investigation export.
[**v3_extract_investigation_evidence**](InvestigationsApi.md#v3_extract_investigation_evidence) | **POST** /v3/investigations/{investigation_id}/evidence/{evidence_id}/extract | Extract an archive held as evidence of an investigation.
[**v3_get_investigation**](InvestigationsApi.md#v3_get_investigation) | **GET** /v3/investigations/{investigation_id} | Get an investigation.
[**v3_get_investigation_evidence**](InvestigationsApi.md#v3_get_investigation_evidence) | **GET** /v3/investigations/{investigation_id}/evidence/{evidence_id} | Get one piece of evidence of an investigation.
[**v3_get_investigation_export_operation**](InvestigationsApi.md#v3_get_investigation_export_operation) | **GET** /v3/operations/investigation-export/{task_id} | Get an investigation export operation.
[**v3_get_investigation_finding**](InvestigationsApi.md#v3_get_investigation_finding) | **GET** /v3/investigations/{investigation_id}/findings/{finding_id} | Get a finding of an investigation.
[**v3_list_investigation_agent_runs**](InvestigationsApi.md#v3_list_investigation_agent_runs) | **GET** /v3/investigations/agent-runs | List agent runs on investigations.
[**v3_list_investigation_conversations**](InvestigationsApi.md#v3_list_investigation_conversations) | **GET** /v3/investigations/{investigation_id}/conversations | List the conversations of an investigation.
[**v3_list_investigation_events**](InvestigationsApi.md#v3_list_investigation_events) | **GET** /v3/investigations/{investigation_id}/events | List an investigation&#39;s events.
[**v3_list_investigation_evidence**](InvestigationsApi.md#v3_list_investigation_evidence) | **GET** /v3/investigations/{investigation_id}/evidence | List the evidence of an investigation.
[**v3_list_investigation_findings**](InvestigationsApi.md#v3_list_investigation_findings) | **GET** /v3/investigations/{investigation_id}/findings | List the findings of an investigation.
[**v3_list_investigation_spend**](InvestigationsApi.md#v3_list_investigation_spend) | **GET** /v3/investigations/{investigation_id}/spend | List what an investigation spent.
[**v3_list_investigations**](InvestigationsApi.md#v3_list_investigations) | **GET** /v3/investigations | List investigations.
[**v3_patch_investigation**](InvestigationsApi.md#v3_patch_investigation) | **PATCH** /v3/investigations/{investigation_id} | Update an investigation.
[**v3_patch_investigation_evidence**](InvestigationsApi.md#v3_patch_investigation_evidence) | **PATCH** /v3/investigations/{investigation_id}/evidence/{evidence_id} | Rename a piece of evidence of an investigation.
[**v3_queue_investigation_export**](InvestigationsApi.md#v3_queue_investigation_export) | **POST** /v3/investigations/{investigation_id}:export | Start exporting an investigation.
[**v3_set_investigation_budget**](InvestigationsApi.md#v3_set_investigation_budget) | **PUT** /v3/investigations/{investigation_id}/budget | Set the budget of an investigation.
[**v3_upload_investigation_evidence**](InvestigationsApi.md#v3_upload_investigation_evidence) | **POST** /v3/investigations/{investigation_id}/evidence | Upload a file as evidence of an investigation.
[**v3_websocket**](InvestigationsApi.md#v3_websocket) | **GET** /v3/ws | Open the WebSocket.


# **v3_analyse_investigation_evidence**
> EvidenceBody v3_analyse_investigation_evidence(investigation_id, evidence_id, analyse_evidence_request)

Analyse a file held as evidence of an investigation.

Creates a new analysis of a file held as evidence and records it on the same evidence, which keeps its ID, name, file and added time. Findings that cite the evidence keep citing it, and it is listed as the analysis while the analysis is active, and as the file again once the analysis is deleted. An unpack is always run too, and anything it unpacks is added as evidence under this one. The current model is used. The analysis is TEAM-scoped for an investigation shared with a team and PRIVATE otherwise, unless `analysis_scope` says otherwise. Credits and tier rules apply as on POST /v3/analyses. Only the owner can analyse evidence, and only evidence that is not already read as an analysis.

**Error codes:**
- `400` [`BAD_REQUEST`](/errors/BAD_REQUEST) — Bad Request
- `403` [`ACCESS_DENIED`](/errors/ACCESS_DENIED) — Access Denied
- `402` [`INSUFFICIENT_CREDITS`](/errors/INSUFFICIENT_CREDITS) — Insufficient Credits
- `409` [`CONFLICT`](/errors/CONFLICT) — Conflict
- `404` [`NOT_FOUND`](/errors/NOT_FOUND) — Not Found
- `413` [`REQUEST_ENTITY_TOO_LARGE`](/errors/REQUEST_ENTITY_TOO_LARGE) — Request Entity Too Large

### Example

* Api Key Authentication (APIKey):
* Bearer Authentication (bearerAuth):

```python
import revengai
from revengai.models.analyse_evidence_request import AnalyseEvidenceRequest
from revengai.models.evidence_body import EvidenceBody
from revengai.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.reveng.ai
# See configuration.py for a list of all supported configuration parameters.
configuration = revengai.Configuration(
    host = "https://api.reveng.ai"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: APIKey
configuration.api_key['APIKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['APIKey'] = 'Bearer'

# Configure Bearer authorization: bearerAuth
configuration = revengai.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with revengai.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = revengai.InvestigationsApi(api_client)
    investigation_id = 56 # int | 
    evidence_id = 56 # int | 
    analyse_evidence_request = revengai.AnalyseEvidenceRequest() # AnalyseEvidenceRequest | 

    try:
        # Analyse a file held as evidence of an investigation.
        api_response = api_instance.v3_analyse_investigation_evidence(investigation_id, evidence_id, analyse_evidence_request)
        print("The response of InvestigationsApi->v3_analyse_investigation_evidence:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InvestigationsApi->v3_analyse_investigation_evidence: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **investigation_id** | **int**|  | 
 **evidence_id** | **int**|  | 
 **analyse_evidence_request** | [**AnalyseEvidenceRequest**](AnalyseEvidenceRequest.md)|  | 

### Return type

[**EvidenceBody**](EvidenceBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Created |  -  |
**400** | Bad Request |  -  |
**402** | Payment Required |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**409** | Conflict |  -  |
**413** | Request Entity Too Large |  -  |
**422** | Unprocessable Entity |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **v3_create_investigation**
> InvestigationBody v3_create_investigation(create_investigation_input_body)

Create an investigation.

Creates an investigation owned by the caller, initially open and empty.

**Error codes:**
- `422` [`VALIDATION_FAILED`](/errors/VALIDATION_FAILED) — Validation Failed

### Example

* Api Key Authentication (APIKey):
* Bearer Authentication (bearerAuth):

```python
import revengai
from revengai.models.create_investigation_input_body import CreateInvestigationInputBody
from revengai.models.investigation_body import InvestigationBody
from revengai.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.reveng.ai
# See configuration.py for a list of all supported configuration parameters.
configuration = revengai.Configuration(
    host = "https://api.reveng.ai"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: APIKey
configuration.api_key['APIKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['APIKey'] = 'Bearer'

# Configure Bearer authorization: bearerAuth
configuration = revengai.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with revengai.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = revengai.InvestigationsApi(api_client)
    create_investigation_input_body = revengai.CreateInvestigationInputBody() # CreateInvestigationInputBody | 

    try:
        # Create an investigation.
        api_response = api_instance.v3_create_investigation(create_investigation_input_body)
        print("The response of InvestigationsApi->v3_create_investigation:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InvestigationsApi->v3_create_investigation: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_investigation_input_body** | [**CreateInvestigationInputBody**](CreateInvestigationInputBody.md)|  | 

### Return type

[**InvestigationBody**](InvestigationBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Created |  -  |
**422** | Unprocessable Entity |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **v3_create_investigation_conversation**
> ConversationBody v3_create_investigation_conversation(investigation_id, create_conversation_input_body)

Get or start the conversation of an investigation.

Returns the investigation's chat conversation, starting it on the first call. An investigation has one conversation. Anyone who can see the investigation can call this. Send messages in it with the /v2/conversations endpoints; only users who can edit the investigation can send messages in it or control its runs, and each run acts as the user who sent its message. Deleting the investigation deletes its conversation.

**Error codes:**
- `404` [`NOT_FOUND`](/errors/NOT_FOUND) — Not Found
- `422` [`VALIDATION_FAILED`](/errors/VALIDATION_FAILED) — Validation Failed

### Example

* Api Key Authentication (APIKey):
* Bearer Authentication (bearerAuth):

```python
import revengai
from revengai.models.conversation_body import ConversationBody
from revengai.models.create_conversation_input_body import CreateConversationInputBody
from revengai.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.reveng.ai
# See configuration.py for a list of all supported configuration parameters.
configuration = revengai.Configuration(
    host = "https://api.reveng.ai"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: APIKey
configuration.api_key['APIKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['APIKey'] = 'Bearer'

# Configure Bearer authorization: bearerAuth
configuration = revengai.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with revengai.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = revengai.InvestigationsApi(api_client)
    investigation_id = 56 # int | 
    create_conversation_input_body = revengai.CreateConversationInputBody() # CreateConversationInputBody | 

    try:
        # Get or start the conversation of an investigation.
        api_response = api_instance.v3_create_investigation_conversation(investigation_id, create_conversation_input_body)
        print("The response of InvestigationsApi->v3_create_investigation_conversation:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InvestigationsApi->v3_create_investigation_conversation: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **investigation_id** | **int**|  | 
 **create_conversation_input_body** | [**CreateConversationInputBody**](CreateConversationInputBody.md)|  | 

### Return type

[**ConversationBody**](ConversationBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Created |  -  |
**404** | Not Found |  -  |
**422** | Unprocessable Entity |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **v3_delete_investigation**
> v3_delete_investigation(investigation_id)

Delete an investigation.

Deletes an investigation with its evidence, findings and conversations. The analyses it held are not deleted. Only the owner can delete an investigation.

**Error codes:**
- `404` [`NOT_FOUND`](/errors/NOT_FOUND) — Not Found
- `403` [`ACCESS_DENIED`](/errors/ACCESS_DENIED) — Access Denied

### Example

* Api Key Authentication (APIKey):
* Bearer Authentication (bearerAuth):

```python
import revengai
from revengai.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.reveng.ai
# See configuration.py for a list of all supported configuration parameters.
configuration = revengai.Configuration(
    host = "https://api.reveng.ai"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: APIKey
configuration.api_key['APIKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['APIKey'] = 'Bearer'

# Configure Bearer authorization: bearerAuth
configuration = revengai.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with revengai.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = revengai.InvestigationsApi(api_client)
    investigation_id = 56 # int | 

    try:
        # Delete an investigation.
        api_instance.v3_delete_investigation(investigation_id)
    except Exception as e:
        print("Exception when calling InvestigationsApi->v3_delete_investigation: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **investigation_id** | **int**|  | 

### Return type

void (empty response body)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | No Content |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**422** | Unprocessable Entity |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **v3_delete_investigation_evidence**
> v3_delete_investigation_evidence(investigation_id, evidence_id)

Remove a piece of evidence from an investigation.

Takes an analysis or file out of the investigation, together with any evidence derived from it, such as the files extracted from an archive. Analyses are not deleted. Findings that cite removed evidence are kept and no longer refer to it. Only the owner can remove evidence.

**Error codes:**
- `404` [`NOT_FOUND`](/errors/NOT_FOUND) — Not Found
- `403` [`ACCESS_DENIED`](/errors/ACCESS_DENIED) — Access Denied

### Example

* Api Key Authentication (APIKey):
* Bearer Authentication (bearerAuth):

```python
import revengai
from revengai.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.reveng.ai
# See configuration.py for a list of all supported configuration parameters.
configuration = revengai.Configuration(
    host = "https://api.reveng.ai"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: APIKey
configuration.api_key['APIKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['APIKey'] = 'Bearer'

# Configure Bearer authorization: bearerAuth
configuration = revengai.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with revengai.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = revengai.InvestigationsApi(api_client)
    investigation_id = 56 # int | 
    evidence_id = 56 # int | 

    try:
        # Remove a piece of evidence from an investigation.
        api_instance.v3_delete_investigation_evidence(investigation_id, evidence_id)
    except Exception as e:
        print("Exception when calling InvestigationsApi->v3_delete_investigation_evidence: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **investigation_id** | **int**|  | 
 **evidence_id** | **int**|  | 

### Return type

void (empty response body)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | No Content |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**422** | Unprocessable Entity |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **v3_download_investigation_evidence**
> v3_download_investigation_evidence(investigation_id, evidence_id)

Download a piece of evidence of an investigation.

Streams the evidence's content as a zip protected with the password `infected`, holding one entry named after the file or the analysis's binary. Evidence that holds a file, analysed or not, can be downloaded by anyone who can see the investigation. Any other analysis's binary can only be downloaded by those who may download it from /v3/binaries/{binary_id}/download-zipped: its owner or an admin.

**Error codes:**
- `404` [`NOT_FOUND`](/errors/NOT_FOUND) — Not Found
- `403` [`ACCESS_DENIED`](/errors/ACCESS_DENIED) — Access Denied

### Example

* Api Key Authentication (APIKey):
* Bearer Authentication (bearerAuth):

```python
import revengai
from revengai.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.reveng.ai
# See configuration.py for a list of all supported configuration parameters.
configuration = revengai.Configuration(
    host = "https://api.reveng.ai"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: APIKey
configuration.api_key['APIKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['APIKey'] = 'Bearer'

# Configure Bearer authorization: bearerAuth
configuration = revengai.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with revengai.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = revengai.InvestigationsApi(api_client)
    investigation_id = 56 # int | 
    evidence_id = 56 # int | 

    try:
        # Download a piece of evidence of an investigation.
        api_instance.v3_download_investigation_evidence(investigation_id, evidence_id)
    except Exception as e:
        print("Exception when calling InvestigationsApi->v3_download_investigation_evidence: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **investigation_id** | **int**|  | 
 **evidence_id** | **int**|  | 

### Return type

void (empty response body)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**422** | Unprocessable Entity |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **v3_download_investigation_export**
> v3_download_investigation_export(investigation_id, task_id)

Download an investigation export.

Downloads a finished export as `investigation-{investigation_id}.zip`, protected with the password `infected`. Returns 404 if the export isn't finished, isn't yours or is no longer available; start the export again if it is gone.

**Error codes:**
- `404` [`NOT_FOUND`](/errors/NOT_FOUND) — Not Found

### Example

* Api Key Authentication (APIKey):
* Bearer Authentication (bearerAuth):

```python
import revengai
from revengai.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.reveng.ai
# See configuration.py for a list of all supported configuration parameters.
configuration = revengai.Configuration(
    host = "https://api.reveng.ai"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: APIKey
configuration.api_key['APIKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['APIKey'] = 'Bearer'

# Configure Bearer authorization: bearerAuth
configuration = revengai.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with revengai.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = revengai.InvestigationsApi(api_client)
    investigation_id = 56 # int | 
    task_id = 'task_id_example' # str | Task ID returned by starting the export

    try:
        # Download an investigation export.
        api_instance.v3_download_investigation_export(investigation_id, task_id)
    except Exception as e:
        print("Exception when calling InvestigationsApi->v3_download_investigation_export: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **investigation_id** | **int**|  | 
 **task_id** | **str**| Task ID returned by starting the export | 

### Return type

void (empty response body)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**404** | Not Found |  -  |
**422** | Unprocessable Entity |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **v3_extract_investigation_evidence**
> v3_extract_investigation_evidence(investigation_id, evidence_id, extract_evidence_input_body=extract_evidence_input_body)

Extract an archive held as evidence of an investigation.

Starts extracting a .zip, .7z, .rar, .tar, .tgz, .tar.gz, .tar.xz or .tar.bz2 archive held as evidence and returns at once, setting the evidence's `extraction_status` to EXTRACTING. Each file inside, including those in nested archives, is added as file evidence under the archive; files it already has are not added again. An archive with over 500 files, or a file over the evidence size limit, adds nothing and ends TOO_LARGE. Give `password` for an archive that needs one; without it, the archive is tried with no password and then with the password `infected`. When it ends, `extraction_status` says how it went and you receive an INVESTIGATION.EVIDENCE_UPDATED notification. An archive can be extracted again whatever its status, except while it is being extracted. Only the owner can extract evidence, and only evidence with `can_extract` set.

**Error codes:**
- `400` [`BAD_REQUEST`](/errors/BAD_REQUEST) — Bad Request
- `403` [`ACCESS_DENIED`](/errors/ACCESS_DENIED) — Access Denied
- `404` [`NOT_FOUND`](/errors/NOT_FOUND) — Not Found
- `409` [`CONFLICT`](/errors/CONFLICT) — Conflict

### Example

* Api Key Authentication (APIKey):
* Bearer Authentication (bearerAuth):

```python
import revengai
from revengai.models.extract_evidence_input_body import ExtractEvidenceInputBody
from revengai.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.reveng.ai
# See configuration.py for a list of all supported configuration parameters.
configuration = revengai.Configuration(
    host = "https://api.reveng.ai"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: APIKey
configuration.api_key['APIKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['APIKey'] = 'Bearer'

# Configure Bearer authorization: bearerAuth
configuration = revengai.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with revengai.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = revengai.InvestigationsApi(api_client)
    investigation_id = 56 # int | 
    evidence_id = 56 # int | 
    extract_evidence_input_body = revengai.ExtractEvidenceInputBody() # ExtractEvidenceInputBody |  (optional)

    try:
        # Extract an archive held as evidence of an investigation.
        api_instance.v3_extract_investigation_evidence(investigation_id, evidence_id, extract_evidence_input_body=extract_evidence_input_body)
    except Exception as e:
        print("Exception when calling InvestigationsApi->v3_extract_investigation_evidence: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **investigation_id** | **int**|  | 
 **evidence_id** | **int**|  | 
 **extract_evidence_input_body** | [**ExtractEvidenceInputBody**](ExtractEvidenceInputBody.md)|  | [optional] 

### Return type

void (empty response body)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Accepted |  -  |
**400** | Bad Request |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**409** | Conflict |  -  |
**422** | Unprocessable Entity |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **v3_get_investigation**
> GetInvestigationOutputBody v3_get_investigation(investigation_id)

Get an investigation.

Gets a single investigation, including the IDs of the analyses in it that the caller may see.

**Error codes:**
- `404` [`NOT_FOUND`](/errors/NOT_FOUND) — Not Found

### Example

* Api Key Authentication (APIKey):
* Bearer Authentication (bearerAuth):

```python
import revengai
from revengai.models.get_investigation_output_body import GetInvestigationOutputBody
from revengai.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.reveng.ai
# See configuration.py for a list of all supported configuration parameters.
configuration = revengai.Configuration(
    host = "https://api.reveng.ai"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: APIKey
configuration.api_key['APIKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['APIKey'] = 'Bearer'

# Configure Bearer authorization: bearerAuth
configuration = revengai.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with revengai.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = revengai.InvestigationsApi(api_client)
    investigation_id = 56 # int | 

    try:
        # Get an investigation.
        api_response = api_instance.v3_get_investigation(investigation_id)
        print("The response of InvestigationsApi->v3_get_investigation:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InvestigationsApi->v3_get_investigation: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **investigation_id** | **int**|  | 

### Return type

[**GetInvestigationOutputBody**](GetInvestigationOutputBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**404** | Not Found |  -  |
**422** | Unprocessable Entity |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **v3_get_investigation_evidence**
> EvidenceBody v3_get_investigation_evidence(investigation_id, evidence_id)

Get one piece of evidence of an investigation.

Returns one analysis or file held as evidence by the investigation, as the evidence list shows it. Visible to anyone who can see the investigation. Evidence that holds only a deleted analysis is not found.

**Error codes:**
- `404` [`NOT_FOUND`](/errors/NOT_FOUND) — Not Found

### Example

* Api Key Authentication (APIKey):
* Bearer Authentication (bearerAuth):

```python
import revengai
from revengai.models.evidence_body import EvidenceBody
from revengai.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.reveng.ai
# See configuration.py for a list of all supported configuration parameters.
configuration = revengai.Configuration(
    host = "https://api.reveng.ai"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: APIKey
configuration.api_key['APIKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['APIKey'] = 'Bearer'

# Configure Bearer authorization: bearerAuth
configuration = revengai.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with revengai.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = revengai.InvestigationsApi(api_client)
    investigation_id = 56 # int | 
    evidence_id = 56 # int | 

    try:
        # Get one piece of evidence of an investigation.
        api_response = api_instance.v3_get_investigation_evidence(investigation_id, evidence_id)
        print("The response of InvestigationsApi->v3_get_investigation_evidence:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InvestigationsApi->v3_get_investigation_evidence: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **investigation_id** | **int**|  | 
 **evidence_id** | **int**|  | 

### Return type

[**EvidenceBody**](EvidenceBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**404** | Not Found |  -  |
**422** | Unprocessable Entity |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **v3_get_investigation_export_operation**
> OperationInvestigationExportMetadataInvestigationExportResult v3_get_investigation_export_operation(task_id)

Get an investigation export operation.

Returns the state of an export you started. `done` is the only readiness signal: while false, poll again; once true, exactly one of `response` or `error` is set. Returns 404 for an export that isn't yours or is no longer available; start the export again in that case.

**Error codes:**
- `404` [`NOT_FOUND`](/errors/NOT_FOUND) — Not Found

### Example

* Api Key Authentication (APIKey):
* Bearer Authentication (bearerAuth):

```python
import revengai
from revengai.models.operation_investigation_export_metadata_investigation_export_result import OperationInvestigationExportMetadataInvestigationExportResult
from revengai.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.reveng.ai
# See configuration.py for a list of all supported configuration parameters.
configuration = revengai.Configuration(
    host = "https://api.reveng.ai"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: APIKey
configuration.api_key['APIKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['APIKey'] = 'Bearer'

# Configure Bearer authorization: bearerAuth
configuration = revengai.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with revengai.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = revengai.InvestigationsApi(api_client)
    task_id = 'task_id_example' # str | Task ID returned by starting the export

    try:
        # Get an investigation export operation.
        api_response = api_instance.v3_get_investigation_export_operation(task_id)
        print("The response of InvestigationsApi->v3_get_investigation_export_operation:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InvestigationsApi->v3_get_investigation_export_operation: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **task_id** | **str**| Task ID returned by starting the export | 

### Return type

[**OperationInvestigationExportMetadataInvestigationExportResult**](OperationInvestigationExportMetadataInvestigationExportResult.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**404** | Not Found |  -  |
**422** | Unprocessable Entity |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **v3_get_investigation_finding**
> GetFindingOutputBody v3_get_investigation_finding(investigation_id, finding_id)

Get a finding of an investigation.

Gets a single finding, including the IDs of the evidence it cites and of the analyses it was derived from. Both include analyses the caller could not see on their own; opening such an analysis still requires access to it.

**Error codes:**
- `404` [`NOT_FOUND`](/errors/NOT_FOUND) — Not Found

### Example

* Api Key Authentication (APIKey):
* Bearer Authentication (bearerAuth):

```python
import revengai
from revengai.models.get_finding_output_body import GetFindingOutputBody
from revengai.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.reveng.ai
# See configuration.py for a list of all supported configuration parameters.
configuration = revengai.Configuration(
    host = "https://api.reveng.ai"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: APIKey
configuration.api_key['APIKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['APIKey'] = 'Bearer'

# Configure Bearer authorization: bearerAuth
configuration = revengai.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with revengai.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = revengai.InvestigationsApi(api_client)
    investigation_id = 56 # int | 
    finding_id = 56 # int | 

    try:
        # Get a finding of an investigation.
        api_response = api_instance.v3_get_investigation_finding(investigation_id, finding_id)
        print("The response of InvestigationsApi->v3_get_investigation_finding:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InvestigationsApi->v3_get_investigation_finding: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **investigation_id** | **int**|  | 
 **finding_id** | **int**|  | 

### Return type

[**GetFindingOutputBody**](GetFindingOutputBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**404** | Not Found |  -  |
**422** | Unprocessable Entity |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **v3_list_investigation_agent_runs**
> ListAgentRunsOutputBody v3_list_investigation_agent_runs(investigation_id=investigation_id, owner_id=owner_id, status=status, severity=severity, search=search, limit=limit, offset=offset)

List agent runs on investigations.

Lists the runs of agents on the files of the investigations you can see, most recently updated first, each with a summary of its result once it is done. A run on a file held by several investigations is listed once for each. Only files you may see are included. Supports narrowing to one investigation, filtering by the investigations' owner, status, severity and name, and pagination.

**Error codes:**
- `422` [`VALIDATION_FAILED`](/errors/VALIDATION_FAILED) — Validation Failed

### Example

* Api Key Authentication (APIKey):
* Bearer Authentication (bearerAuth):

```python
import revengai
from revengai.models.list_agent_runs_output_body import ListAgentRunsOutputBody
from revengai.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.reveng.ai
# See configuration.py for a list of all supported configuration parameters.
configuration = revengai.Configuration(
    host = "https://api.reveng.ai"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: APIKey
configuration.api_key['APIKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['APIKey'] = 'Bearer'

# Configure Bearer authorization: bearerAuth
configuration = revengai.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with revengai.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = revengai.InvestigationsApi(api_client)
    investigation_id = 0 # int | Only return runs on the files of this investigation. 0 returns runs across every investigation you can see. (optional) (default to 0)
    owner_id = [56] # List[int] | Only return runs in investigations owned by one of these user IDs. (optional)
    status = ['status_example'] # List[str] | Only return runs in investigations in one of these statuses. (optional)
    severity = ['severity_example'] # List[str] | Only return runs in investigations with one of these severities. (optional)
    search = 'search_example' # str | Only return runs in investigations whose name contains this text, ignoring case. (optional)
    limit = 20 # int |  (optional) (default to 20)
    offset = 0 # int |  (optional) (default to 0)

    try:
        # List agent runs on investigations.
        api_response = api_instance.v3_list_investigation_agent_runs(investigation_id=investigation_id, owner_id=owner_id, status=status, severity=severity, search=search, limit=limit, offset=offset)
        print("The response of InvestigationsApi->v3_list_investigation_agent_runs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InvestigationsApi->v3_list_investigation_agent_runs: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **investigation_id** | **int**| Only return runs on the files of this investigation. 0 returns runs across every investigation you can see. | [optional] [default to 0]
 **owner_id** | [**List[int]**](int.md)| Only return runs in investigations owned by one of these user IDs. | [optional] 
 **status** | [**List[str]**](str.md)| Only return runs in investigations in one of these statuses. | [optional] 
 **severity** | [**List[str]**](str.md)| Only return runs in investigations with one of these severities. | [optional] 
 **search** | **str**| Only return runs in investigations whose name contains this text, ignoring case. | [optional] 
 **limit** | **int**|  | [optional] [default to 20]
 **offset** | **int**|  | [optional] [default to 0]

### Return type

[**ListAgentRunsOutputBody**](ListAgentRunsOutputBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**422** | Unprocessable Entity |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **v3_list_investigation_conversations**
> ListConversationsOutputBody v3_list_investigation_conversations(investigation_id, limit=limit, offset=offset)

List the conversations of an investigation.

Lists the chat conversations held by the investigation, whoever started them, most recently active first. Visible to anyone who can see the investigation. Supports pagination.

**Error codes:**
- `404` [`NOT_FOUND`](/errors/NOT_FOUND) — Not Found
- `422` [`VALIDATION_FAILED`](/errors/VALIDATION_FAILED) — Validation Failed

### Example

* Api Key Authentication (APIKey):
* Bearer Authentication (bearerAuth):

```python
import revengai
from revengai.models.list_conversations_output_body import ListConversationsOutputBody
from revengai.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.reveng.ai
# See configuration.py for a list of all supported configuration parameters.
configuration = revengai.Configuration(
    host = "https://api.reveng.ai"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: APIKey
configuration.api_key['APIKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['APIKey'] = 'Bearer'

# Configure Bearer authorization: bearerAuth
configuration = revengai.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with revengai.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = revengai.InvestigationsApi(api_client)
    investigation_id = 56 # int | 
    limit = 20 # int |  (optional) (default to 20)
    offset = 0 # int |  (optional) (default to 0)

    try:
        # List the conversations of an investigation.
        api_response = api_instance.v3_list_investigation_conversations(investigation_id, limit=limit, offset=offset)
        print("The response of InvestigationsApi->v3_list_investigation_conversations:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InvestigationsApi->v3_list_investigation_conversations: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **investigation_id** | **int**|  | 
 **limit** | **int**|  | [optional] [default to 20]
 **offset** | **int**|  | [optional] [default to 0]

### Return type

[**ListConversationsOutputBody**](ListConversationsOutputBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**404** | Not Found |  -  |
**422** | Unprocessable Entity |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **v3_list_investigation_events**
> ListEventsOutputBody v3_list_investigation_events(investigation_id, after=after, limit=limit)

List an investigation's events.

Lists the events of an investigation with a seq greater than after, in ascending seq. Events about analyses you can't see are left out, so seq can have gaps. Follow next_after to page through the rest; it is absent on the last page.

**Error codes:**
- `404` [`NOT_FOUND`](/errors/NOT_FOUND) — Not Found
- `422` [`VALIDATION_FAILED`](/errors/VALIDATION_FAILED) — Validation Failed

### Example

* Api Key Authentication (APIKey):
* Bearer Authentication (bearerAuth):

```python
import revengai
from revengai.models.list_events_output_body import ListEventsOutputBody
from revengai.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.reveng.ai
# See configuration.py for a list of all supported configuration parameters.
configuration = revengai.Configuration(
    host = "https://api.reveng.ai"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: APIKey
configuration.api_key['APIKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['APIKey'] = 'Bearer'

# Configure Bearer authorization: bearerAuth
configuration = revengai.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with revengai.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = revengai.InvestigationsApi(api_client)
    investigation_id = 56 # int | 
    after = 0 # int | Return events with a seq greater than this. Pass the previous page's next_after; 0 starts at the first event. (optional) (default to 0)
    limit = 100 # int | Most events to return. (optional) (default to 100)

    try:
        # List an investigation's events.
        api_response = api_instance.v3_list_investigation_events(investigation_id, after=after, limit=limit)
        print("The response of InvestigationsApi->v3_list_investigation_events:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InvestigationsApi->v3_list_investigation_events: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **investigation_id** | **int**|  | 
 **after** | **int**| Return events with a seq greater than this. Pass the previous page&#39;s next_after; 0 starts at the first event. | [optional] [default to 0]
 **limit** | **int**| Most events to return. | [optional] [default to 100]

### Return type

[**ListEventsOutputBody**](ListEventsOutputBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**404** | Not Found |  -  |
**422** | Unprocessable Entity |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **v3_list_investigation_evidence**
> ListEvidenceOutputBody v3_list_investigation_evidence(investigation_id)

List the evidence of an investigation.

Lists every analysis and file held as evidence by the investigation, in the order they were added. Visible to anyone who can see the investigation, including analyses they could not see on their own; opening such an analysis still requires access to it. Deleted analyses are left out. Not paginated.

**Error codes:**
- `404` [`NOT_FOUND`](/errors/NOT_FOUND) — Not Found

### Example

* Api Key Authentication (APIKey):
* Bearer Authentication (bearerAuth):

```python
import revengai
from revengai.models.list_evidence_output_body import ListEvidenceOutputBody
from revengai.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.reveng.ai
# See configuration.py for a list of all supported configuration parameters.
configuration = revengai.Configuration(
    host = "https://api.reveng.ai"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: APIKey
configuration.api_key['APIKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['APIKey'] = 'Bearer'

# Configure Bearer authorization: bearerAuth
configuration = revengai.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with revengai.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = revengai.InvestigationsApi(api_client)
    investigation_id = 56 # int | 

    try:
        # List the evidence of an investigation.
        api_response = api_instance.v3_list_investigation_evidence(investigation_id)
        print("The response of InvestigationsApi->v3_list_investigation_evidence:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InvestigationsApi->v3_list_investigation_evidence: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **investigation_id** | **int**|  | 

### Return type

[**ListEvidenceOutputBody**](ListEvidenceOutputBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**404** | Not Found |  -  |
**422** | Unprocessable Entity |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **v3_list_investigation_findings**
> ListFindingsOutputBody v3_list_investigation_findings(investigation_id, finding_type=finding_type, severity=severity, limit=limit, offset=offset)

List the findings of an investigation.

Lists what the investigation has found, most severe first and then most recent first. Visible to anyone who can see the investigation. Supports filtering by finding type and severity, and pagination.

**Error codes:**
- `404` [`NOT_FOUND`](/errors/NOT_FOUND) — Not Found
- `422` [`VALIDATION_FAILED`](/errors/VALIDATION_FAILED) — Validation Failed

### Example

* Api Key Authentication (APIKey):
* Bearer Authentication (bearerAuth):

```python
import revengai
from revengai.models.list_findings_output_body import ListFindingsOutputBody
from revengai.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.reveng.ai
# See configuration.py for a list of all supported configuration parameters.
configuration = revengai.Configuration(
    host = "https://api.reveng.ai"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: APIKey
configuration.api_key['APIKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['APIKey'] = 'Bearer'

# Configure Bearer authorization: bearerAuth
configuration = revengai.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with revengai.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = revengai.InvestigationsApi(api_client)
    investigation_id = 56 # int | 
    finding_type = ['finding_type_example'] # List[str] | Only return findings of one of these types. (optional)
    severity = ['severity_example'] # List[str] | Only return findings with one of these severities. (optional)
    limit = 20 # int |  (optional) (default to 20)
    offset = 0 # int |  (optional) (default to 0)

    try:
        # List the findings of an investigation.
        api_response = api_instance.v3_list_investigation_findings(investigation_id, finding_type=finding_type, severity=severity, limit=limit, offset=offset)
        print("The response of InvestigationsApi->v3_list_investigation_findings:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InvestigationsApi->v3_list_investigation_findings: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **investigation_id** | **int**|  | 
 **finding_type** | [**List[str]**](str.md)| Only return findings of one of these types. | [optional] 
 **severity** | [**List[str]**](str.md)| Only return findings with one of these severities. | [optional] 
 **limit** | **int**|  | [optional] [default to 20]
 **offset** | **int**|  | [optional] [default to 0]

### Return type

[**ListFindingsOutputBody**](ListFindingsOutputBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**404** | Not Found |  -  |
**422** | Unprocessable Entity |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **v3_list_investigation_spend**
> ListSpendOutputBody v3_list_investigation_spend(investigation_id, limit=limit, offset=offset)

List what an investigation spent.

Lists the credits charged for the investigation's conversation turns and the agents run from it, newest first. Visible to anyone who can see the investigation. Supports pagination.

**Error codes:**
- `404` [`NOT_FOUND`](/errors/NOT_FOUND) — Not Found
- `422` [`VALIDATION_FAILED`](/errors/VALIDATION_FAILED) — Validation Failed

### Example

* Api Key Authentication (APIKey):
* Bearer Authentication (bearerAuth):

```python
import revengai
from revengai.models.list_spend_output_body import ListSpendOutputBody
from revengai.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.reveng.ai
# See configuration.py for a list of all supported configuration parameters.
configuration = revengai.Configuration(
    host = "https://api.reveng.ai"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: APIKey
configuration.api_key['APIKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['APIKey'] = 'Bearer'

# Configure Bearer authorization: bearerAuth
configuration = revengai.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with revengai.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = revengai.InvestigationsApi(api_client)
    investigation_id = 56 # int | 
    limit = 20 # int |  (optional) (default to 20)
    offset = 0 # int |  (optional) (default to 0)

    try:
        # List what an investigation spent.
        api_response = api_instance.v3_list_investigation_spend(investigation_id, limit=limit, offset=offset)
        print("The response of InvestigationsApi->v3_list_investigation_spend:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InvestigationsApi->v3_list_investigation_spend: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **investigation_id** | **int**|  | 
 **limit** | **int**|  | [optional] [default to 20]
 **offset** | **int**|  | [optional] [default to 0]

### Return type

[**ListSpendOutputBody**](ListSpendOutputBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**404** | Not Found |  -  |
**422** | Unprocessable Entity |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **v3_list_investigations**
> ListInvestigationsOutputBody v3_list_investigations(status=status, severity=severity, case_type=case_type, owner_id=owner_id, search=search, order_by=order_by, order=order, limit=limit, offset=offset)

List investigations.

Lists the investigations the caller owns or that are shared with the caller's team, most recently updated first by default. Supports filtering by status, severity, case type and owner, a name search, and pagination.

**Error codes:**
- `422` [`VALIDATION_FAILED`](/errors/VALIDATION_FAILED) — Validation Failed

### Example

* Api Key Authentication (APIKey):
* Bearer Authentication (bearerAuth):

```python
import revengai
from revengai.models.list_investigations_output_body import ListInvestigationsOutputBody
from revengai.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.reveng.ai
# See configuration.py for a list of all supported configuration parameters.
configuration = revengai.Configuration(
    host = "https://api.reveng.ai"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: APIKey
configuration.api_key['APIKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['APIKey'] = 'Bearer'

# Configure Bearer authorization: bearerAuth
configuration = revengai.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with revengai.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = revengai.InvestigationsApi(api_client)
    status = ['status_example'] # List[str] | Only return investigations in one of these statuses. (optional)
    severity = ['severity_example'] # List[str] | Only return investigations with one of these severities. (optional)
    case_type = ['case_type_example'] # List[str] | Only return investigations of one of these case types. (optional)
    owner_id = [56] # List[int] | Only return investigations owned by one of these user IDs. (optional)
    search = 'search_example' # str | Only return investigations whose name contains this text, ignoring case. (optional)
    order_by = updated # str |  (optional) (default to updated)
    order = DESC # str |  (optional) (default to DESC)
    limit = 20 # int |  (optional) (default to 20)
    offset = 0 # int |  (optional) (default to 0)

    try:
        # List investigations.
        api_response = api_instance.v3_list_investigations(status=status, severity=severity, case_type=case_type, owner_id=owner_id, search=search, order_by=order_by, order=order, limit=limit, offset=offset)
        print("The response of InvestigationsApi->v3_list_investigations:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InvestigationsApi->v3_list_investigations: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **status** | [**List[str]**](str.md)| Only return investigations in one of these statuses. | [optional] 
 **severity** | [**List[str]**](str.md)| Only return investigations with one of these severities. | [optional] 
 **case_type** | [**List[str]**](str.md)| Only return investigations of one of these case types. | [optional] 
 **owner_id** | [**List[int]**](int.md)| Only return investigations owned by one of these user IDs. | [optional] 
 **search** | **str**| Only return investigations whose name contains this text, ignoring case. | [optional] 
 **order_by** | **str**|  | [optional] [default to updated]
 **order** | **str**|  | [optional] [default to DESC]
 **limit** | **int**|  | [optional] [default to 20]
 **offset** | **int**|  | [optional] [default to 0]

### Return type

[**ListInvestigationsOutputBody**](ListInvestigationsOutputBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**422** | Unprocessable Entity |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **v3_patch_investigation**
> InvestigationBody v3_patch_investigation(investigation_id, patch_investigation_input_body)

Update an investigation.

Updates an investigation's name, case type, severity, status and/or scope. Omitted fields keep their existing values. Only the owner can update an investigation.

**Error codes:**
- `404` [`NOT_FOUND`](/errors/NOT_FOUND) — Not Found
- `403` [`ACCESS_DENIED`](/errors/ACCESS_DENIED) — Access Denied
- `422` [`VALIDATION_FAILED`](/errors/VALIDATION_FAILED) — Validation Failed

### Example

* Api Key Authentication (APIKey):
* Bearer Authentication (bearerAuth):

```python
import revengai
from revengai.models.investigation_body import InvestigationBody
from revengai.models.patch_investigation_input_body import PatchInvestigationInputBody
from revengai.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.reveng.ai
# See configuration.py for a list of all supported configuration parameters.
configuration = revengai.Configuration(
    host = "https://api.reveng.ai"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: APIKey
configuration.api_key['APIKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['APIKey'] = 'Bearer'

# Configure Bearer authorization: bearerAuth
configuration = revengai.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with revengai.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = revengai.InvestigationsApi(api_client)
    investigation_id = 56 # int | 
    patch_investigation_input_body = revengai.PatchInvestigationInputBody() # PatchInvestigationInputBody | 

    try:
        # Update an investigation.
        api_response = api_instance.v3_patch_investigation(investigation_id, patch_investigation_input_body)
        print("The response of InvestigationsApi->v3_patch_investigation:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InvestigationsApi->v3_patch_investigation: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **investigation_id** | **int**|  | 
 **patch_investigation_input_body** | [**PatchInvestigationInputBody**](PatchInvestigationInputBody.md)|  | 

### Return type

[**InvestigationBody**](InvestigationBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**422** | Unprocessable Entity |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **v3_patch_investigation_evidence**
> EvidenceBody v3_patch_investigation_evidence(investigation_id, evidence_id, patch_evidence_input_body)

Rename a piece of evidence of an investigation.

Renames evidence that holds a file, analysed or not, and returns it as the evidence list shows it. The name belongs to the evidence in this investigation: the file's analysis and the same file held elsewhere keep their names. Evidence that holds only an analysis can't be renamed. Only the owner can rename evidence.

**Error codes:**
- `404` [`NOT_FOUND`](/errors/NOT_FOUND) — Not Found
- `403` [`ACCESS_DENIED`](/errors/ACCESS_DENIED) — Access Denied
- `400` [`BAD_REQUEST`](/errors/BAD_REQUEST) — Bad Request
- `422` [`VALIDATION_FAILED`](/errors/VALIDATION_FAILED) — Validation Failed

### Example

* Api Key Authentication (APIKey):
* Bearer Authentication (bearerAuth):

```python
import revengai
from revengai.models.evidence_body import EvidenceBody
from revengai.models.patch_evidence_input_body import PatchEvidenceInputBody
from revengai.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.reveng.ai
# See configuration.py for a list of all supported configuration parameters.
configuration = revengai.Configuration(
    host = "https://api.reveng.ai"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: APIKey
configuration.api_key['APIKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['APIKey'] = 'Bearer'

# Configure Bearer authorization: bearerAuth
configuration = revengai.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with revengai.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = revengai.InvestigationsApi(api_client)
    investigation_id = 56 # int | 
    evidence_id = 56 # int | 
    patch_evidence_input_body = revengai.PatchEvidenceInputBody() # PatchEvidenceInputBody | 

    try:
        # Rename a piece of evidence of an investigation.
        api_response = api_instance.v3_patch_investigation_evidence(investigation_id, evidence_id, patch_evidence_input_body)
        print("The response of InvestigationsApi->v3_patch_investigation_evidence:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InvestigationsApi->v3_patch_investigation_evidence: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **investigation_id** | **int**|  | 
 **evidence_id** | **int**|  | 
 **patch_evidence_input_body** | [**PatchEvidenceInputBody**](PatchEvidenceInputBody.md)|  | 

### Return type

[**EvidenceBody**](EvidenceBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad Request |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**422** | Unprocessable Entity |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **v3_queue_investigation_export**
> OperationInvestigationExportMetadataInvestigationExportResult v3_queue_investigation_export(investigation_id)

Start exporting an investigation.

Starts preparing the investigation's export in the background and returns the operation to poll for it. The export is one zip protected with the password `infected`. It holds the evidence you can download, a PDF report for each analysis when your plan includes PDF reports, a transcript of each of the investigation's chats and a summary of them. Poll `GET /v3/{name}` with the returned operation's `name` until `done` is true, then download the zip from `GET /v3/investigations/{investigation_id}/export/{task_id}`. Starting again while your export of the investigation is still being prepared returns the same operation.

**Error codes:**
- `404` [`NOT_FOUND`](/errors/NOT_FOUND) — Not Found

### Example

* Api Key Authentication (APIKey):
* Bearer Authentication (bearerAuth):

```python
import revengai
from revengai.models.operation_investigation_export_metadata_investigation_export_result import OperationInvestigationExportMetadataInvestigationExportResult
from revengai.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.reveng.ai
# See configuration.py for a list of all supported configuration parameters.
configuration = revengai.Configuration(
    host = "https://api.reveng.ai"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: APIKey
configuration.api_key['APIKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['APIKey'] = 'Bearer'

# Configure Bearer authorization: bearerAuth
configuration = revengai.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with revengai.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = revengai.InvestigationsApi(api_client)
    investigation_id = 56 # int | 

    try:
        # Start exporting an investigation.
        api_response = api_instance.v3_queue_investigation_export(investigation_id)
        print("The response of InvestigationsApi->v3_queue_investigation_export:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InvestigationsApi->v3_queue_investigation_export: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **investigation_id** | **int**|  | 

### Return type

[**OperationInvestigationExportMetadataInvestigationExportResult**](OperationInvestigationExportMetadataInvestigationExportResult.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Accepted |  -  |
**404** | Not Found |  -  |
**422** | Unprocessable Entity |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **v3_set_investigation_budget**
> BudgetBody v3_set_investigation_budget(investigation_id, set_budget_input_body)

Set the budget of an investigation.

Sets the most credits the investigation may spend on its conversations and the agents run from it, or removes the limit with null. Once the budget is spent, no new message or agent run is started from the investigation; work already under way finishes, so spend can go a little past the budget. Only the owner can set the budget.

**Error codes:**
- `404` [`NOT_FOUND`](/errors/NOT_FOUND) — Not Found
- `403` [`ACCESS_DENIED`](/errors/ACCESS_DENIED) — Access Denied
- `422` [`VALIDATION_FAILED`](/errors/VALIDATION_FAILED) — Validation Failed

### Example

* Api Key Authentication (APIKey):
* Bearer Authentication (bearerAuth):

```python
import revengai
from revengai.models.budget_body import BudgetBody
from revengai.models.set_budget_input_body import SetBudgetInputBody
from revengai.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.reveng.ai
# See configuration.py for a list of all supported configuration parameters.
configuration = revengai.Configuration(
    host = "https://api.reveng.ai"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: APIKey
configuration.api_key['APIKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['APIKey'] = 'Bearer'

# Configure Bearer authorization: bearerAuth
configuration = revengai.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with revengai.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = revengai.InvestigationsApi(api_client)
    investigation_id = 56 # int | 
    set_budget_input_body = revengai.SetBudgetInputBody() # SetBudgetInputBody | 

    try:
        # Set the budget of an investigation.
        api_response = api_instance.v3_set_investigation_budget(investigation_id, set_budget_input_body)
        print("The response of InvestigationsApi->v3_set_investigation_budget:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InvestigationsApi->v3_set_investigation_budget: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **investigation_id** | **int**|  | 
 **set_budget_input_body** | [**SetBudgetInputBody**](SetBudgetInputBody.md)|  | 

### Return type

[**BudgetBody**](BudgetBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**422** | Unprocessable Entity |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **v3_upload_investigation_evidence**
> EvidenceBody v3_upload_investigation_evidence(investigation_id, file)

Upload a file as evidence of an investigation.

Adds one file of any type, up to 4 GiB, to the investigation as evidence named after the uploaded filename. The response gives the file's SHA-256 and media type. The same content can be added again, each time as new evidence. An archive with `can_extract` set starts extracting straight away, as with POST /v3/investigations/{investigation_id}/evidence/{evidence_id}/extract, and is returned with `extraction_status` EXTRACTING, or FAILED if its extraction could not start. Only the owner can upload evidence.

**Error codes:**
- `404` [`NOT_FOUND`](/errors/NOT_FOUND) — Not Found
- `403` [`ACCESS_DENIED`](/errors/ACCESS_DENIED) — Access Denied
- `400` [`BAD_REQUEST`](/errors/BAD_REQUEST) — Bad Request
- `413` [`REQUEST_ENTITY_TOO_LARGE`](/errors/REQUEST_ENTITY_TOO_LARGE) — Request Entity Too Large
- `422` [`VALIDATION_FAILED`](/errors/VALIDATION_FAILED) — Validation Failed

### Example

* Api Key Authentication (APIKey):
* Bearer Authentication (bearerAuth):

```python
import revengai
from revengai.models.evidence_body import EvidenceBody
from revengai.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.reveng.ai
# See configuration.py for a list of all supported configuration parameters.
configuration = revengai.Configuration(
    host = "https://api.reveng.ai"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: APIKey
configuration.api_key['APIKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['APIKey'] = 'Bearer'

# Configure Bearer authorization: bearerAuth
configuration = revengai.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with revengai.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = revengai.InvestigationsApi(api_client)
    investigation_id = 56 # int | 
    file = None # bytearray | The file's raw bytes. Its filename becomes the evidence's name.

    try:
        # Upload a file as evidence of an investigation.
        api_response = api_instance.v3_upload_investigation_evidence(investigation_id, file)
        print("The response of InvestigationsApi->v3_upload_investigation_evidence:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InvestigationsApi->v3_upload_investigation_evidence: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **investigation_id** | **int**|  | 
 **file** | **bytearray**| The file&#39;s raw bytes. Its filename becomes the evidence&#39;s name. | 

### Return type

[**EvidenceBody**](EvidenceBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Created |  -  |
**400** | Bad Request |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**413** | Request Entity Too Large |  -  |
**422** | Unprocessable Entity |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **v3_websocket**
> v3_websocket(ws_client_message=ws_client_message)

Open the WebSocket.

Opens the caller's WebSocket. This operation only documents the frames: the endpoint is a WebSocket upgrade, so the request body is the set of frames a client sends and the 101 response the set of frames the server sends about investigation subscriptions.

On connect the server sends `{"type":"auth_success"}`, then forwards the caller's notifications as they happen (`uuid`, `timestamp`, `event`, `data`). Neither is part of the documented unions.

`subscribe` sends every event of the investigation after `after_seq` in ascending seq, then `subscribed`, then each new event once as it happens. A connection holds at most 10 subscriptions. On reconnect, subscribe again with the last seq received.

### Example

* Api Key Authentication (APIKey):
* Bearer Authentication (bearerAuth):

```python
import revengai
from revengai.models.ws_client_message import WSClientMessage
from revengai.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.reveng.ai
# See configuration.py for a list of all supported configuration parameters.
configuration = revengai.Configuration(
    host = "https://api.reveng.ai"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: APIKey
configuration.api_key['APIKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['APIKey'] = 'Bearer'

# Configure Bearer authorization: bearerAuth
configuration = revengai.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with revengai.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = revengai.InvestigationsApi(api_client)
    ws_client_message = revengai.WSClientMessage() # WSClientMessage |  (optional)

    try:
        # Open the WebSocket.
        api_instance.v3_websocket(ws_client_message=ws_client_message)
    except Exception as e:
        print("Exception when calling InvestigationsApi->v3_websocket: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ws_client_message** | [**WSClientMessage**](WSClientMessage.md)|  | [optional] 

### Return type

void (empty response body)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**101** | Switching Protocols |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

