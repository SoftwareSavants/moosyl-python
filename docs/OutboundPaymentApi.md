# moosyl.OutboundPaymentApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_balance**](OutboundPaymentApi.md#get_balance) | **GET** /balance | Get balance
[**get_outbound_payment**](OutboundPaymentApi.md#get_outbound_payment) | **GET** /outbound-payment | List outbound payments
[**get_outbound_payment_by_id**](OutboundPaymentApi.md#get_outbound_payment_by_id) | **GET** /outbound-payment/{id} | Get outbound payment
[**post_outbound_payment**](OutboundPaymentApi.md#post_outbound_payment) | **POST** /outbound-payment | Create outbound payment
[**post_outbound_payment_by_id_cancel**](OutboundPaymentApi.md#post_outbound_payment_by_id_cancel) | **POST** /outbound-payment/{id}/cancel | Cancel outbound payment


# **get_balance**
> GetBalance200Response get_balance()

Get balance

Your environment's balance and what outbound payments can spend. Requires secret API key.

### Example

* Api Key Authentication (ApiKey):

```python
import moosyl
from moosyl.models.get_balance200_response import GetBalance200Response
from moosyl.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = moosyl.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: ApiKey
configuration.api_key['ApiKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['ApiKey'] = 'Bearer'

# Enter a context with an instance of the API client
with moosyl.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = moosyl.OutboundPaymentApi(api_client)

    try:
        # Get balance
        api_response = api_instance.get_balance()
        print("The response of OutboundPaymentApi->get_balance:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OutboundPaymentApi->get_balance: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**GetBalance200Response**](GetBalance200Response.md)

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Response for status 200 |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_outbound_payment**
> GetOutboundPayment200Response get_outbound_payment(page=page, page_size=page_size, status=status)

List outbound payments

Newest first. Requires secret API key.

### Example

* Api Key Authentication (ApiKey):

```python
import moosyl
from moosyl.models.get_outbound_payment200_response import GetOutboundPayment200Response
from moosyl.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = moosyl.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: ApiKey
configuration.api_key['ApiKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['ApiKey'] = 'Bearer'

# Enter a context with an instance of the API client
with moosyl.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = moosyl.OutboundPaymentApi(api_client)
    page = moosyl.GetProductsPageParameter() # GetProductsPageParameter |  (optional)
    page_size = moosyl.GetProductsPageParameter() # GetProductsPageParameter |  (optional)
    status = 'status_example' # str |  (optional)

    try:
        # List outbound payments
        api_response = api_instance.get_outbound_payment(page=page, page_size=page_size, status=status)
        print("The response of OutboundPaymentApi->get_outbound_payment:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OutboundPaymentApi->get_outbound_payment: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | [**GetProductsPageParameter**](.md)|  | [optional] 
 **page_size** | [**GetProductsPageParameter**](.md)|  | [optional] 
 **status** | **str**|  | [optional] 

### Return type

[**GetOutboundPayment200Response**](GetOutboundPayment200Response.md)

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Response for status 200 |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_outbound_payment_by_id**
> PostOutboundPayment200Response get_outbound_payment_by_id(id)

Get outbound payment

Requires secret API key.

### Example

* Api Key Authentication (ApiKey):

```python
import moosyl
from moosyl.models.post_outbound_payment200_response import PostOutboundPayment200Response
from moosyl.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = moosyl.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: ApiKey
configuration.api_key['ApiKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['ApiKey'] = 'Bearer'

# Enter a context with an instance of the API client
with moosyl.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = moosyl.OutboundPaymentApi(api_client)
    id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 

    try:
        # Get outbound payment
        api_response = api_instance.get_outbound_payment_by_id(id)
        print("The response of OutboundPaymentApi->get_outbound_payment_by_id:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OutboundPaymentApi->get_outbound_payment_by_id: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **UUID**|  | 

### Return type

[**PostOutboundPayment200Response**](PostOutboundPayment200Response.md)

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Response for status 200 |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **post_outbound_payment**
> PostOutboundPayment200Response post_outbound_payment(idempotency_key, post_outbound_payment_request)

Create outbound payment

Sends money from your balance to a wallet or a bank account. The amount plus the fee is set aside immediately (deposits first, then collected money); the transfer is then sent by Moosyl. Requires secret API key and an Idempotency-Key header.

### Example

* Api Key Authentication (ApiKey):

```python
import moosyl
from moosyl.models.post_outbound_payment200_response import PostOutboundPayment200Response
from moosyl.models.post_outbound_payment_request import PostOutboundPaymentRequest
from moosyl.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = moosyl.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: ApiKey
configuration.api_key['ApiKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['ApiKey'] = 'Bearer'

# Enter a context with an instance of the API client
with moosyl.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = moosyl.OutboundPaymentApi(api_client)
    idempotency_key = 'idempotency_key_example' # str | 
    post_outbound_payment_request = moosyl.PostOutboundPaymentRequest() # PostOutboundPaymentRequest | 

    try:
        # Create outbound payment
        api_response = api_instance.post_outbound_payment(idempotency_key, post_outbound_payment_request)
        print("The response of OutboundPaymentApi->post_outbound_payment:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OutboundPaymentApi->post_outbound_payment: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **idempotency_key** | **str**|  | 
 **post_outbound_payment_request** | [**PostOutboundPaymentRequest**](PostOutboundPaymentRequest.md)|  | 

### Return type

[**PostOutboundPayment200Response**](PostOutboundPayment200Response.md)

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

 - **Content-Type**: application/json, application/x-www-form-urlencoded, multipart/form-data
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Response for status 200 |  -  |
**201** | Response for status 201 |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **post_outbound_payment_by_id_cancel**
> PostOutboundPayment200Response post_outbound_payment_by_id_cancel(id)

Cancel outbound payment

Cancels a transfer that's still pending; its amount and fee go back to your balance. Requires secret API key.

### Example

* Api Key Authentication (ApiKey):

```python
import moosyl
from moosyl.models.post_outbound_payment200_response import PostOutboundPayment200Response
from moosyl.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = moosyl.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: ApiKey
configuration.api_key['ApiKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['ApiKey'] = 'Bearer'

# Enter a context with an instance of the API client
with moosyl.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = moosyl.OutboundPaymentApi(api_client)
    id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | 

    try:
        # Cancel outbound payment
        api_response = api_instance.post_outbound_payment_by_id_cancel(id)
        print("The response of OutboundPaymentApi->post_outbound_payment_by_id_cancel:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OutboundPaymentApi->post_outbound_payment_by_id_cancel: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **UUID**|  | 

### Return type

[**PostOutboundPayment200Response**](PostOutboundPayment200Response.md)

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Response for status 200 |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

