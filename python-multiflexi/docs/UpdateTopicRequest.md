# UpdateTopicRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | [optional] 
**color** | **str** |  | [optional] 

## Example

```python
from multiflexi_client.models.update_topic_request import UpdateTopicRequest

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateTopicRequest from a JSON string
update_topic_request_instance = UpdateTopicRequest.from_json(json)
# print the JSON string representation of the object
print(UpdateTopicRequest.to_json())

# convert the object into a dict
update_topic_request_dict = update_topic_request_instance.to_dict()
# create an instance of UpdateTopicRequest from a dict
update_topic_request_from_dict = UpdateTopicRequest.from_dict(update_topic_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


