# PostOutboundPaymentRequestAmount

In whole MRU. With feeMode \"on_top\" (the default) it's what the recipient receives, between 100 and 500000, and the fee is added on top. With \"included\" it's the total taken from your balance, and the recipient receives it minus the fee.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------

## Example

```python
from moosyl.models.post_outbound_payment_request_amount import PostOutboundPaymentRequestAmount

# TODO update the JSON string below
json = "{}"
# create an instance of PostOutboundPaymentRequestAmount from a JSON string
post_outbound_payment_request_amount_instance = PostOutboundPaymentRequestAmount.from_json(json)
# print the JSON string representation of the object
print(PostOutboundPaymentRequestAmount.to_json())

# convert the object into a dict
post_outbound_payment_request_amount_dict = post_outbound_payment_request_amount_instance.to_dict()
# create an instance of PostOutboundPaymentRequestAmount from a dict
post_outbound_payment_request_amount_from_dict = PostOutboundPaymentRequestAmount.from_dict(post_outbound_payment_request_amount_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


