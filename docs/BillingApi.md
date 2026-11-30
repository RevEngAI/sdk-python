# revengai.BillingApi

All URIs are relative to *https://api.reveng.ai*

Method | HTTP request | Description
------------- | ------------- | -------------
[**v3_get_credit_estimates**](BillingApi.md#v3_get_credit_estimates) | **GET** /v3/credit-estimates | Get credit estimates.
[**v3_list_user_credit_transactions**](BillingApi.md#v3_list_user_credit_transactions) | **GET** /v3/users/{user_id}/credit-transactions | List a user&#39;s credit transactions


# **v3_get_credit_estimates**
> GetCreditEstimatesOutputBody v3_get_credit_estimates()

Get credit estimates.

Returns the table for estimating, before a binary is analysed, the credits creating an analysis of it will use. Find the size bucket the binary's size in bytes falls in; each requested operation, plus `binary-analysis`, is estimated to cost `base_credits + credits_per_function × functions`. The estimate is calibrated to come in at or above most real runs, but it is not a quote: what is charged depends on the binary.

### Example

* Api Key Authentication (APIKey):
* Bearer Authentication (bearerAuth):

```python
import revengai
from revengai.models.get_credit_estimates_output_body import GetCreditEstimatesOutputBody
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
    api_instance = revengai.BillingApi(api_client)

    try:
        # Get credit estimates.
        api_response = api_instance.v3_get_credit_estimates()
        print("The response of BillingApi->v3_get_credit_estimates:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BillingApi->v3_get_credit_estimates: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**GetCreditEstimatesOutputBody**](GetCreditEstimatesOutputBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **v3_list_user_credit_transactions**
> ListUserCreditTransactionsOutputBody v3_list_user_credit_transactions(user_id, page_size=page_size, next_page_token=next_page_token, analysis_id=analysis_id, without_analysis=without_analysis, direction=direction, kind=kind, refund_status=refund_status, var_from=var_from, to=to)

List a user's credit transactions

Returns every movement of the user's credits, newest first: charges, refunds of charges, and balance sets such as sign-up grants, subscription payments, monthly resets and admin adjustments. Amounts and balances are in units; 1000 units are 1 credit. Only the user themself, or a superadmin, may call it.

**Error codes:**
- `403` [`ACCESS_DENIED`](/errors/ACCESS_DENIED) — Access Denied
- `400` [`BAD_REQUEST`](/errors/BAD_REQUEST) — Bad Request

### Example

* Api Key Authentication (APIKey):
* Bearer Authentication (bearerAuth):

```python
import revengai
from revengai.models.list_user_credit_transactions_output_body import ListUserCreditTransactionsOutputBody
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
    api_instance = revengai.BillingApi(api_client)
    user_id = 56 # int | User whose credit history to list
    page_size = 100 # int | Maximum number of entries in the page (optional) (default to 100)
    next_page_token = 'next_page_token_example' # str | Opaque cursor from a previous response's next_page_token. Send the same filters with it (optional)
    analysis_id = 56 # int | Only entries for this analysis. Cannot be combined with without_analysis (optional)
    without_analysis = True # bool | Only entries with no analysis: user-level charges, their refunds, and balance sets. Cannot be combined with analysis_id (optional)
    direction = ['direction_example'] # List[str] | Only entries in one of these directions. Leave empty for all (optional)
    kind = ['kind_example'] # List[str] | Only entries of one of these kinds. A refund has the kind of the charge it refunds. Leave empty for all (optional)
    refund_status = any # str | refunded keeps only refunded charges and their refunds; not_refunded drops them (optional) (default to any)
    var_from = '2013-10-20T19:20:30+01:00' # datetime | Only entries at or after this time, in RFC 3339 (optional)
    to = '2013-10-20T19:20:30+01:00' # datetime | Only entries before this time, in RFC 3339. Must be after from (optional)

    try:
        # List a user's credit transactions
        api_response = api_instance.v3_list_user_credit_transactions(user_id, page_size=page_size, next_page_token=next_page_token, analysis_id=analysis_id, without_analysis=without_analysis, direction=direction, kind=kind, refund_status=refund_status, var_from=var_from, to=to)
        print("The response of BillingApi->v3_list_user_credit_transactions:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BillingApi->v3_list_user_credit_transactions: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **user_id** | **int**| User whose credit history to list | 
 **page_size** | **int**| Maximum number of entries in the page | [optional] [default to 100]
 **next_page_token** | **str**| Opaque cursor from a previous response&#39;s next_page_token. Send the same filters with it | [optional] 
 **analysis_id** | **int**| Only entries for this analysis. Cannot be combined with without_analysis | [optional] 
 **without_analysis** | **bool**| Only entries with no analysis: user-level charges, their refunds, and balance sets. Cannot be combined with analysis_id | [optional] 
 **direction** | [**List[str]**](str.md)| Only entries in one of these directions. Leave empty for all | [optional] 
 **kind** | [**List[str]**](str.md)| Only entries of one of these kinds. A refund has the kind of the charge it refunds. Leave empty for all | [optional] 
 **refund_status** | **str**| refunded keeps only refunded charges and their refunds; not_refunded drops them | [optional] [default to any]
 **var_from** | **datetime**| Only entries at or after this time, in RFC 3339 | [optional] 
 **to** | **datetime**| Only entries before this time, in RFC 3339. Must be after from | [optional] 

### Return type

[**ListUserCreditTransactionsOutputBody**](ListUserCreditTransactionsOutputBody.md)

### Authorization

[APIKey](../README.md#APIKey), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad Request |  -  |
**403** | Forbidden |  -  |
**422** | Unprocessable Entity |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

