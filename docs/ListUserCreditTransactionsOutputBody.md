# ListUserCreditTransactionsOutputBody


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**next_page_token** | **str** | Opaque cursor to fetch the next page; empty on the last page | [optional] 
**results** | [**List[CreditTransactionBody]**](CreditTransactionBody.md) | The page of entries, newest first | 

## Example

```python
from revengai.models.list_user_credit_transactions_output_body import ListUserCreditTransactionsOutputBody

# TODO update the JSON string below
json = "{}"
# create an instance of ListUserCreditTransactionsOutputBody from a JSON string
list_user_credit_transactions_output_body_instance = ListUserCreditTransactionsOutputBody.from_json(json)
# print the JSON string representation of the object
print(ListUserCreditTransactionsOutputBody.to_json())

# convert the object into a dict
list_user_credit_transactions_output_body_dict = list_user_credit_transactions_output_body_instance.to_dict()
# create an instance of ListUserCreditTransactionsOutputBody from a dict
list_user_credit_transactions_output_body_from_dict = ListUserCreditTransactionsOutputBody.from_dict(list_user_credit_transactions_output_body_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


