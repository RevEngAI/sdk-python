# revengai.FunctionGroupsApi

All URIs are relative to *https://api.reveng.ai*

Method | HTTP request | Description
------------- | ------------- | -------------
[**v3_add_function_group_functions**](FunctionGroupsApi.md#v3_add_function_group_functions) | **POST** /v3/function-groups/{function_group_id}/functions | Add functions to a function group.
[**v3_create_function_group**](FunctionGroupsApi.md#v3_create_function_group) | **POST** /v3/function-groups | Create a function group.
[**v3_delete_function_group**](FunctionGroupsApi.md#v3_delete_function_group) | **DELETE** /v3/function-groups/{function_group_id} | Delete a function group.
[**v3_get_function_group**](FunctionGroupsApi.md#v3_get_function_group) | **GET** /v3/function-groups/{function_group_id} | Get a function group.
[**v3_list_function_groups**](FunctionGroupsApi.md#v3_list_function_groups) | **GET** /v3/function-groups | List function groups.
[**v3_remove_function_group_functions**](FunctionGroupsApi.md#v3_remove_function_group_functions) | **DELETE** /v3/function-groups/{function_group_id}/functions | Remove functions from a function group.


# **v3_add_function_group_functions**
> v3_add_function_group_functions(function_group_id, function_group_functions_input_body)

Add functions to a function group.

Adds functions to one of the caller's function groups. Functions already in the group are ignored. If any function does not exist or the caller cannot read it, nothing is added.

**Error codes:**
- `404` [`NOT_FOUND`](/errors/NOT_FOUND) — Not Found
- `422` [`VALIDATION_FAILED`](/errors/VALIDATION_FAILED) — Validation Failed

### Example

* Api Key Authentication (APIKey):
* Bearer Authentication (bearerAuth):

```python
import revengai
from revengai.models.function_group_functions_input_body import FunctionGroupFunctionsInputBody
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
    api_instance = revengai.FunctionGroupsApi(api_client)
    function_group_id = 56 # int | 
    function_group_functions_input_body = revengai.FunctionGroupFunctionsInputBody() # FunctionGroupFunctionsInputBody | 

    try:
        # Add functions to a function group.
        api_instance.v3_add_function_group_functions(function_group_id, function_group_functions_input_body)
    except Exception as e:
        print("Exception when calling FunctionGroupsApi->v3_add_function_group_functions: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **function_group_id** | **int**|  | 
 **function_group_functions_input_body** | [**FunctionGroupFunctionsInputBody**](FunctionGroupFunctionsInputBody.md)|  | 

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
**204** | No Content |  -  |
**404** | Not Found |  -  |
**422** | Unprocessable Entity |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **v3_create_function_group**
> FunctionGroupBody v3_create_function_group(create_function_group_input_body)

Create a function group.

Creates an empty function group owned by the caller. Only the owner can read, change or delete it.

**Error codes:**
- `422` [`VALIDATION_FAILED`](/errors/VALIDATION_FAILED) — Validation Failed

### Example

* Api Key Authentication (APIKey):
* Bearer Authentication (bearerAuth):

```python
import revengai
from revengai.models.create_function_group_input_body import CreateFunctionGroupInputBody
from revengai.models.function_group_body import FunctionGroupBody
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
    api_instance = revengai.FunctionGroupsApi(api_client)
    create_function_group_input_body = revengai.CreateFunctionGroupInputBody() # CreateFunctionGroupInputBody | 

    try:
        # Create a function group.
        api_response = api_instance.v3_create_function_group(create_function_group_input_body)
        print("The response of FunctionGroupsApi->v3_create_function_group:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FunctionGroupsApi->v3_create_function_group: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_function_group_input_body** | [**CreateFunctionGroupInputBody**](CreateFunctionGroupInputBody.md)|  | 

### Return type

[**FunctionGroupBody**](FunctionGroupBody.md)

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

# **v3_delete_function_group**
> v3_delete_function_group(function_group_id)

Delete a function group.

Deletes one of the caller's function groups and its memberships. The functions themselves are not deleted.

**Error codes:**
- `404` [`NOT_FOUND`](/errors/NOT_FOUND) — Not Found
- `422` [`VALIDATION_FAILED`](/errors/VALIDATION_FAILED) — Validation Failed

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
    api_instance = revengai.FunctionGroupsApi(api_client)
    function_group_id = 56 # int | 

    try:
        # Delete a function group.
        api_instance.v3_delete_function_group(function_group_id)
    except Exception as e:
        print("Exception when calling FunctionGroupsApi->v3_delete_function_group: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **function_group_id** | **int**|  | 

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
**404** | Not Found |  -  |
**422** | Unprocessable Entity |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **v3_get_function_group**
> GetFunctionGroupOutputBody v3_get_function_group(function_group_id, page=page, page_size=page_size)

Get a function group.

Gets one of the caller's function groups with a page of its members, each with when it was added.

**Error codes:**
- `404` [`NOT_FOUND`](/errors/NOT_FOUND) — Not Found
- `422` [`VALIDATION_FAILED`](/errors/VALIDATION_FAILED) — Validation Failed

### Example

* Api Key Authentication (APIKey):
* Bearer Authentication (bearerAuth):

```python
import revengai
from revengai.models.get_function_group_output_body import GetFunctionGroupOutputBody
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
    api_instance = revengai.FunctionGroupsApi(api_client)
    function_group_id = 56 # int | 
    page = 1 # int | Page number of members (1-indexed). (optional) (default to 1)
    page_size = 100 # int | Number of members per page. (optional) (default to 100)

    try:
        # Get a function group.
        api_response = api_instance.v3_get_function_group(function_group_id, page=page, page_size=page_size)
        print("The response of FunctionGroupsApi->v3_get_function_group:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FunctionGroupsApi->v3_get_function_group: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **function_group_id** | **int**|  | 
 **page** | **int**| Page number of members (1-indexed). | [optional] [default to 1]
 **page_size** | **int**| Number of members per page. | [optional] [default to 100]

### Return type

[**GetFunctionGroupOutputBody**](GetFunctionGroupOutputBody.md)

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

# **v3_list_function_groups**
> ListFunctionGroupsOutputBody v3_list_function_groups(page=page, page_size=page_size)

List function groups.

Lists the caller's function groups, paged.

**Error codes:**
- `422` [`VALIDATION_FAILED`](/errors/VALIDATION_FAILED) — Validation Failed

### Example

* Api Key Authentication (APIKey):
* Bearer Authentication (bearerAuth):

```python
import revengai
from revengai.models.list_function_groups_output_body import ListFunctionGroupsOutputBody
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
    api_instance = revengai.FunctionGroupsApi(api_client)
    page = 1 # int | Page number (1-indexed). (optional) (default to 1)
    page_size = 20 # int |  (optional) (default to 20)

    try:
        # List function groups.
        api_response = api_instance.v3_list_function_groups(page=page, page_size=page_size)
        print("The response of FunctionGroupsApi->v3_list_function_groups:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FunctionGroupsApi->v3_list_function_groups: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **int**| Page number (1-indexed). | [optional] [default to 1]
 **page_size** | **int**|  | [optional] [default to 20]

### Return type

[**ListFunctionGroupsOutputBody**](ListFunctionGroupsOutputBody.md)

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

# **v3_remove_function_group_functions**
> v3_remove_function_group_functions(function_group_id, function_group_functions_input_body)

Remove functions from a function group.

Removes functions from one of the caller's function groups. Functions not in the group are ignored.

**Error codes:**
- `404` [`NOT_FOUND`](/errors/NOT_FOUND) — Not Found
- `422` [`VALIDATION_FAILED`](/errors/VALIDATION_FAILED) — Validation Failed

### Example

* Api Key Authentication (APIKey):
* Bearer Authentication (bearerAuth):

```python
import revengai
from revengai.models.function_group_functions_input_body import FunctionGroupFunctionsInputBody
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
    api_instance = revengai.FunctionGroupsApi(api_client)
    function_group_id = 56 # int | 
    function_group_functions_input_body = revengai.FunctionGroupFunctionsInputBody() # FunctionGroupFunctionsInputBody | 

    try:
        # Remove functions from a function group.
        api_instance.v3_remove_function_group_functions(function_group_id, function_group_functions_input_body)
    except Exception as e:
        print("Exception when calling FunctionGroupsApi->v3_remove_function_group_functions: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **function_group_id** | **int**|  | 
 **function_group_functions_input_body** | [**FunctionGroupFunctionsInputBody**](FunctionGroupFunctionsInputBody.md)|  | 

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
**204** | No Content |  -  |
**404** | Not Found |  -  |
**422** | Unprocessable Entity |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

