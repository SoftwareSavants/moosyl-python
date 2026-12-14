# PostOutboundPayment200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**GetOutboundPayment200ResponseDataInner**](GetOutboundPayment200ResponseDataInner.md) |  | 

## Example

```python
from moosyl.models.post_outbound_payment200_response import PostOutboundPayment200Response

# TODO update the JSON string below
json = "{}"
# create an instance of PostOutboundPayment200Response from a JSON string
post_outbound_payment200_response_instance = PostOutboundPayment200Response.from_json(json)
# print the JSON string representation of the object
print(PostOutboundPayment200Response.to_json())

# convert the object into a dict
post_outbound_payment200_response_dict = post_outbound_payment200_response_instance.to_dict()
# create an instance of PostOutboundPayment200Response from a dict
post_outbound_payment200_response_from_dict = PostOutboundPayment200Response.from_dict(post_outbound_payment200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


