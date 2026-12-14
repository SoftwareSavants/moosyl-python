# PostOutboundPaymentRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**amount** | [**PostOutboundPaymentRequestAmount**](PostOutboundPaymentRequestAmount.md) |  | 
**fee_mode** | **str** |  | [optional] 
**method** | **str** |  | 
**wallet_provider** | **str** |  | [optional] 
**phone_number** | **str** | Required for wallet transfers: the recipient&#39;s 8-digit number. | [optional] 
**bank_name** | **str** | Required for bank transfers: one of Moosyl&#39;s supported banks. | [optional] 
**iban** | **str** | Required for bank transfers: a Mauritanian IBAN (MR…). | [optional] 
**recipient_name** | **str** | Required for bank transfers: the account holder. | [optional] 
**reference** | **str** | Your own reference, e.g. an order or payroll ID. | [optional] 
**description** | **str** |  | [optional] 
**metadata** | **object** |  | [optional] 

## Example

```python
from moosyl.models.post_outbound_payment_request import PostOutboundPaymentRequest

# TODO update the JSON string below
json = "{}"
# create an instance of PostOutboundPaymentRequest from a JSON string
post_outbound_payment_request_instance = PostOutboundPaymentRequest.from_json(json)
# print the JSON string representation of the object
print(PostOutboundPaymentRequest.to_json())

# convert the object into a dict
post_outbound_payment_request_dict = post_outbound_payment_request_instance.to_dict()
# create an instance of PostOutboundPaymentRequest from a dict
post_outbound_payment_request_from_dict = PostOutboundPaymentRequest.from_dict(post_outbound_payment_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


