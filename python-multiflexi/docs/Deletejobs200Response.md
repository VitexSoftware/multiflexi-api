# Deletejobs200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**dry_run** | **bool** |  | [optional] 
**matched** | **int** |  | [optional] 
**deleted** | **int** |  | [optional] 
**job_ids** | **List[int]** |  | [optional] 

## Example

```python
from multiflexi_client.models.deletejobs200_response import Deletejobs200Response

# TODO update the JSON string below
json = "{}"
# create an instance of Deletejobs200Response from a JSON string
deletejobs200_response_instance = Deletejobs200Response.from_json(json)
# print the JSON string representation of the object
print(Deletejobs200Response.to_json())

# convert the object into a dict
deletejobs200_response_dict = deletejobs200_response_instance.to_dict()
# create an instance of Deletejobs200Response from a dict
deletejobs200_response_from_dict = Deletejobs200Response.from_dict(deletejobs200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


