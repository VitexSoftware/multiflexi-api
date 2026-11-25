# AuditLogEntry


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | [optional] 
**user_id** | **int** | ID of the user who performed the action; null for unattended/system actions (e.g. scheduler daemon) | [optional] 
**entity_type** | **str** | Short class name of the audited entity, e.g. RunTemplate, Company, Credential | [optional] 
**entity_id** | **int** | Primary key of the audited entity row | [optional] 
**action** | **str** |  | [optional] 
**event_description** | **str** | Human-readable summary of the action | [optional] 
**severity** | **str** |  | [optional] 
**additional_data** | **object** | Extra context stored with the entry (e.g. the delete filter conditions) | [optional] 
**created_at** | **datetime** |  | [optional] 

## Example

```python
from multiflexi_client.models.audit_log_entry import AuditLogEntry

# TODO update the JSON string below
json = "{}"
# create an instance of AuditLogEntry from a JSON string
audit_log_entry_instance = AuditLogEntry.from_json(json)
# print the JSON string representation of the object
print(AuditLogEntry.to_json())

# convert the object into a dict
audit_log_entry_dict = audit_log_entry_instance.to_dict()
# create an instance of AuditLogEntry from a dict
audit_log_entry_from_dict = AuditLogEntry.from_dict(audit_log_entry_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


