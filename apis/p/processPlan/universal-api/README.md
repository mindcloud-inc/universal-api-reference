# <img src="https://images.mindcloud.co/apps/icons/process-plan_1775825032017.png" alt="Process Plan logo" width="28" height="28"> Process Plan: Universal API

Manage business processes, tasks, tables, and automation

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/processPlan/latest
- **Category:** Productivity / Project Management
- **Actions:** 661
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://processplan.com
- **Vendor API docs:** https://answers.processplan.com/c/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Process Instance Field](actions/get-process-instance-field.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/processPlan/actions/get-process-instance-field/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (661)

### Account Management

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Dark Background Logo for Accounts](actions/delete-dark-background-logo-for-accounts.md) | delete |  |
| [Delete Light Background Logo for Accounts](actions/delete-light-background-logo-for-accounts.md) | delete |  |
| [Get Account](actions/get-account.md) | read |  |
| [Update Account](actions/update-account.md) | update |  |
| [Update Account Plan](actions/update-account-plan.md) | update |  |
| [Update Dark Background Logo for Accounts](actions/update-dark-background-logo-for-accounts.md) | update |  |
| [Update Light Background Logo for Accounts](actions/update-light-background-logo-for-accounts.md) | update |  |

### Audit Log

| Action | Operation | Description |
| --- | --- | --- |
| [List Audit Entries](actions/list-audit-entries.md) | read |  |
| [List Audit Entries for Process Instance Header](actions/list-audit-entries-for-process-instance-header.md) | read |  |
| [List Audit Entries for Process Template Header](actions/list-audit-entries-for-process-template-header.md) | read |  |
| [List Audit Entries for Proxy Job](actions/list-audit-entries-for-proxy-job.md) | read |  |
| [List Audit Entries for Proxy Run](actions/list-audit-entries-for-proxy-run.md) | read |  |
| [List Audit Entries for User](actions/list-audit-entries-for-user.md) | read |  |
| [List Audit Entries for User Group](actions/list-audit-entries-for-user-group.md) | read |  |

### Automated Action

| Action | Operation | Description |
| --- | --- | --- |
| [Count Automated Actions for Process Template Header](actions/count-automated-actions-for-process-template-header.md) | read |  |
| [Create Automated Action for Process Template Header](actions/create-automated-action-for-process-template-header.md) | create |  |
| [Delete Automated Action](actions/delete-automated-action.md) | delete |  |
| [Duplicate Automated Action](actions/duplicate-automated-action.md) | create |  |
| [Get Automated Action](actions/get-automated-action.md) | read |  |
| [Get Start Date for Scheduleds in Automated Action Calculate Nexts](actions/get-start-date-for-scheduleds-in-automated-action-calculate-nexts.md) | create |  |
| [List Active Automated Actions for Process Template Header](actions/list-active-automated-actions-for-process-template-header.md) | read |  |
| [List Automated Actions](actions/list-automated-actions.md) | read |  |
| [List Automated Actions for Process Template Header](actions/list-automated-actions-for-process-template-header.md) | read |  |
| [List Automated Actions for Process Template Task](actions/list-automated-actions-for-process-template-task.md) | read |  |
| [List Automated Actions for Process Template Task Response](actions/list-automated-actions-for-process-template-task-response.md) | read |  |
| [Search Automated Actions for Process Template Header](actions/search-automated-actions-for-process-template-header.md) | read |  |
| [Update Automated Action](actions/update-automated-action.md) | update |  |

### Automated Action Condition

| Action | Operation | Description |
| --- | --- | --- |
| [Count Automated Action Conditions for Automated Action](actions/count-automated-action-conditions-for-automated-action.md) | read |  |
| [Create Automated Action Condition for Automated Action](actions/create-automated-action-condition-for-automated-action.md) | create |  |
| [Delete Automated Action Condition](actions/delete-automated-action-condition.md) | delete |  |
| [Delete Automated Action Conditions for Automated Action](actions/delete-automated-action-conditions-for-automated-action.md) | delete |  |
| [Get Automated Action Condition](actions/get-automated-action-condition.md) | read |  |
| [List Automated Action Conditions for Automated Action](actions/list-automated-action-conditions-for-automated-action.md) | read |  |
| [Update Automated Action Condition](actions/update-automated-action-condition.md) | update |  |

### Automated Action Property

| Action | Operation | Description |
| --- | --- | --- |
| [Count Automated Action Properties for Automated Action](actions/count-automated-action-properties-for-automated-action.md) | read |  |
| [Create Automated Action Property for Automated Action](actions/create-automated-action-property-for-automated-action.md) | create |  |
| [Delete Automated Action Property](actions/delete-automated-action-property.md) | delete |  |
| [Get Automated Action Property](actions/get-automated-action-property.md) | read |  |
| [List Active Automated Action Properties for Process Proxy Job](actions/list-active-automated-action-properties-for-process-proxy-job.md) | read |  |
| [List Automated Action Properties for Automated Action](actions/list-automated-action-properties-for-automated-action.md) | read |  |
| [Refresh Automated Action Properties for Automated Action](actions/refresh-automated-action-properties-for-automated-action.md) | update |  |
| [Search Automated Action Properties for Automated Action](actions/search-automated-action-properties-for-automated-action.md) | read |  |
| [Update Automated Action Property](actions/update-automated-action-property.md) | update |  |

### Csv Import Template

| Action | Operation | Description |
| --- | --- | --- |
| [Count CSV Import Templates](actions/count-csv-import-templates.md) | read |  |
| [Create CSV Import Template for Process Template Header](actions/create-csv-import-template-for-process-template-header.md) | create |  |
| [Delete CSV Import Template](actions/delete-csv-import-template.md) | delete |  |
| [Get CSV Import Template](actions/get-csv-import-template.md) | read |  |
| [List CSV Import Templates](actions/list-csv-import-templates.md) | read |  |
| [List CSV Import Templates for Process Template Header](actions/list-csv-import-templates-for-process-template-header.md) | read |  |
| [Start Process Instance Header for CSV Import Template](actions/start-process-instance-header-for-csv-import-template.md) | create |  |
| [Update CSV Import Template](actions/update-csv-import-template.md) | update |  |

### Csv Import Template Field Mapping

| Action | Operation | Description |
| --- | --- | --- |
| [Create Field Mapping for CSV Import Templates in CSV Import Template](actions/create-field-mapping-for-csv-import-templates-in-csv-import-template.md) | create |  |
| [Delete Field Mapping for CSV Import Templates](actions/delete-field-mapping-for-csv-import-templates.md) | delete |  |
| [Get Field Mapping for CSV Import Templates](actions/get-field-mapping-for-csv-import-templates.md) | read |  |
| [Get Field Mapping for CSV Import Templates in Process Template Field in CSV Import Template](actions/get-field-mapping-for-csv-import-templates-in-process-template-field-in-csv-import-template.md) | read |  |
| [List Field Mappings for CSV Import Templates in CSV Import Template](actions/list-field-mappings-for-csv-import-templates-in-csv-import-template.md) | read |  |
| [Search Field Mappings for CSV Import Templates in CSV Import Template](actions/search-field-mappings-for-csv-import-templates-in-csv-import-template.md) | read |  |
| [Update Field Mapping for CSV Import Templates](actions/update-field-mapping-for-csv-import-templates.md) | update |  |

### Custom Api Connection

| Action | Operation | Description |
| --- | --- | --- |
| [Convert Custom API Connections IDs to Objects](actions/convert-custom-api-connections-i-ds-to-objects.md) | read |  |
| [Count Custom API Connections](actions/count-custom-api-connections.md) | read |  |
| [Create Custom API Connection](actions/create-custom-api-connection.md) | create |  |
| [Delete Custom API Connection](actions/delete-custom-api-connection.md) | delete |  |
| [Delete Custom API Connections](actions/delete-custom-api-connections.md) | delete |  |
| [Get Custom API Connection](actions/get-custom-api-connection.md) | read |  |
| [Get Test Connection for Custom API Connection](actions/get-test-connection-for-custom-api-connection.md) | create |  |
| [List Custom API Connections](actions/list-custom-api-connections.md) | read |  |
| [List Custom API Connections As Text Values](actions/list-custom-api-connections-as-text-values.md) | read |  |
| [Update Custom API Connection](actions/update-custom-api-connection.md) | update |  |

### Custom Api Endpoint

| Action | Operation | Description |
| --- | --- | --- |
| [Convert Custom API Endpoints IDs to Objects](actions/convert-custom-api-endpoints-i-ds-to-objects.md) | read |  |
| [Count Custom API Endpoints](actions/count-custom-api-endpoints.md) | read |  |
| [Create Custom API Endpoint](actions/create-custom-api-endpoint.md) | create |  |
| [Delete Custom API Endpoint](actions/delete-custom-api-endpoint.md) | delete |  |
| [Delete Custom API Endpoints](actions/delete-custom-api-endpoints.md) | delete |  |
| [Get Custom API Endpoint](actions/get-custom-api-endpoint.md) | read |  |
| [Get Result As Text Value for Custom API Endpoint in Process Template Header](actions/get-result-as-text-value-for-custom-api-endpoint-in-process-template-header.md) | read |  |
| [List Custom API Endpoints](actions/list-custom-api-endpoints.md) | read |  |
| [List Custom API Endpoints As Text Values](actions/list-custom-api-endpoints-as-text-values.md) | read |  |
| [Update Custom API Endpoint](actions/update-custom-api-endpoint.md) | update |  |

### Data Query

| Action | Operation | Description |
| --- | --- | --- |
| [Convert Data Queries IDs to Objects](actions/convert-data-queries-i-ds-to-objects.md) | read |  |
| [Count Data Queries](actions/count-data-queries.md) | read |  |
| [Create Data Query](actions/create-data-query.md) | create |  |
| [Delete Data Queries](actions/delete-data-queries.md) | delete |  |
| [Delete Data Query](actions/delete-data-query.md) | delete |  |
| [Get Data Query](actions/get-data-query.md) | read |  |
| [Get Result As Text Value for Data Query in Process Template Header](actions/get-result-as-text-value-for-data-query-in-process-template-header.md) | read |  |
| [List Data Queries](actions/list-data-queries.md) | read |  |
| [List Data Queries As Text Values](actions/list-data-queries-as-text-values.md) | read |  |
| [Update Data Query](actions/update-data-query.md) | update |  |

### Data Source

| Action | Operation | Description |
| --- | --- | --- |
| [Convert Data Sources IDs to Objects](actions/convert-data-sources-i-ds-to-objects.md) | read |  |
| [Count Data Sources](actions/count-data-sources.md) | read |  |
| [Create Data Source](actions/create-data-source.md) | create |  |
| [Delete Data Source](actions/delete-data-source.md) | delete |  |
| [Delete Data Sources](actions/delete-data-sources.md) | delete |  |
| [Get Data Source](actions/get-data-source.md) | read |  |
| [Get Test Connection for Data Source](actions/get-test-connection-for-data-source.md) | create |  |
| [List Data Sources](actions/list-data-sources.md) | read |  |
| [List Data Sources As Text Values](actions/list-data-sources-as-text-values.md) | read |  |
| [Update Data Source](actions/update-data-source.md) | update |  |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Create File](actions/create-file.md) | create |  |
| [Delete File](actions/delete-file.md) | delete |  |
| [Get File](actions/get-file.md) | read |  |
| [Refresh Private URL for File](actions/refresh-private-url-for-file.md) | read |  |
| [Update File](actions/update-file.md) | update |  |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Count Messages](actions/count-messages.md) | read |  |
| [Count Unread Messages for Message Thread](actions/count-unread-messages-for-message-thread.md) | read |  |
| [Count Unread Messages for Process Instance Header](actions/count-unread-messages-for-process-instance-header.md) | read |  |
| [Count Unread Messages for Process Template Header](actions/count-unread-messages-for-process-template-header.md) | read |  |
| [Create Message](actions/create-message.md) | create |  |
| [Delete Message](actions/delete-message.md) | delete |  |
| [Get Message](actions/get-message.md) | read |  |
| [List Messages for Message Thread](actions/list-messages-for-message-thread.md) | read |  |
| [List Messages for Process Instance Header](actions/list-messages-for-process-instance-header.md) | read |  |
| [List Messages for Process Template Header](actions/list-messages-for-process-template-header.md) | read |  |
| [List Messages With Process Instance Header Messages for Process Template Header](actions/list-messages-with-process-instance-header-messages-for-process-template-header.md) | read |  |
| [Update Message](actions/update-message.md) | update |  |

### Message File

| Action | Operation | Description |
| --- | --- | --- |
| [Apply File for Message](actions/apply-file-for-message.md) | update |  |
| [Count Files for Message](actions/count-files-for-message.md) | read |  |
| [Get File for Message](actions/get-file-for-message.md) | read |  |
| [List Files for Message](actions/list-files-for-message.md) | read |  |
| [Remove File for Message](actions/remove-file-for-message.md) | delete |  |

### Message Thread

| Action | Operation | Description |
| --- | --- | --- |
| [Convert Message Threads IDs to Objects](actions/convert-message-threads-i-ds-to-objects.md) | read |  |
| [Count Message Threads](actions/count-message-threads.md) | read |  |
| [Create Message Thread](actions/create-message-thread.md) | create |  |
| [Delete Message Thread](actions/delete-message-thread.md) | delete |  |
| [Delete Message Threads](actions/delete-message-threads.md) | delete |  |
| [Get Message Thread](actions/get-message-thread.md) | read |  |
| [List Message Threads](actions/list-message-threads.md) | read |  |
| [Update Message Thread](actions/update-message-thread.md) | update |  |

### Messages To User

| Action | Operation | Description |
| --- | --- | --- |
| [Count Unread Messages for Me](actions/count-unread-messages-for-me.md) | read |  |
| [Create Message to User for Message](actions/create-message-to-user-for-message.md) | create |  |
| [Delete Message for Me](actions/delete-message-for-me.md) | delete |  |
| [Delete Messages for Me](actions/delete-messages-for-me.md) | delete |  |
| [Get Previous Message to User for Process Instance Header](actions/get-previous-message-to-user-for-process-instance-header.md) | read |  |
| [Get Set Reminder for Message in Me](actions/get-set-reminder-for-message-in-me.md) | create |  |
| [Get User for Message](actions/get-user-for-message.md) | read |  |
| [List Message to Users for Message](actions/list-message-to-users-for-message.md) | read |  |
| [List Messages for Me](actions/list-messages-for-me.md) | read |  |
| [List Previous Message to Users for Message Channel](actions/list-previous-message-to-users-for-message-channel.md) | read |  |

### Miscellaneous

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Update Process Instances](actions/bulk-update-process-instances.md) | update |  |
| [Convert Results IDs to Objects](actions/convert-results-i-ds-to-objects.md) | read |  |
| [Get Global Search](actions/get-global-search.md) | read |  |
| [Get Invoice](actions/get-invoice.md) | read |  |
| [Get Package for Partner](actions/get-package-for-partner.md) | read |  |
| [List Countries for Miscellaneous Items](actions/list-countries-for-miscellaneous-items.md) | read |  |
| [List Event Types](actions/list-event-types.md) | read |  |
| [List Invoices](actions/list-invoices.md) | read |  |
| [List Languages for Miscellaneous Items](actions/list-languages-for-miscellaneous-items.md) | read |  |
| [List Timezones for Miscellaneous Items](actions/list-timezones-for-miscellaneous-items.md) | read |  |
| [List US States for Miscellaneous Items](actions/list-us-states-for-miscellaneous-items.md) | read |  |
| [Ping](actions/ping.md) | read |  |

### Process Diagram Link

| Action | Operation | Description |
| --- | --- | --- |
| [Count Diagram Links for Version Timestamp in Process Template Header](actions/count-diagram-links-for-version-timestamp-in-process-template-header.md) | read |  |
| [Count Inbound Links for Process Template Task in Process Instance Header](actions/count-inbound-links-for-process-template-task-in-process-instance-header.md) | read |  |
| [Count Process Template Task Milestones for Process Template Header](actions/count-process-template-task-milestones-for-process-template-header.md) | read |  |
| [Delete Diagram Link for Processes](actions/delete-diagram-link-for-processes.md) | delete |  |
| [Get Diagram Link for Create Nodes in Message in Process Template Header](actions/get-diagram-link-for-create-nodes-in-message-in-process-template-header.md) | create |  |
| [Get Diagram Model for Process Instance Header](actions/get-diagram-model-for-process-instance-header.md) | read |  |
| [Get Diagram Model for Process Instance Heat Map in Process Template Header](actions/get-diagram-model-for-process-instance-heat-map-in-process-template-header.md) | read |  |
| [Get Diagram Model for Process Template Header](actions/get-diagram-model-for-process-template-header.md) | read |  |
| [Get Suggestion for Process Instance Task in Process Template Header Diagram Model](actions/get-suggestion-for-process-instance-task-in-process-template-header-diagram-model.md) | read |  |
| [List Diagram Links for Process Template Header](actions/list-diagram-links-for-process-template-header.md) | read |  |
| [List Process Instance Tasks With Public Milestones for Process Instance Header](actions/list-process-instance-tasks-with-public-milestones-for-process-instance-header.md) | read |  |
| [List Process Template Connectors for Process Template Connector in Process Instance Header](actions/list-process-template-connectors-for-process-template-connector-in-process-instance-header.md) | read |  |
| [List Process Template Connectors for Process Template Task Response in Process Instance Header](actions/list-process-template-connectors-for-process-template-task-response-in-process-instance-header.md) | read |  |
| [List Process Template Task Responses As Text Values for Process Template Task in Process Template Header](actions/list-process-template-task-responses-as-text-values-for-process-template-task-in-process-template-header.md) | read |  |
| [List Process Template Task Responses for Process Template Task in Process Instance Header](actions/list-process-template-task-responses-for-process-template-task-in-process-instance-header.md) | read |  |
| [List Process Template Task Responses for Process Template Task in Process Template Header](actions/list-process-template-task-responses-for-process-template-task-in-process-template-header.md) | read |  |
| [List Process Template Tasks for Process Template Connector in Process Instance Header](actions/list-process-template-tasks-for-process-template-connector-in-process-instance-header.md) | read |  |
| [List Process Template Tasks for Process Template Task Response in Process Instance Header](actions/list-process-template-tasks-for-process-template-task-response-in-process-instance-header.md) | read |  |
| [List Process Template Tasks for Process Template Task Response in Process Template Header](actions/list-process-template-tasks-for-process-template-task-response-in-process-template-header.md) | read |  |
| [Update Diagram Model for Process Instance Header](actions/update-diagram-model-for-process-instance-header.md) | create |  |
| [Update Diagram Model for Process Template Header](actions/update-diagram-model-for-process-template-header.md) | create |  |

### Process Instance Field

| Action | Operation | Description |
| --- | --- | --- |
| [Count Process Instance Fields](actions/count-process-instance-fields.md) | read |  |
| [Count Process Instance Fields for Process Template Field](actions/count-process-instance-fields-for-process-template-field.md) | read |  |
| [Create Process Instance Field for Process Instance Header](actions/create-process-instance-field-for-process-instance-header.md) | create |  |
| [Get Most Recent Process Instance Field for Process Template Field](actions/get-most-recent-process-instance-field-for-process-template-field.md) | read |  |
| [Get Process Instance Field](actions/get-process-instance-field.md) | read |  |
| [Get Process Instance Field for Process Template Field in Process Instance Header](actions/get-process-instance-field-for-process-template-field-in-process-instance-header.md) | read |  |
| [List Process Instance Fields](actions/list-process-instance-fields.md) | read |  |
| [List Process Instance Fields for Process Template Field](actions/list-process-instance-fields-for-process-template-field.md) | read |  |
| [List Process Instance Headers Date Fields Only for Process Template Field](actions/list-process-instance-headers-date-fields-only-for-process-template-field.md) | read |  |
| [List Process Instance Headers Date Fields Only for Process Template Header](actions/list-process-instance-headers-date-fields-only-for-process-template-header.md) | read |  |
| [List Valid Process Instance Fields for Process Template Field](actions/list-valid-process-instance-fields-for-process-template-field.md) | read |  |
| [Refresh Process Instance Fields for Process Instance Header](actions/refresh-process-instance-fields-for-process-instance-header.md) | update |  |
| [Refresh Process Instance Fields for Process Template Header](actions/refresh-process-instance-fields-for-process-template-header.md) | update |  |
| [Search Process Instance Fields for Process Instance Header](actions/search-process-instance-fields-for-process-instance-header.md) | read |  |
| [Update Process Instance Field](actions/update-process-instance-field.md) | update |  |

### Process Instance Field File

| Action | Operation | Description |
| --- | --- | --- |
| [Apply File for Process Instance Field](actions/apply-file-for-process-instance-field.md) | update |  |
| [Count Files for Process Instance Field](actions/count-files-for-process-instance-field.md) | read |  |
| [Count Process Instance Fields for File](actions/count-process-instance-fields-for-file.md) | read |  |
| [Create File for Process Instance Field](actions/create-file-for-process-instance-field.md) | create |  |
| [Get File for Process Instance Field](actions/get-file-for-process-instance-field.md) | read |  |
| [List Files for Process Instance Field](actions/list-files-for-process-instance-field.md) | read |  |
| [List Files for Process Instance Header](actions/list-files-for-process-instance-header.md) | read |  |
| [List Files for Process Instance Headers](actions/list-files-for-process-instance-headers.md) | read |  |
| [List Files for Process Template Field in Process Instance Header](actions/list-files-for-process-template-field-in-process-instance-header.md) | read |  |
| [List Process Instance Fields for File](actions/list-process-instance-fields-for-file.md) | read |  |
| [Remove All Files for Process Template Field in Process Instance Header](actions/remove-all-files-for-process-template-field-in-process-instance-header.md) | create |  |
| [Remove File for Process Instance Field](actions/remove-file-for-process-instance-field.md) | delete |  |

### Process Instance Header

| Action | Operation | Description |
| --- | --- | --- |
| [Calculate Next Scheduled Launch Date](actions/calculate-next-scheduled-launch-date.md) | create |  |
| [Cancel Process Instance Header](actions/cancel-process-instance-header.md) | update |  |
| [Cancel Process Instance Headers](actions/cancel-process-instance-headers.md) | update |  |
| [Convert Process Instance Headers IDs to Objects](actions/convert-process-instance-headers-i-ds-to-objects.md) | read |  |
| [Convert Process Instance Headers IDs to Objects for Process Template Header](actions/convert-process-instance-headers-i-ds-to-objects-for-process-template-header.md) | read |  |
| [Copy Process Instance Header](actions/copy-process-instance-header.md) | create |  |
| [Count Other Pending Process Instance Headers for Process Template Header](actions/count-other-pending-process-instance-headers-for-process-template-header.md) | read |  |
| [Count Past Due Process Instance Headers](actions/count-past-due-process-instance-headers.md) | read |  |
| [Count Past Due Process Instance Headers for Process Template Group](actions/count-past-due-process-instance-headers-for-process-template-group.md) | read |  |
| [Count Past Due Process Instance Headers for Process Template Header](actions/count-past-due-process-instance-headers-for-process-template-header.md) | read |  |
| [Count Past Due Process Instance Headers for User Group](actions/count-past-due-process-instance-headers-for-user-group.md) | read |  |
| [Count Pending Process Instance Headers](actions/count-pending-process-instance-headers.md) | read |  |
| [Count Pending Process Instance Headers for Process Template Group](actions/count-pending-process-instance-headers-for-process-template-group.md) | read |  |
| [Count Pending Process Instance Headers for Process Template Header](actions/count-pending-process-instance-headers-for-process-template-header.md) | read |  |
| [Count Pending Process Instance Headers for User Group](actions/count-pending-process-instance-headers-for-user-group.md) | read |  |
| [Count Process Instance Headers](actions/count-process-instance-headers.md) | read |  |
| [Count Process Instance Headers for Process Template Header](actions/count-process-instance-headers-for-process-template-header.md) | read |  |
| [Count Process Instance Headers With Process Instance Fields for Process Template Header](actions/count-process-instance-headers-with-process-instance-fields-for-process-template-header.md) | read |  |
| [Create Process Instance Header for Process Template Header](actions/create-process-instance-header-for-process-template-header.md) | create |  |
| [Delete Process Instance Header](actions/delete-process-instance-header.md) | delete |  |
| [Delete Process Instance Headers](actions/delete-process-instance-headers.md) | delete |  |
| [Get Full Text Log for Process Instance Header](actions/get-full-text-log-for-process-instance-header.md) | read |  |
| [Get Primary Document for Process Instance Header](actions/get-primary-document-for-process-instance-header.md) | read |  |
| [Get Process Instance Header](actions/get-process-instance-header.md) | read |  |
| [List Canceled Process Instance Headers](actions/list-canceled-process-instance-headers.md) | read |  |
| [List Completed Process Instance Headers](actions/list-completed-process-instance-headers.md) | read |  |
| [List Completed Process Instance Headers for Process Template Header](actions/list-completed-process-instance-headers-for-process-template-header.md) | read |  |
| [List Initiated Process Instance Headers for Process Template Field in Process Instance Header](actions/list-initiated-process-instance-headers-for-process-template-field-in-process-instance-header.md) | read |  |
| [List Initiated Process Instance Headers With Process Instance Fields for Process Template Field in Process Instance Header](actions/list-initiated-process-instance-headers-with-process-instance-fields-for-process-template-field-in-process-instance-header.md) | read |  |
| [List Past Due Process Instance Headers](actions/list-past-due-process-instance-headers.md) | read |  |
| [List Past Due Process Instance Headers for Process Template Group](actions/list-past-due-process-instance-headers-for-process-template-group.md) | read |  |
| [List Past Due Process Instance Headers for Process Template Header](actions/list-past-due-process-instance-headers-for-process-template-header.md) | read |  |
| [List Past Due Process Instance Headers for User Group](actions/list-past-due-process-instance-headers-for-user-group.md) | read |  |
| [List Pending Process Instance Headers](actions/list-pending-process-instance-headers.md) | read |  |
| [List Pending Process Instance Headers As Text Values](actions/list-pending-process-instance-headers-as-text-values.md) | read |  |
| [List Pending Process Instance Headers for Process Template Group](actions/list-pending-process-instance-headers-for-process-template-group.md) | read |  |
| [List Pending Process Instance Headers for Process Template Header](actions/list-pending-process-instance-headers-for-process-template-header.md) | read |  |
| [List Pending Process Instance Headers for User Group](actions/list-pending-process-instance-headers-for-user-group.md) | read |  |
| [List Pending Subprocess Instance Headers for Process Instance Header](actions/list-pending-subprocess-instance-headers-for-process-instance-header.md) | read |  |
| [List Process Edits for Process Instance Header](actions/list-process-edits-for-process-instance-header.md) | read |  |
| [List Process Instance Headers](actions/list-process-instance-headers.md) | read |  |
| [List Process Instance Headers As Text Values](actions/list-process-instance-headers-as-text-values.md) | read |  |
| [List Process Instance Headers As Text Values for Process Template Header](actions/list-process-instance-headers-as-text-values-for-process-template-header.md) | read |  |
| [List Process Instance Headers for Process Template Header](actions/list-process-instance-headers-for-process-template-header.md) | read |  |
| [List Process Instance Headers With Primary Document As Text Values](actions/list-process-instance-headers-with-primary-document-as-text-values.md) | read |  |
| [List Process Instance Headers With Primary Document As Text Values for Process Template Header](actions/list-process-instance-headers-with-primary-document-as-text-values-for-process-template-header.md) | read |  |
| [List Process Instance Headers With Process Instance Fields](actions/list-process-instance-headers-with-process-instance-fields.md) | read |  |
| [List Process Instance Headers With Process Instance Fields for Process Template Header](actions/list-process-instance-headers-with-process-instance-fields-for-process-template-header.md) | read |  |
| [List Process Instance Headers With Published Primary Documents](actions/list-process-instance-headers-with-published-primary-documents.md) | read |  |
| [List Process Instance Headers With Published Primary Documents for Process Template Header](actions/list-process-instance-headers-with-published-primary-documents-for-process-template-header.md) | read |  |
| [List Process Instance Headers With Unpublished Primary Documents](actions/list-process-instance-headers-with-unpublished-primary-documents.md) | read |  |
| [List Process Visibilities for Process Instance Header](actions/list-process-visibilities-for-process-instance-header.md) | read |  |
| [List Rolled Up Process Instance Fields for Process Template Header](actions/list-rolled-up-process-instance-fields-for-process-template-header.md) | read |  |
| [List Scheduled Process Instance Headers](actions/list-scheduled-process-instance-headers.md) | read |  |
| [List Scheduled Process Instance Headers for Process Template Header](actions/list-scheduled-process-instance-headers-for-process-template-header.md) | read |  |
| [List Similar Process Instance Headers Excluding Process Template Field for Process Template Header](actions/list-similar-process-instance-headers-excluding-process-template-field-for-process-template-header.md) | read |  |
| [List Subprocess Instance Headers for Process Instance Header](actions/list-subprocess-instance-headers-for-process-instance-header.md) | read |  |
| [List Valid Process Instance Headers](actions/list-valid-process-instance-headers.md) | read |  |
| [List Valid Process Instance Headers for Process Template Header](actions/list-valid-process-instance-headers-for-process-template-header.md) | read |  |
| [Schedule Process Instance Header for Process Template Header](actions/schedule-process-instance-header-for-process-template-header.md) | create |  |
| [Set Schedule End for Process Instance Header](actions/set-schedule-end-for-process-instance-header.md) | update |  |
| [Set Schedule End for Process Instance Headers](actions/set-schedule-end-for-process-instance-headers.md) | update |  |
| [Start Scheduled Instance for Process Instance Header](actions/start-scheduled-instance-for-process-instance-header.md) | create |  |
| [Update Process Instance Header](actions/update-process-instance-header.md) | update |  |
| [Update Process Instance Headers](actions/update-process-instance-headers.md) | update |  |

### Process Instance Task

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Process Instance Task](actions/cancel-process-instance-task.md) | update |  |
| [Cancel Process Instance Tasks](actions/cancel-process-instance-tasks.md) | update |  |
| [Cancel Process Template Task for Process Instance Header](actions/cancel-process-template-task-for-process-instance-header.md) | update |  |
| [Count Past Due Process Instance Tasks for Me](actions/count-past-due-process-instance-tasks-for-me.md) | read |  |
| [Count Past Due Process Instance Tasks for Process Template Task](actions/count-past-due-process-instance-tasks-for-process-template-task.md) | read |  |
| [Count Past Due Process Instance Tasks for User](actions/count-past-due-process-instance-tasks-for-user.md) | read |  |
| [Count Past Due Process Instance Tasks for User Group](actions/count-past-due-process-instance-tasks-for-user-group.md) | read |  |
| [Count Pending Personal Instance Tasks for Me](actions/count-pending-personal-instance-tasks-for-me.md) | read |  |
| [Count Pending Process Instance Tasks for Me](actions/count-pending-process-instance-tasks-for-me.md) | read |  |
| [Count Pending Process Instance Tasks for Process Instance Header](actions/count-pending-process-instance-tasks-for-process-instance-header.md) | read |  |
| [Count Pending Process Instance Tasks for Process Template Header](actions/count-pending-process-instance-tasks-for-process-template-header.md) | read |  |
| [Count Pending Process Instance Tasks for Process Template Task](actions/count-pending-process-instance-tasks-for-process-template-task.md) | read |  |
| [Count Pending Process Instance Tasks for User](actions/count-pending-process-instance-tasks-for-user.md) | read |  |
| [Count Pending Process Instance Tasks for User Group](actions/count-pending-process-instance-tasks-for-user-group.md) | read |  |
| [Count Process Instance Tasks Completed Today for Me](actions/count-process-instance-tasks-completed-today-for-me.md) | read |  |
| [Count Process Instance Tasks Completed Today for User](actions/count-process-instance-tasks-completed-today-for-user.md) | read |  |
| [Count Process Instance Tasks Due This Week for Me](actions/count-process-instance-tasks-due-this-week-for-me.md) | read |  |
| [Count Process Instance Tasks Due This Week for User](actions/count-process-instance-tasks-due-this-week-for-user.md) | read |  |
| [Count Process Instance Tasks Due Today for Me](actions/count-process-instance-tasks-due-today-for-me.md) | read |  |
| [Count Process Instance Tasks Due Today for User](actions/count-process-instance-tasks-due-today-for-user.md) | read |  |
| [Count Process Instance Tasks for Process Template Task in Process Instance Header](actions/count-process-instance-tasks-for-process-template-task-in-process-instance-header.md) | read |  |
| [Count Used Process Template Task Responses for Process Instance Header](actions/count-used-process-template-task-responses-for-process-instance-header.md) | read |  |
| [Create Personal Task](actions/create-personal-task.md) | create |  |
| [Create Process Instance Task for Process Instance Header](actions/create-process-instance-task-for-process-instance-header.md) | create |  |
| [Delete Process Instance Task](actions/delete-process-instance-task.md) | delete |  |
| [Get Most Recently Completed Process Instance Task for Process Instance Header](actions/get-most-recently-completed-process-instance-task-for-process-instance-header.md) | read |  |
| [Get Oldest Process Instance Task for Process Template Task](actions/get-oldest-process-instance-task-for-process-template-task.md) | read |  |
| [Get Process Instance Task](actions/get-process-instance-task.md) | read |  |
| [Get Process Instance Task Completed By User for Process Template Task](actions/get-process-instance-task-completed-by-user-for-process-template-task.md) | read |  |
| [Get Process Instance Task for Process Template Task in Process Instance Header](actions/get-process-instance-task-for-process-template-task-in-process-instance-header.md) | read |  |
| [Get Total Actual Time Today for Process Instance Tasks for Me](actions/get-total-actual-time-today-for-process-instance-tasks-for-me.md) | read |  |
| [Get Total Actual Time Today for Process Instance Tasks for User](actions/get-total-actual-time-today-for-process-instance-tasks-for-user.md) | read |  |
| [List Canceled Process Instance Tasks](actions/list-canceled-process-instance-tasks.md) | read |  |
| [List Canceled Process Instance Tasks for Me](actions/list-canceled-process-instance-tasks-for-me.md) | read |  |
| [List Canceled Process Instance Tasks for User](actions/list-canceled-process-instance-tasks-for-user.md) | read |  |
| [List Completed Process Instance Tasks](actions/list-completed-process-instance-tasks.md) | read |  |
| [List Completed Process Instance Tasks for Me](actions/list-completed-process-instance-tasks-for-me.md) | read |  |
| [List Completed Process Instance Tasks for Process Instance Header](actions/list-completed-process-instance-tasks-for-process-instance-header.md) | read |  |
| [List Completed Process Instance Tasks for Process Template Header](actions/list-completed-process-instance-tasks-for-process-template-header.md) | read |  |
| [List Completed Process Instance Tasks for Process Template Task](actions/list-completed-process-instance-tasks-for-process-template-task.md) | read |  |
| [List Completed Process Instance Tasks for User](actions/list-completed-process-instance-tasks-for-user.md) | read |  |
| [List Past Due Process Instance Tasks](actions/list-past-due-process-instance-tasks.md) | read |  |
| [List Past Due Process Instance Tasks for Me](actions/list-past-due-process-instance-tasks-for-me.md) | read |  |
| [List Past Due Process Instance Tasks for User](actions/list-past-due-process-instance-tasks-for-user.md) | read |  |
| [List Past Due Process Instance Tasks for User Group](actions/list-past-due-process-instance-tasks-for-user-group.md) | read |  |
| [List Pending Process Instance Tasks](actions/list-pending-process-instance-tasks.md) | read |  |
| [List Pending Process Instance Tasks for Me](actions/list-pending-process-instance-tasks-for-me.md) | read |  |
| [List Pending Process Instance Tasks for Process Instance Header](actions/list-pending-process-instance-tasks-for-process-instance-header.md) | read |  |
| [List Pending Process Instance Tasks for Process Template Task](actions/list-pending-process-instance-tasks-for-process-template-task.md) | read |  |
| [List Pending Process Instance Tasks for User](actions/list-pending-process-instance-tasks-for-user.md) | read |  |
| [List Pending Process Instance Tasks for User Group](actions/list-pending-process-instance-tasks-for-user-group.md) | read |  |
| [List Process Instance Tasks](actions/list-process-instance-tasks.md) | read |  |
| [List Process Instance Tasks Due Today](actions/list-process-instance-tasks-due-today.md) | read |  |
| [List Process Instance Tasks Due Today for Me](actions/list-process-instance-tasks-due-today-for-me.md) | read |  |
| [List Process Instance Tasks Due Today for User](actions/list-process-instance-tasks-due-today-for-user.md) | read |  |
| [List Process Instance Tasks for Process Instance Header](actions/list-process-instance-tasks-for-process-instance-header.md) | read |  |
| [List Process Instance Tasks for Process Template Task](actions/list-process-instance-tasks-for-process-template-task.md) | read |  |
| [List Process Instance Tasks With Notes for Process Instance Header](actions/list-process-instance-tasks-with-notes-for-process-instance-header.md) | read |  |
| [List Process Instance Tasks With Process Instance Fields for Process Template Header](actions/list-process-instance-tasks-with-process-instance-fields-for-process-template-header.md) | read |  |
| [List Process Instance Tasks With Process Instance Fields for Process Template Task](actions/list-process-instance-tasks-with-process-instance-fields-for-process-template-task.md) | read |  |
| [List Public Pending Process Instance Tasks for Process Instance Header](actions/list-public-pending-process-instance-tasks-for-process-instance-header.md) | read |  |
| [Respond to Process Instance Task](actions/respond-to-process-instance-task.md) | create |  |
| [Respond to Process Instance Tasks](actions/respond-to-process-instance-tasks.md) | create |  |
| [Respond to Process Template Task for Process Instance Header](actions/respond-to-process-template-task-for-process-instance-header.md) | create |  |
| [Start Process Template Task for Process Instance Header](actions/start-process-template-task-for-process-instance-header.md) | create |  |
| [Update Process Instance Task](actions/update-process-instance-task.md) | update |  |
| [Update Process Instance Tasks](actions/update-process-instance-tasks.md) | update |  |

### Process Instance Task Checklist

| Action | Operation | Description |
| --- | --- | --- |
| [Count Completed Process Instance Task Checklists for Process Instance Task](actions/count-completed-process-instance-task-checklists-for-process-instance-task.md) | read |  |
| [Count Pending Process Instance Task Checklists for Process Instance Task](actions/count-pending-process-instance-task-checklists-for-process-instance-task.md) | read |  |
| [Count Process Instance Task Checklists for Process Instance Task](actions/count-process-instance-task-checklists-for-process-instance-task.md) | read |  |
| [Create Process Instance Task Checklist for Process Instance Task](actions/create-process-instance-task-checklist-for-process-instance-task.md) | create |  |
| [Delete Process Instance Task Checklist](actions/delete-process-instance-task-checklist.md) | delete |  |
| [Get Process Instance Task Checklist](actions/get-process-instance-task-checklist.md) | read |  |
| [List Completed Process Instance Task Checklists for Process Instance Task](actions/list-completed-process-instance-task-checklists-for-process-instance-task.md) | read |  |
| [List Process Instance Task Checklists for Process Instance Task](actions/list-process-instance-task-checklists-for-process-instance-task.md) | read |  |
| [List Process Instance Task Checklists for Process Template Task in Process Instance Header](actions/list-process-instance-task-checklists-for-process-template-task-in-process-instance-header.md) | read |  |
| [Update Process Instance Task Checklist](actions/update-process-instance-task-checklist.md) | update |  |
| [Update Process Instance Task Checklists for Process Instance Task](actions/update-process-instance-task-checklists-for-process-instance-task.md) | update |  |

### Process Instance Task Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Apply Tag for Process Instance Task](actions/apply-tag-for-process-instance-task.md) | update |  |
| [Get Tag for Process Instance Task](actions/get-tag-for-process-instance-task.md) | read |  |
| [List Process Instance Tasks for Tag](actions/list-process-instance-tasks-for-tag.md) | read |  |
| [List Tags for Process Instance Task](actions/list-tags-for-process-instance-task.md) | read |  |
| [Remove Tag for Process Instance Task](actions/remove-tag-for-process-instance-task.md) | delete |  |

### Process Template Connector

| Action | Operation | Description |
| --- | --- | --- |
| [Create Process Template Connector for Process Template Header](actions/create-process-template-connector-for-process-template-header.md) | create |  |
| [Delete Process Template Connector](actions/delete-process-template-connector.md) | delete |  |
| [Duplicate Process Template Connector into Process Template Header](actions/duplicate-process-template-connector-into-process-template-header.md) | create |  |
| [Get Diagram Link for Creates in Process Template Connectors in Process Template Header](actions/get-diagram-link-for-creates-in-process-template-connectors-in-process-template-header.md) | create |  |
| [Get Process Template Connector](actions/get-process-template-connector.md) | read |  |
| [Get Process Template Connector for Process Template Header](actions/get-process-template-connector-for-process-template-header.md) | read |  |
| [Update Process Template Connector](actions/update-process-template-connector.md) | update |  |

### Process Template Connector Field Mapping

| Action | Operation | Description |
| --- | --- | --- |
| [Create All Field Mapping for Process Template Connectors in Process Template Connector](actions/create-all-field-mapping-for-process-template-connectors-in-process-template-connector.md) | create |  |
| [Create Field Mapping for Process Template Connectors in Process Template Connector](actions/create-field-mapping-for-process-template-connectors-in-process-template-connector.md) | create |  |
| [Delete Field Mapping for Process Template Connectors](actions/delete-field-mapping-for-process-template-connectors.md) | delete |  |
| [Get Field Mapping for Process Template Connectors](actions/get-field-mapping-for-process-template-connectors.md) | read |  |
| [List Field Mappings for Process Template Connectors in Process Template Connector](actions/list-field-mappings-for-process-template-connectors-in-process-template-connector.md) | read |  |
| [Update Field Mapping for Process Template Connectors](actions/update-field-mapping-for-process-template-connectors.md) | update |  |

### Process Template Field

| Action | Operation | Description |
| --- | --- | --- |
| [Count Process Template Fields for Process Template Header](actions/count-process-template-fields-for-process-template-header.md) | read |  |
| [Create Process Template Field for Message in Process Template Header](actions/create-process-template-field-for-message-in-process-template-header.md) | create |  |
| [Create Process Template Field for Process Template Header](actions/create-process-template-field-for-process-template-header.md) | create |  |
| [Delete Process Template Field](actions/delete-process-template-field.md) | delete |  |
| [Delete Process Template Fields for Process Template Header](actions/delete-process-template-fields-for-process-template-header.md) | delete |  |
| [Duplicate Process Template Field](actions/duplicate-process-template-field.md) | create |  |
| [Get Custom Data Query Result As Text Value for Process Template Field](actions/get-custom-data-query-result-as-text-value-for-process-template-field.md) | read |  |
| [Get Process Template Field](actions/get-process-template-field.md) | read |  |
| [List Process Instance Fields For Bulk Edits for Process Template Header](actions/list-process-instance-fields-for-bulk-edits-for-process-template-header.md) | read |  |
| [List Process Instance Fields for Process Template Header](actions/list-process-instance-fields-for-process-template-header.md) | read |  |
| [List Process Instance Fields Start for Process Template Header](actions/list-process-instance-fields-start-for-process-template-header.md) | read |  |
| [List Process Template Fields As Text Values for Process Template Header](actions/list-process-template-fields-as-text-values-for-process-template-header.md) | read |  |
| [List Process Template Fields Date Fields Only for Process Template Header](actions/list-process-template-fields-date-fields-only-for-process-template-header.md) | read |  |
| [List Process Template Fields File Attachment Fields Only for Process Template Header](actions/list-process-template-fields-file-attachment-fields-only-for-process-template-header.md) | read |  |
| [List Process Template Fields for Process Template Field](actions/list-process-template-fields-for-process-template-field.md) | read |  |
| [List Process Template Fields for Process Template Header](actions/list-process-template-fields-for-process-template-header.md) | read |  |
| [List Process Template Fields For Table Views for Process Template Header](actions/list-process-template-fields-for-table-views-for-process-template-header.md) | read |  |
| [List Process Template Fields Instance Reference Fields Only for Process Template Header](actions/list-process-template-fields-instance-reference-fields-only-for-process-template-header.md) | read |  |
| [List Process Template Fields Process Table Discrete Fields Only for Process Template Header](actions/list-process-template-fields-process-table-discrete-fields-only-for-process-template-header.md) | read |  |
| [List Process Template Fields User Fields Only for Process Template Header](actions/list-process-template-fields-user-fields-only-for-process-template-header.md) | read |  |
| [Update Process Template Field](actions/update-process-template-field.md) | update |  |
| [Update Process Template Fields for Process Template Header](actions/update-process-template-fields-for-process-template-header.md) | update |  |

### Process Template Field File

| Action | Operation | Description |
| --- | --- | --- |
| [Apply File for Process Template Task](actions/apply-file-for-process-template-task.md) | update |  |
| [Create File for Process Template Field](actions/create-file-for-process-template-field.md) | create |  |
| [Create File for Process Template Header](actions/create-file-for-process-template-header.md) | create |  |
| [Create File for Process Template Task](actions/create-file-for-process-template-task.md) | create |  |
| [Get File for Process Template Field](actions/get-file-for-process-template-field.md) | read |  |
| [Get File for Process Template Header](actions/get-file-for-process-template-header.md) | read |  |
| [Get File for Process Template Task](actions/get-file-for-process-template-task.md) | read |  |
| [List Files for Process Instance Task](actions/list-files-for-process-instance-task.md) | read |  |
| [List Files for Process Template Field](actions/list-files-for-process-template-field.md) | read |  |
| [List Files for Process Template Header](actions/list-files-for-process-template-header.md) | read |  |
| [List Files for Process Template Headers](actions/list-files-for-process-template-headers.md) | read |  |
| [List Files for Process Template Task](actions/list-files-for-process-template-task.md) | read |  |
| [Remove File for Process Template Field](actions/remove-file-for-process-template-field.md) | delete |  |
| [Remove File for Process Template Header](actions/remove-file-for-process-template-header.md) | delete |  |
| [Remove File for Process Template Task](actions/remove-file-for-process-template-task.md) | delete |  |
| [Update File for Process Template Header](actions/update-file-for-process-template-header.md) | update |  |
| [Update File for Process Template Task](actions/update-file-for-process-template-task.md) | update |  |

### Process Template Field Option

| Action | Operation | Description |
| --- | --- | --- |
| [Count Process Template Field Options for Process Template Field](actions/count-process-template-field-options-for-process-template-field.md) | read |  |
| [Create Process Template Field Option for Process Template Field](actions/create-process-template-field-option-for-process-template-field.md) | create |  |
| [Delete Process Template Field Option](actions/delete-process-template-field-option.md) | delete |  |
| [Delete Process Template Field Options for Process Template Field](actions/delete-process-template-field-options-for-process-template-field.md) | delete |  |
| [Get Process Template Field Option](actions/get-process-template-field-option.md) | read |  |
| [List Process Template Field Options for Process Template Field](actions/list-process-template-field-options-for-process-template-field.md) | read |  |
| [List Process Template Field Options for Process Template Header](actions/list-process-template-field-options-for-process-template-header.md) | read |  |
| [Update Process Template Field Option](actions/update-process-template-field-option.md) | update |  |
| [Update Process Template Field Options for Process Template Field](actions/update-process-template-field-options-for-process-template-field.md) | update |  |

### Process Template Group

| Action | Operation | Description |
| --- | --- | --- |
| [Convert Process Template Groups IDs to Objects](actions/convert-process-template-groups-i-ds-to-objects.md) | read |  |
| [Count Process Template Groups](actions/count-process-template-groups.md) | read |  |
| [Create Process Template Group](actions/create-process-template-group.md) | create |  |
| [Delete Process Template Group](actions/delete-process-template-group.md) | delete |  |
| [Delete Process Template Groups](actions/delete-process-template-groups.md) | delete |  |
| [Get Process Template Group](actions/get-process-template-group.md) | read |  |
| [List Process Template Groups](actions/list-process-template-groups.md) | read |  |
| [Update Process Template Group](actions/update-process-template-group.md) | update |  |

### Process Template Header

| Action | Operation | Description |
| --- | --- | --- |
| [Convert Process Template Headers IDs to Objects](actions/convert-process-template-headers-i-ds-to-objects.md) | read |  |
| [Copy Process Template Header](actions/copy-process-template-header.md) | create |  |
| [Count Process Template Headers](actions/count-process-template-headers.md) | read |  |
| [Count Process Template Headers With Process Instance Header Pending](actions/count-process-template-headers-with-process-instance-header-pending.md) | read |  |
| [Create Process Template Header](actions/create-process-template-header.md) | create |  |
| [Delete Process Template Header](actions/delete-process-template-header.md) | delete |  |
| [Delete Process Template Headers](actions/delete-process-template-headers.md) | delete |  |
| [Export JSON for Process Template Header](actions/export-json-for-process-template-header.md) | read |  |
| [Get Diagram Builder for AI Agents in Process Template Header](actions/get-diagram-builder-for-ai-agents-in-process-template-header.md) | create |  |
| [Get Diagram for Defaults in Creates in Process Template Headers](actions/get-diagram-for-defaults-in-creates-in-process-template-headers.md) | create |  |
| [Get Process Template Header](actions/get-process-template-header.md) | read |  |
| [Get Process Template Header Import Knowledge Examples](actions/get-process-template-header-import-knowledge-examples.md) | create |  |
| [Get Scheduled AI Prompt for Creates in Process Template Headers](actions/get-scheduled-ai-prompt-for-creates-in-process-template-headers.md) | create |  |
| [Get Store Import for Process Template Header in Process Template Category](actions/get-store-import-for-process-template-header-in-process-template-category.md) | read |  |
| [Get Store Preview for Process Template Header in Process Template Category](actions/get-store-preview-for-process-template-header-in-process-template-category.md) | read |  |
| [Import JSON File for Process Template Header](actions/import-json-file-for-process-template-header.md) | create |  |
| [List Field Tokens for Independents in Process Template Headers](actions/list-field-tokens-for-independents-in-process-template-headers.md) | read |  |
| [List Field Tokens for Process Template Header](actions/list-field-tokens-for-process-template-header.md) | read |  |
| [List Process Template Headers](actions/list-process-template-headers.md) | read |  |
| [List Process Template Headers As Text Values](actions/list-process-template-headers-as-text-values.md) | read |  |
| [List Process Template Headers for Process Template Group](actions/list-process-template-headers-for-process-template-group.md) | read |  |
| [List Process Template Headers for Proxy Job](actions/list-process-template-headers-for-proxy-job.md) | read |  |
| [List Process Template Headers For Starting](actions/list-process-template-headers-for-starting.md) | read |  |
| [List Process Template Headers With Primary Document](actions/list-process-template-headers-with-primary-document.md) | read |  |
| [List Process Template Headers With Primary Document As Text Values](actions/list-process-template-headers-with-primary-document-as-text-values.md) | read |  |
| [List Process Template Headers With Primary Document For Starting](actions/list-process-template-headers-with-primary-document-for-starting.md) | read |  |
| [List Stores for Process Template Headers in Process Template Category](actions/list-stores-for-process-template-headers-in-process-template-category.md) | read |  |
| [List Work Schedules for Field Tokens in Process Template Header](actions/list-work-schedules-for-field-tokens-in-process-template-header.md) | read |  |
| [Start Process Template Header](actions/start-process-template-header.md) | create |  |
| [Store Purchase for Process Template Header for Process Template Category](actions/store-purchase-for-process-template-header-for-process-template-category.md) | create |  |
| [Update Process Template Header](actions/update-process-template-header.md) | update |  |

### Process Template Public Form

| Action | Operation | Description |
| --- | --- | --- |
| [Count Process Template Public Forms](actions/count-process-template-public-forms.md) | read |  |
| [Create Process Template Public Form for Process Template Header](actions/create-process-template-public-form-for-process-template-header.md) | create |  |
| [Delete Logo for Process Template Public Form](actions/delete-logo-for-process-template-public-form.md) | delete |  |
| [Delete Process Template Public Form](actions/delete-process-template-public-form.md) | delete |  |
| [Get Process Template Public Form](actions/get-process-template-public-form.md) | read |  |
| [Get Success Status for Process Instance Header in Process Template Public Form](actions/get-success-status-for-process-instance-header-in-process-template-public-form.md) | read |  |
| [List Process Instance Fields for Process Template Public Form](actions/list-process-instance-fields-for-process-template-public-form.md) | read |  |
| [List Process Template Public Forms for Process Template Header](actions/list-process-template-public-forms-for-process-template-header.md) | read |  |
| [Start Process Instance Header for Process Template Public Form](actions/start-process-instance-header-for-process-template-public-form.md) | create |  |
| [Update Logo for Process Template Public Form](actions/update-logo-for-process-template-public-form.md) | update |  |
| [Update Process Instance Fields for Process Template Public Form](actions/update-process-instance-fields-for-process-template-public-form.md) | update |  |
| [Update Process Template Public Form](actions/update-process-template-public-form.md) | update |  |

### Process Template Task

| Action | Operation | Description |
| --- | --- | --- |
| [Convert Process Template Tasks IDs to Objects](actions/convert-process-template-tasks-i-ds-to-objects.md) | read |  |
| [Count Unique Process Template Tasks for Process Template Header](actions/count-unique-process-template-tasks-for-process-template-header.md) | read |  |
| [Create Process Template Task for Process Template Header](actions/create-process-template-task-for-process-template-header.md) | create |  |
| [Delete Process Template Task](actions/delete-process-template-task.md) | delete |  |
| [Duplicate Process Template Task into Process Template Header](actions/duplicate-process-template-task-into-process-template-header.md) | create |  |
| [Get AI Agent Job for Process Template Task](actions/get-ai-agent-job-for-process-template-task.md) | read |  |
| [Get Process Template Task](actions/get-process-template-task.md) | read |  |
| [List Process Template Fields for Process Template Task](actions/list-process-template-fields-for-process-template-task.md) | read |  |
| [List Process Template Tasks](actions/list-process-template-tasks.md) | read |  |
| [List Process Template Tasks As Text Values for Process Template Header](actions/list-process-template-tasks-as-text-values-for-process-template-header.md) | read |  |
| [List Process Template Tasks for Process Template Header](actions/list-process-template-tasks-for-process-template-header.md) | read |  |
| [List Process Template Tasks for User](actions/list-process-template-tasks-for-user.md) | read |  |
| [Update Process Template Task](actions/update-process-template-task.md) | update |  |
| [Update Process Template Tasks](actions/update-process-template-tasks.md) | update |  |

### Process Template Task Checklist

| Action | Operation | Description |
| --- | --- | --- |
| [Create Process Template Task Checklist for Process Template Task](actions/create-process-template-task-checklist-for-process-template-task.md) | create |  |
| [Delete Process Template Task Checklist](actions/delete-process-template-task-checklist.md) | delete |  |
| [Delete Process Template Task Checklists for Process Template Task](actions/delete-process-template-task-checklists-for-process-template-task.md) | delete |  |
| [Get Process Template Task Checklist](actions/get-process-template-task-checklist.md) | read |  |
| [List Process Template Task Checklists for Process Template Header](actions/list-process-template-task-checklists-for-process-template-header.md) | read |  |
| [List Process Template Task Checklists for Process Template Task](actions/list-process-template-task-checklists-for-process-template-task.md) | read |  |
| [Update Process Template Task Checklist](actions/update-process-template-task-checklist.md) | update |  |
| [Update Process Template Task Checklists for Process Template Task](actions/update-process-template-task-checklists-for-process-template-task.md) | update |  |

### Process Template Task Response

| Action | Operation | Description |
| --- | --- | --- |
| [Count Unique Process Template Task Responses for Process Template Header](actions/count-unique-process-template-task-responses-for-process-template-header.md) | read |  |
| [Create Process Template Task Response for Process Template Header](actions/create-process-template-task-response-for-process-template-header.md) | create |  |
| [Delete Process Template Task Response](actions/delete-process-template-task-response.md) | delete |  |
| [Duplicate Process Template Task Response into Process Template Header](actions/duplicate-process-template-task-response-into-process-template-header.md) | create |  |
| [Get Process Template Task Response](actions/get-process-template-task-response.md) | read |  |
| [List Non Neutral Process Template Task Responses](actions/list-non-neutral-process-template-task-responses.md) | read |  |
| [List Unique Non Neutral Process Template Task Responses for Process Template Header](actions/list-unique-non-neutral-process-template-task-responses-for-process-template-header.md) | read |  |
| [List Unique Process Template Task Responses for Process Template Header](actions/list-unique-process-template-task-responses-for-process-template-header.md) | read |  |
| [Update Process Template Task Response](actions/update-process-template-task-response.md) | update |  |

### Process Template Task Tag Assignment

| Action | Operation | Description |
| --- | --- | --- |
| [Apply Tag for Process Template Task](actions/apply-tag-for-process-template-task.md) | update |  |
| [Get Tag for Process Template Task](actions/get-tag-for-process-template-task.md) | read |  |
| [List Process Template Tasks for Tag](actions/list-process-template-tasks-for-tag.md) | read |  |
| [List Tags for Process Template Task](actions/list-tags-for-process-template-task.md) | read |  |
| [Remove Tag for Process Template Task](actions/remove-tag-for-process-template-task.md) | delete |  |

### Process Template Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Process Template Webhook for Process Template Header](actions/create-process-template-webhook-for-process-template-header.md) | create |  |
| [Delete Process Template Webhook](actions/delete-process-template-webhook.md) | delete |  |
| [Get Process Template Webhook](actions/get-process-template-webhook.md) | read |  |
| [List Process Template Webhooks for Process Template Header](actions/list-process-template-webhooks-for-process-template-header.md) | read |  |
| [Start Process Instance Header for Process Template Webhook](actions/start-process-instance-header-for-process-template-webhook.md) | create |  |
| [Update Process Template Webhook](actions/update-process-template-webhook.md) | update |  |

### Process Template Webhook Field Mapping

| Action | Operation | Description |
| --- | --- | --- |
| [Create Field Mapping for Process Template Webhooks in Process Template Webhook](actions/create-field-mapping-for-process-template-webhooks-in-process-template-webhook.md) | create |  |
| [Delete Field Mapping for Process Template Webhooks](actions/delete-field-mapping-for-process-template-webhooks.md) | delete |  |
| [Get Field Mapping for Process Template Webhooks](actions/get-field-mapping-for-process-template-webhooks.md) | read |  |
| [Get Field Mapping for Process Template Webhooks in Process Template Field in Process Template Webhook](actions/get-field-mapping-for-process-template-webhooks-in-process-template-field-in-process-template-webhook.md) | read |  |
| [List Field Mappings for Process Template Webhooks in Process Template Webhook](actions/list-field-mappings-for-process-template-webhooks-in-process-template-webhook.md) | read |  |
| [Search Field Mappings for Process Template Webhooks in Process Template Webhook](actions/search-field-mappings-for-process-template-webhooks-in-process-template-webhook.md) | read |  |
| [Update Field Mapping for Process Template Webhooks](actions/update-field-mapping-for-process-template-webhooks.md) | update |  |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [Count Process Instance Task Report Series Past Due Grouped By Process Template Task for Process Template Header](actions/count-process-instance-task-report-series-past-due-grouped-by-process-template-task-for-process-template-header.md) | read |  |
| [Count Process Instance Task Report Series Past Due Grouped By User for Process Template Header](actions/count-process-instance-task-report-series-past-due-grouped-by-user-for-process-template-header.md) | read |  |
| [Count Process Instance Task Report Series Past Due Grouped By User for Process Template Task](actions/count-process-instance-task-report-series-past-due-grouped-by-user-for-process-template-task.md) | read |  |
| [Count Process Instance Task Report Series Pending Grouped By Process Template Task for Process Template Header](actions/count-process-instance-task-report-series-pending-grouped-by-process-template-task-for-process-template-header.md) | read |  |
| [Count Process Instance Task Report Series Pending Grouped By User for Process Template Header](actions/count-process-instance-task-report-series-pending-grouped-by-user-for-process-template-header.md) | read |  |
| [Count Process Instance Task Report Series Pending Grouped By User for Process Template Task](actions/count-process-instance-task-report-series-pending-grouped-by-user-for-process-template-task.md) | read |  |
| [List Process Instance Header Report Series Created Grouped By Day for Process Template Header](actions/list-process-instance-header-report-series-created-grouped-by-day-for-process-template-header.md) | read |  |
| [List Process Instance Header Report Series Grouped By Assigned To Full Name](actions/list-process-instance-header-report-series-grouped-by-assigned-to-full-name.md) | read |  |
| [List Process Instance Header Report Series Grouped By Completed Day](actions/list-process-instance-header-report-series-grouped-by-completed-day.md) | read |  |
| [List Process Instance Header Report Series Grouped By Completed Month](actions/list-process-instance-header-report-series-grouped-by-completed-month.md) | read |  |
| [List Process Instance Header Report Series Grouped By Instance Age Minutes](actions/list-process-instance-header-report-series-grouped-by-instance-age-minutes.md) | read |  |
| [List Process Instance Header Report Series Grouped By Instance Average Completion Minutes](actions/list-process-instance-header-report-series-grouped-by-instance-average-completion-minutes.md) | read |  |
| [List Process Instance Header Report Series Grouped By Pending Task Name](actions/list-process-instance-header-report-series-grouped-by-pending-task-name.md) | read |  |
| [List Process Instance Header Report Series Grouped By Process Template Field Value](actions/list-process-instance-header-report-series-grouped-by-process-template-field-value.md) | read |  |
| [List Process Instance Header Report Series Grouped By Started Day](actions/list-process-instance-header-report-series-grouped-by-started-day.md) | read |  |
| [List Process Instance Header Report Series Grouped By Started Month](actions/list-process-instance-header-report-series-grouped-by-started-month.md) | read |  |
| [List Process Instance Header Report Series Past Due Grouped By Process Template Header](actions/list-process-instance-header-report-series-past-due-grouped-by-process-template-header.md) | read |  |
| [List Process Instance Header Report Series Past Due Grouped By Process Template Header for User Group](actions/list-process-instance-header-report-series-past-due-grouped-by-process-template-header-for-user-group.md) | read |  |
| [List Process Instance Header Report Series Past Due Grouped By User for Process Template Group](actions/list-process-instance-header-report-series-past-due-grouped-by-user-for-process-template-group.md) | read |  |
| [List Process Instance Header Report Series Past Due Grouped By User for Process Template Header](actions/list-process-instance-header-report-series-past-due-grouped-by-user-for-process-template-header.md) | read |  |
| [List Process Instance Header Report Series Pending Grouped By Process Template Header](actions/list-process-instance-header-report-series-pending-grouped-by-process-template-header.md) | read |  |
| [List Process Instance Header Report Series Pending Grouped By Process Template Header for User Group](actions/list-process-instance-header-report-series-pending-grouped-by-process-template-header-for-user-group.md) | read |  |
| [List Process Instance Header Report Series Pending Grouped By User for Process Template Group](actions/list-process-instance-header-report-series-pending-grouped-by-user-for-process-template-group.md) | read |  |
| [List Process Instance Header Report Series Pending Grouped By User for Process Template Header](actions/list-process-instance-header-report-series-pending-grouped-by-user-for-process-template-header.md) | read |  |
| [List Process Instance Task Report Series Average Age Grouped By Process Template Task for Process Template Header](actions/list-process-instance-task-report-series-average-age-grouped-by-process-template-task-for-process-template-header.md) | read |  |
| [List Process Instance Task Report Series Average Age Grouped By User for Process Template Task](actions/list-process-instance-task-report-series-average-age-grouped-by-user-for-process-template-task.md) | read |  |
| [List Process Instance Task Report Series Average Duration Grouped By Process Template Task for Process Template Header](actions/list-process-instance-task-report-series-average-duration-grouped-by-process-template-task-for-process-template-header.md) | read |  |
| [List Process Instance Task Report Series Average Duration Grouped By User for Process Template Task](actions/list-process-instance-task-report-series-average-duration-grouped-by-user-for-process-template-task.md) | read |  |
| [List Process Instance Task Report Series Average Duration Grouped By User for User Group](actions/list-process-instance-task-report-series-average-duration-grouped-by-user-for-user-group.md) | read |  |
| [List Process Instance Task Report Series Backlog Time Grouped By User for User Group](actions/list-process-instance-task-report-series-backlog-time-grouped-by-user-for-user-group.md) | read |  |
| [List Process Instance Task Report Series Grouped By Assigned To Full Name](actions/list-process-instance-task-report-series-grouped-by-assigned-to-full-name.md) | read |  |
| [List Process Instance Task Report Series Grouped By Canceled By Full Name](actions/list-process-instance-task-report-series-grouped-by-canceled-by-full-name.md) | read |  |
| [List Process Instance Task Report Series Grouped By Completed By Full Name](actions/list-process-instance-task-report-series-grouped-by-completed-by-full-name.md) | read |  |
| [List Process Instance Task Report Series Grouped By Completed Day](actions/list-process-instance-task-report-series-grouped-by-completed-day.md) | read |  |
| [List Process Instance Task Report Series Grouped By Completed Month](actions/list-process-instance-task-report-series-grouped-by-completed-month.md) | read |  |
| [List Process Instance Task Report Series Grouped By Process Template Response Name](actions/list-process-instance-task-report-series-grouped-by-process-template-response-name.md) | read |  |
| [List Process Instance Task Report Series Grouped By Process Template Task Name](actions/list-process-instance-task-report-series-grouped-by-process-template-task-name.md) | read |  |
| [List Process Instance Task Report Series Grouped By Task Average Completion Minutes](actions/list-process-instance-task-report-series-grouped-by-task-average-completion-minutes.md) | read |  |
| [List Process Instance Task Report Series Grouped By User Average Completion Minutes](actions/list-process-instance-task-report-series-grouped-by-user-average-completion-minutes.md) | read |  |
| [List Process Instance Task Report Series Grouped By User Average Pending Age Minutes](actions/list-process-instance-task-report-series-grouped-by-user-average-pending-age-minutes.md) | read |  |
| [List Process Instance Task Report Series Max Age Grouped By Process Template Task for Process Template Header](actions/list-process-instance-task-report-series-max-age-grouped-by-process-template-task-for-process-template-header.md) | read |  |
| [List Process Instance Task Report Series Max Age Grouped By User for Process Template Task](actions/list-process-instance-task-report-series-max-age-grouped-by-user-for-process-template-task.md) | read |  |
| [List Process Instance Task Report Series Past Due Grouped By User for User Group](actions/list-process-instance-task-report-series-past-due-grouped-by-user-for-user-group.md) | read |  |
| [List Process Instance Task Report Series Pending Grouped By User for User Group](actions/list-process-instance-task-report-series-pending-grouped-by-user-for-user-group.md) | read |  |
| [List Process Template Task Response Report Series Percent Grouped By Process Template Task Response for Process Template Task](actions/list-process-template-task-response-report-series-percent-grouped-by-process-template-task-response-for-process-template-task.md) | read |  |
| [List Today Report Series Grouped By Process Instance Header for User](actions/list-today-report-series-grouped-by-process-instance-header-for-user.md) | read |  |
| [List Today Report Series Grouped By User for Process Instance Header](actions/list-today-report-series-grouped-by-user-for-process-instance-header.md) | read |  |
| [List Weekly Time Report Series Grouped By Process Instance Header for User](actions/list-weekly-time-report-series-grouped-by-process-instance-header-for-user.md) | read |  |
| [List Weekly Time Report Series Grouped By User for Process Instance Header](actions/list-weekly-time-report-series-grouped-by-user-for-process-instance-header.md) | read |  |

### Session Token

| Action | Operation | Description |
| --- | --- | --- |
| [Create API Token for Me](actions/create-api-token-for-me.md) | create |  |
| [Create API Token for Proxy](actions/create-api-token-for-proxy.md) | create |  |
| [Create Mobile App Token for Me in Private Users](actions/create-mobile-app-token-for-me-in-private-users.md) | create |  |
| [Create Private File Access Token for Me in Private Users](actions/create-private-file-access-token-for-me-in-private-users.md) | create |  |
| [Create Public Table Token for Process Template Header](actions/create-public-table-token-for-process-template-header.md) | create |  |
| [Create Start Email for Process Template Header](actions/create-start-email-for-process-template-header.md) | create |  |
| [Delete API Token for Me](actions/delete-api-token-for-me.md) | delete |  |
| [Delete API Token for Proxy](actions/delete-api-token-for-proxy.md) | delete |  |
| [Delete Public Table Token for Process Template Header](actions/delete-public-table-token-for-process-template-header.md) | delete |  |
| [Delete Start Email for Process Template Header](actions/delete-start-email-for-process-template-header.md) | delete |  |
| [Get One Time App Linkup Code](actions/get-one-time-app-linkup-code.md) | create |  |
| [Get Public Milestone Access Token for Process Instance Header](actions/get-public-milestone-access-token-for-process-instance-header.md) | read |  |
| [List API Tokens for Me](actions/list-api-tokens-for-me.md) | read |  |
| [List API Tokens for Proxy](actions/list-api-tokens-for-proxy.md) | read |  |
| [List Public Table Tokens for Process Template Header](actions/list-public-table-tokens-for-process-template-header.md) | read |  |
| [List Start Emails for Process Template Header](actions/list-start-emails-for-process-template-header.md) | read |  |

### Sms

| Action | Operation | Description |
| --- | --- | --- |
| [Count SMS](actions/count-sms.md) | read |  |
| [Get SMS](actions/get-sms.md) | read |  |
| [List SMS](actions/list-sms.md) | read |  |

### Standard Operation Procedure Template

| Action | Operation | Description |
| --- | --- | --- |
| [Convert Standard Operation Procedure Templates IDs to Objects](actions/convert-standard-operation-procedure-templates-i-ds-to-objects.md) | read |  |
| [Create Standard Operation Procedure Template](actions/create-standard-operation-procedure-template.md) | create |  |
| [Delete Standard Operation Procedure Template](actions/delete-standard-operation-procedure-template.md) | delete |  |
| [Delete Standard Operation Procedure Templates](actions/delete-standard-operation-procedure-templates.md) | delete |  |
| [Get Process Template Header for Applies in Standard Operation Procedure Template](actions/get-process-template-header-for-applies-in-standard-operation-procedure-template.md) | read |  |
| [Get Standard Operation Procedure Template](actions/get-standard-operation-procedure-template.md) | read |  |
| [List Standard Operation Procedure Templates](actions/list-standard-operation-procedure-templates.md) | read |  |
| [Update Standard Operation Procedure Template](actions/update-standard-operation-procedure-template.md) | update |  |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Convert Tags IDs to Objects](actions/convert-tags-i-ds-to-objects.md) | read |  |
| [Count Tags](actions/count-tags.md) | read |  |
| [Create Tag](actions/create-tag.md) | create |  |
| [Delete Tag](actions/delete-tag.md) | delete |  |
| [Delete Tags](actions/delete-tags.md) | delete |  |
| [Get Tag](actions/get-tag.md) | read |  |
| [List Tags](actions/list-tags.md) | read |  |
| [Update Tag](actions/update-tag.md) | update |  |

### Text Block

| Action | Operation | Description |
| --- | --- | --- |
| [Convert Text Blocks IDs to Objects](actions/convert-text-blocks-i-ds-to-objects.md) | read |  |
| [Create Text Block](actions/create-text-block.md) | create |  |
| [Delete Text Block](actions/delete-text-block.md) | delete |  |
| [Delete Text Blocks](actions/delete-text-blocks.md) | delete |  |
| [Get Text Block](actions/get-text-block.md) | read |  |
| [List Text Blocks](actions/list-text-blocks.md) | read |  |
| [Update Text Block](actions/update-text-block.md) | update |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Convert Users IDs to Objects](actions/convert-users-i-ds-to-objects.md) | read |  |
| [Count Users](actions/count-users.md) | read |  |
| [Create User](actions/create-user.md) | create |  |
| [Delete Profile Picture for User](actions/delete-profile-picture-for-user.md) | delete |  |
| [Delete User](actions/delete-user.md) | delete |  |
| [Delete Users](actions/delete-users.md) | delete |  |
| [Get UI Context for Me](actions/get-ui-context-for-me.md) | read |  |
| [Get User](actions/get-user.md) | read |  |
| [Get User Me](actions/get-user-me.md) | read |  |
| [Initiate Password Change for User](actions/initiate-password-change-for-user.md) | create |  |
| [List Users](actions/list-users.md) | read |  |
| [List Users As Text Values](actions/list-users-as-text-values.md) | read |  |
| [Update Profile Picture for User](actions/update-profile-picture-for-user.md) | update |  |
| [Update User](actions/update-user.md) | update |  |

### User Custom Field Value

| Action | Operation | Description |
| --- | --- | --- |
| [Count User Custom Field Values for User](actions/count-user-custom-field-values-for-user.md) | read |  |
| [Create User Custom Field Value for User](actions/create-user-custom-field-value-for-user.md) | create |  |
| [Delete User Custom Field Value](actions/delete-user-custom-field-value.md) | delete |  |
| [Get User Custom Field Value](actions/get-user-custom-field-value.md) | read |  |
| [Get User Custom Field Value for User Custom Field in User](actions/get-user-custom-field-value-for-user-custom-field-in-user.md) | read |  |
| [List User Custom Field Values for User](actions/list-user-custom-field-values-for-user.md) | read |  |
| [List User Custom Field Values for User Custom Field](actions/list-user-custom-field-values-for-user-custom-field.md) | read |  |
| [Refresh User Custom Field Values for User](actions/refresh-user-custom-field-values-for-user.md) | update |  |
| [Search User Custom Field Values for User](actions/search-user-custom-field-values-for-user.md) | read |  |
| [Update User Custom Field Value](actions/update-user-custom-field-value.md) | update |  |

### User Customer Field

| Action | Operation | Description |
| --- | --- | --- |
| [Count User Custom Fields](actions/count-user-custom-fields.md) | read |  |
| [Create User Custom Field](actions/create-user-custom-field.md) | create |  |
| [Delete User Custom Field](actions/delete-user-custom-field.md) | delete |  |
| [Delete User Custom Fields](actions/delete-user-custom-fields.md) | delete |  |
| [Get User Custom Field](actions/get-user-custom-field.md) | read |  |
| [List User Custom Fields](actions/list-user-custom-fields.md) | read |  |
| [Update User Custom Field](actions/update-user-custom-field.md) | update |  |
| [Update User Custom Fields](actions/update-user-custom-fields.md) | update |  |

### User Favorite

| Action | Operation | Description |
| --- | --- | --- |
| [Create User Favorite for Me](actions/create-user-favorite-for-me.md) | create |  |
| [Delete User Favorite for Me](actions/delete-user-favorite-for-me.md) | delete |  |
| [Get User Favorite for Me](actions/get-user-favorite-for-me.md) | read |  |
| [List User Favorites for Me](actions/list-user-favorites-for-me.md) | read |  |
| [Update User Favorite for Me](actions/update-user-favorite-for-me.md) | update |  |
| [Update User Favorites for Me](actions/update-user-favorites-for-me.md) | update |  |

### User Group

| Action | Operation | Description |
| --- | --- | --- |
| [Convert User Groups IDs to Objects](actions/convert-user-groups-i-ds-to-objects.md) | read |  |
| [Count User Groups](actions/count-user-groups.md) | read |  |
| [Create User Group](actions/create-user-group.md) | create |  |
| [Delete User Group](actions/delete-user-group.md) | delete |  |
| [Delete User Groups](actions/delete-user-groups.md) | delete |  |
| [Get User Group](actions/get-user-group.md) | read |  |
| [List User Groups](actions/list-user-groups.md) | read |  |
| [List User Groups As Text Values](actions/list-user-groups-as-text-values.md) | read |  |
| [Update User Group](actions/update-user-group.md) | update |  |

### User Group Assignment

| Action | Operation | Description |
| --- | --- | --- |
| [Count Users for User Group](actions/count-users-for-user-group.md) | read |  |
| [Get Add User for User Group](actions/get-add-user-for-user-group.md) | create |  |
| [Get Add User Group for User](actions/get-add-user-group-for-user.md) | create |  |
| [Get Remove User for User Group](actions/get-remove-user-for-user-group.md) | create |  |
| [Get Remove User Group for User](actions/get-remove-user-group-for-user.md) | create |  |
| [Get User for User Group](actions/get-user-for-user-group.md) | read |  |
| [List User Group Users As Text Values](actions/list-user-group-users-as-text-values.md) | read |  |
| [List User Groups for User](actions/list-user-groups-for-user.md) | read |  |
| [List Users for User Group](actions/list-users-for-user-group.md) | read |  |

### Work Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [Count Work Schedules](actions/count-work-schedules.md) | read |  |
| [Create Work Schedule](actions/create-work-schedule.md) | create |  |
| [Delete Work Schedule](actions/delete-work-schedule.md) | delete |  |
| [Delete Work Schedules](actions/delete-work-schedules.md) | delete |  |
| [Get Work Schedule](actions/get-work-schedule.md) | read |  |
| [List Work Schedules](actions/list-work-schedules.md) | read |  |
| [Update Work Schedule](actions/update-work-schedule.md) | update |  |

