# multiflexi_client.AuditlogApi

All URIs are relative to *https://demo.multiflexi.com/api/VitexSoftware/MultiFlexi/1.0.0*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_audit_log_by_id**](AuditlogApi.md#get_audit_log_by_id) | **GET** /auditlog/{auditLogId}.{suffix} | Get Audit Log entry by ID
[**list_audit_log**](AuditlogApi.md#list_audit_log) | **GET** /auditlog.{suffix} | List Audit Log entries


# **get_audit_log_by_id**
> AuditLogEntry get_audit_log_by_id(audit_log_id, suffix)

Get Audit Log entry by ID

Returns a single audit log entry.

### Example

* Basic Authentication (basicAuth):

```python
import multiflexi_client
from multiflexi_client.models.audit_log_entry import AuditLogEntry
from multiflexi_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://demo.multiflexi.com/api/VitexSoftware/MultiFlexi/1.0.0
# See configuration.py for a list of all supported configuration parameters.
configuration = multiflexi_client.Configuration(
    host = "https://demo.multiflexi.com/api/VitexSoftware/MultiFlexi/1.0.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure HTTP basic authorization: basicAuth
configuration = multiflexi_client.Configuration(
    username = os.environ["USERNAME"],
    password = os.environ["PASSWORD"]
)

# Enter a context with an instance of the API client
with multiflexi_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = multiflexi_client.AuditlogApi(api_client)
    audit_log_id = 56 # int | 
    suffix = json # str |  (default to json)

    try:
        # Get Audit Log entry by ID
        api_response = api_instance.get_audit_log_by_id(audit_log_id, suffix)
        print("The response of AuditlogApi->get_audit_log_by_id:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AuditlogApi->get_audit_log_by_id: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **audit_log_id** | **int**|  | 
 **suffix** | **str**|  | [default to json]

### Return type

[**AuditLogEntry**](AuditLogEntry.md)

### Authorization

[basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | successful operation |  -  |
**401** | Authentication information is missing or invalid |  * WWW_Authenticate -  <br>  |
**404** | Audit Log entry not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_audit_log**
> List[AuditLogEntry] list_audit_log(suffix, user_id=user_id, entity_type=entity_type, entity_id=entity_id, action=action, var_from=var_from, to=to, limit=limit)

List Audit Log entries

Returns entity create/update/delete audit entries, recorded automatically for every model saved or deleted via the web UI, CLI, or REST API.

### Example

* Basic Authentication (basicAuth):

```python
import multiflexi_client
from multiflexi_client.models.audit_log_entry import AuditLogEntry
from multiflexi_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://demo.multiflexi.com/api/VitexSoftware/MultiFlexi/1.0.0
# See configuration.py for a list of all supported configuration parameters.
configuration = multiflexi_client.Configuration(
    host = "https://demo.multiflexi.com/api/VitexSoftware/MultiFlexi/1.0.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure HTTP basic authorization: basicAuth
configuration = multiflexi_client.Configuration(
    username = os.environ["USERNAME"],
    password = os.environ["PASSWORD"]
)

# Enter a context with an instance of the API client
with multiflexi_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = multiflexi_client.AuditlogApi(api_client)
    suffix = json # str |  (default to json)
    user_id = 56 # int |  (optional)
    entity_type = 'entity_type_example' # str |  (optional)
    entity_id = 56 # int |  (optional)
    action = 'action_example' # str |  (optional)
    var_from = '2013-10-20T19:20:30+01:00' # datetime |  (optional)
    to = '2013-10-20T19:20:30+01:00' # datetime |  (optional)
    limit = 20 # int | maximum number of results to return (optional) (default to 20)

    try:
        # List Audit Log entries
        api_response = api_instance.list_audit_log(suffix, user_id=user_id, entity_type=entity_type, entity_id=entity_id, action=action, var_from=var_from, to=to, limit=limit)
        print("The response of AuditlogApi->list_audit_log:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AuditlogApi->list_audit_log: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **suffix** | **str**|  | [default to json]
 **user_id** | **int**|  | [optional] 
 **entity_type** | **str**|  | [optional] 
 **entity_id** | **int**|  | [optional] 
 **action** | **str**|  | [optional] 
 **var_from** | **datetime**|  | [optional] 
 **to** | **datetime**|  | [optional] 
 **limit** | **int**| maximum number of results to return | [optional] [default to 20]

### Return type

[**List[AuditLogEntry]**](AuditLogEntry.md)

### Authorization

[basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | successful operation |  -  |
**401** | Authentication information is missing or invalid |  * WWW_Authenticate -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

