# GetOutboundPayment200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[GetOutboundPayment200ResponseDataInner]**](GetOutboundPayment200ResponseDataInner.md) |  | 
**total** | **float** |  | 
**page** | **float** |  | 
**page_size** | **float** |  | 

## Example

```python
from moosyl.models.get_outbound_payment200_response import GetOutboundPayment200Response

# TODO update the JSON string below
json = "{}"
# create an instance of GetOutboundPayment200Response from a JSON string
get_outbound_payment200_response_instance = GetOutboundPayment200Response.from_json(json)
# print the JSON string representation of the object
print(GetOutboundPayment200Response.to_json())

# convert the object into a dict
get_outbound_payment200_response_dict = get_outbound_payment200_response_instance.to_dict()
# create an instance of GetOutboundPayment200Response from a dict
get_outbound_payment200_response_from_dict = GetOutboundPayment200Response.from_dict(get_outbound_payment200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


