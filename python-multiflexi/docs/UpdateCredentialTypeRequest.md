# UpdateCredentialTypeRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | [optional] 
**description** | **str** |  | [optional] 
**url** | **str** |  | [optional] 
**logo** | **str** |  | [optional] 

## Example

```python
from multiflexi_client.models.update_credential_type_request import UpdateCredentialTypeRequest

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateCredentialTypeRequest from a JSON string
update_credential_type_request_instance = UpdateCredentialTypeRequest.from_json(json)
# print the JSON string representation of the object
print(UpdateCredentialTypeRequest.to_json())

# convert the object into a dict
update_credential_type_request_dict = update_credential_type_request_instance.to_dict()
# create an instance of UpdateCredentialTypeRequest from a dict
update_credential_type_request_from_dict = UpdateCredentialTypeRequest.from_dict(update_credential_type_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


