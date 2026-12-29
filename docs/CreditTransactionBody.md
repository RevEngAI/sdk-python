# CreditTransactionBody


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**agent_type** | **str** | The agent an agent-run charge paid for, such as TRIAGE or SECRETS. Null for other kinds, and once the analysed binary has been purged | 
**amount** | **int** | Units charged or refunded (1000 units &#x3D; 1 credit). Null for a set | 
**analysis_deleted** | **bool** | True when the analysis the charge paid for has been deleted, whether or not it has been purged yet | 
**analysis_id** | **int** | Analysis the charge paid for. Null for user-level charges and sets | 
**analysis_name** | **str** | Name of the analysed binary. Still returned for a deleted analysis until it is purged; null when there is no analysis or it has been purged | 
**balance_after** | **int** | Units after a set. Null for charges and refunds | 
**balance_before** | **int** | Units before a set. Null for charges, refunds and a set with no earlier balance | 
**balance_change** | **int** | balance_after minus balance_before. Null unless both are set | 
**direction** | **str** | charge takes credits, refund gives a charge&#39;s credits back, set replaces the balance | 
**kind** | **str** | What the entry was for. A refund has the kind of the charge it refunds | 
**occurred_at** | **datetime** | When the entry happened | 
**refunded** | **bool** | True when the charge has been refunded | 
**refunded_at** | **datetime** | When the charge was refunded. Null unless refunded | 
**transaction_id** | **int** | Ledger entry ID. A refund carries the ID of the charge it refunds | 

## Example

```python
from revengai.models.credit_transaction_body import CreditTransactionBody

# TODO update the JSON string below
json = "{}"
# create an instance of CreditTransactionBody from a JSON string
credit_transaction_body_instance = CreditTransactionBody.from_json(json)
# print the JSON string representation of the object
print(CreditTransactionBody.to_json())

# convert the object into a dict
credit_transaction_body_dict = credit_transaction_body_instance.to_dict()
# create an instance of CreditTransactionBody from a dict
credit_transaction_body_from_dict = CreditTransactionBody.from_dict(credit_transaction_body_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


