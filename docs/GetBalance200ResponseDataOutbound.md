# GetBalance200ResponseDataOutbound


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**enabled** | **bool** |  | 
**fee_rate** | **float** |  | 
**min_fee** | **float** |  | 
**limits** | [**GetBalance200ResponseDataOutboundLimits**](GetBalance200ResponseDataOutboundLimits.md) |  | 
**daily_remaining** | **float** | What&#39;s left of today&#39;s limit (UTC), or null in sandbox. | 

## Example

```python
from moosyl.models.get_balance200_response_data_outbound import GetBalance200ResponseDataOutbound

# TODO update the JSON string below
json = "{}"
# create an instance of GetBalance200ResponseDataOutbound from a JSON string
get_balance200_response_data_outbound_instance = GetBalance200ResponseDataOutbound.from_json(json)
# print the JSON string representation of the object
print(GetBalance200ResponseDataOutbound.to_json())

# convert the object into a dict
get_balance200_response_data_outbound_dict = get_balance200_response_data_outbound_instance.to_dict()
# create an instance of GetBalance200ResponseDataOutbound from a dict
get_balance200_response_data_outbound_from_dict = GetBalance200ResponseDataOutbound.from_dict(get_balance200_response_data_outbound_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


