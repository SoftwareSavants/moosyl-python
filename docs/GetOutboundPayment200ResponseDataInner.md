# GetOutboundPayment200ResponseDataInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**environment_id** | **str** |  | 
**amount** | **float** | What the recipient receives, in MRU. | 
**fee** | **float** | The fee, in MRU. amount + fee is what left your balance, whichever feeMode was used. | 
**fee_rate** | **float** |  | 
**method** | **str** |  | 
**wallet_provider** | **str** |  | 
**phone_number** | **str** |  | 
**bank_name** | **str** |  | 
**iban** | **str** |  | 
**recipient_name** | **str** |  | 
**reference** | **str** |  | 
**description** | **str** |  | 
**metadata** | **object** |  | 
**idempotency_key** | **str** |  | 
**status** | **str** |  | 
**provider_reference** | **str** |  | 
**failure_reason** | **str** |  | 
**sent_at** | [**GetOutboundPayment200ResponseDataInnerSentAt**](GetOutboundPayment200ResponseDataInnerSentAt.md) |  | 
**failed_at** | [**GetOutboundPayment200ResponseDataInnerSentAt**](GetOutboundPayment200ResponseDataInnerSentAt.md) |  | 
**cancelled_at** | [**GetOutboundPayment200ResponseDataInnerSentAt**](GetOutboundPayment200ResponseDataInnerSentAt.md) |  | 
**created_at** | [**GetOutboundPayment200ResponseDataInnerCreatedAt**](GetOutboundPayment200ResponseDataInnerCreatedAt.md) |  | 
**updated_at** | [**GetOutboundPayment200ResponseDataInnerCreatedAt**](GetOutboundPayment200ResponseDataInnerCreatedAt.md) |  | 

## Example

```python
from moosyl.models.get_outbound_payment200_response_data_inner import GetOutboundPayment200ResponseDataInner

# TODO update the JSON string below
json = "{}"
# create an instance of GetOutboundPayment200ResponseDataInner from a JSON string
get_outbound_payment200_response_data_inner_instance = GetOutboundPayment200ResponseDataInner.from_json(json)
# print the JSON string representation of the object
print(GetOutboundPayment200ResponseDataInner.to_json())

# convert the object into a dict
get_outbound_payment200_response_data_inner_dict = get_outbound_payment200_response_data_inner_instance.to_dict()
# create an instance of GetOutboundPayment200ResponseDataInner from a dict
get_outbound_payment200_response_data_inner_from_dict = GetOutboundPayment200ResponseDataInner.from_dict(get_outbound_payment200_response_data_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


