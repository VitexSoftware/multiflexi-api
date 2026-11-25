# UpdateCredentialsRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | [optional] 
**company_id** | **int** |  | [optional] 
**type** | **str** | Type of credential | [optional] 
**value** | **str** |  | [optional] 

## Example

```python
from multiflexi_client.models.update_credentials_request import UpdateCredentialsRequest

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateCredentialsRequest from a JSON string
update_credentials_request_instance = UpdateCredentialsRequest.from_json(json)
# print the JSON string representation of the object
print(UpdateCredentialsRequest.to_json())

# convert the object into a dict
update_credentials_request_dict = update_credentials_request_instance.to_dict()
# create an instance of UpdateCredentialsRequest from a dict
update_credentials_request_from_dict = UpdateCredentialsRequest.from_dict(update_credentials_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


