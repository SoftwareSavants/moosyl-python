# GetBalance200ResponseDataOutboundLimits


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**min_amount** | **float** |  | 
**max_amount** | **float** |  | 
**daily_cap** | **float** |  | 

## Example

```python
from moosyl.models.get_balance200_response_data_outbound_limits import GetBalance200ResponseDataOutboundLimits

# TODO update the JSON string below
json = "{}"
# create an instance of GetBalance200ResponseDataOutboundLimits from a JSON string
get_balance200_response_data_outbound_limits_instance = GetBalance200ResponseDataOutboundLimits.from_json(json)
# print the JSON string representation of the object
print(GetBalance200ResponseDataOutboundLimits.to_json())

# convert the object into a dict
get_balance200_response_data_outbound_limits_dict = get_balance200_response_data_outbound_limits_instance.to_dict()
# create an instance of GetBalance200ResponseDataOutboundLimits from a dict
get_balance200_response_data_outbound_limits_from_dict = GetBalance200ResponseDataOutboundLimits.from_dict(get_balance200_response_data_outbound_limits_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


