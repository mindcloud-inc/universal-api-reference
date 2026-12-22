# <img src="https://images.mindcloud.co/apps/icons/images-1_1775497307230.png" alt="xMatters logo" width="28" height="28"> xMatters: Universal API

Manage incidents, alerts, people, and on-call schedules

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/xMatters/latest
- **Category:** IT Operations / IT Service Management
- **Actions:** 164
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.xmatters.com
- **Vendor API docs:** https://help.xmatters.com/xmapi/index.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get People](actions/get-people.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xMatters/actions/get-people/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (164)

### Annotation

| Action | Operation | Description |
| --- | --- | --- |
| [Add a comment to an event](actions/add-a-comment-to-an-event.md) | create | Adds a comment to an event in your xMatters instance. |
| [Get an event annotation](actions/get-an-event-annotation.md) | read | Retrieves an event annotation from your xMatters instance. |
| [Get event annotations](actions/get-event-annotations.md) | read | Retrieves event annotations from your xMatters instance. |

### Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [Get a scenario attachment](actions/get-a-scenario-attachment.md) | read | Retrieves a scenario attachment from your xMatters instance. |
| [Get a scheduled message attachment](actions/get-a-scheduled-message-attachment.md) | read | Retrieves a scheduled message attachment from your xMatters instance. |
| [Get an event attachment](actions/get-an-event-attachment.md) | read | Retrieves an event attachment from your xMatters instance. |
| [Upload an attachment](actions/upload-an-attachment.md) | create | Uploads an attachment to your xMatters instance. |
| [Upload attachment to a scenario](actions/upload-attachment-to-a-scenario.md) | create | Uploads attachment to a scenario to your xMatters instance. |

### Audit

| Action | Operation | Description |
| --- | --- | --- |
| [Get event audit information](actions/get-event-audit-information.md) | read | Retrieves event audit information from your xMatters instance. |

### Change

| Action | Operation | Description |
| --- | --- | --- |
| [Create a change record](actions/create-a-change-record.md) | create | Creates a change record in your xMatters instance. |
| [Get a change](actions/get-a-change.md) | read | Retrieves a change from your xMatters instance. |
| [Get changes](actions/get-changes.md) | read | Retrieves changes from your xMatters instance. |

### Conference Bridge

| Action | Operation | Description |
| --- | --- | --- |
| [Create an external conference bridge](actions/create-an-external-conference-bridge.md) | create | Creates an external conference bridge in your xMatters instance. |
| [Delete a conference bridge](actions/delete-a-conference-bridge.md) | delete | Deletes a conference bridge from your xMatters instance. |
| [Get a conference bridge](actions/get-a-conference-bridge.md) | read | Retrieves a conference bridge from your xMatters instance. |
| [Get conference bridges](actions/get-conference-bridges.md) | read | Retrieves conference bridges from your xMatters instance. |
| [Modify a conference bridge](actions/modify-a-conference-bridge.md) | update | Updates a conference bridge in your xMatters instance. |

### Constant

| Action | Operation | Description |
| --- | --- | --- |
| [Create a plan constant](actions/create-a-plan-constant.md) | create | Creates a plan constant in your xMatters instance. |
| [Delete a plan constant](actions/delete-a-plan-constant.md) | delete | Deletes a plan constant from your xMatters instance. |
| [Get plan constants](actions/get-plan-constants.md) | read | Retrieves plan constants from your xMatters instance. |
| [Modify a plan constant](actions/modify-a-plan-constant.md) | update | Updates a plan constant in your xMatters instance. |

### Device

| Action | Operation | Description |
| --- | --- | --- |
| [Create a device](actions/create-a-device.md) | create | Creates a device in your xMatters instance. |
| [Delete a device](actions/delete-a-device.md) | delete | Deletes a device from your xMatters instance. |
| [Get a device](actions/get-a-device.md) | read | Retrieves a device from your xMatters instance. |
| [Get a person's devices](actions/get-a-person-s-devices.md) | read | Retrieves a person's devices from your xMatters instance. |
| [Get devices](actions/get-devices.md) | read | Retrieves devices from your xMatters instance. |
| [Modify a device](actions/modify-a-device.md) | update | Updates a device in your xMatters instance. |

### Device Name

| Action | Operation | Description |
| --- | --- | --- |
| [Create a device name](actions/create-a-device-name.md) | create | Creates a device name in your xMatters instance. |
| [Delete a device name](actions/delete-a-device-name.md) | delete | Deletes a device name from your xMatters instance. |
| [Get device names](actions/get-device-names.md) | read | Retrieves device names from your xMatters instance. |
| [Modify a device name](actions/modify-a-device-name.md) | update | Updates a device name in your xMatters instance. |

### Device Type

| Action | Operation | Description |
| --- | --- | --- |
| [Get device types](actions/get-device-types.md) | read | Retrieves device types from your xMatters instance. |

### Endpoint

| Action | Operation | Description |
| --- | --- | --- |
| [Create plan endpoint](actions/create-plan-endpoint.md) | create | Creates plan endpoint in your xMatters instance. |
| [Delete a plan endpoint](actions/delete-a-plan-endpoint.md) | delete | Deletes a plan endpoint from your xMatters instance. |
| [Get plan endpoints](actions/get-plan-endpoints.md) | read | Retrieves plan endpoints from your xMatters instance. |
| [Modify a plan endpoint](actions/modify-a-plan-endpoint.md) | update | Updates a plan endpoint in your xMatters instance. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Change the status of an event](actions/change-the-status-of-an-event.md) | update | Changes the status of an event in your xMatters instance. |
| [Get an event](actions/get-an-event.md) | read | Retrieves an event from your xMatters instance. |
| [Get events](actions/get-events.md) | read | Retrieves events from your xMatters instance. |

### Event Suppression

| Action | Operation | Description |
| --- | --- | --- |
| [Get suppressed events](actions/get-suppressed-events.md) | read | Retrieves suppressed events from your xMatters instance. |

### Exclusion

| Action | Operation | Description |
| --- | --- | --- |
| [Get deleted shift occurrences](actions/get-deleted-shift-occurrences.md) | read | Retrieves deleted shift occurrences from your xMatters instance. |

### Form

| Action | Operation | Description |
| --- | --- | --- |
| [Create a plan form](actions/create-a-plan-form.md) | create | Creates a plan form in your xMatters instance. |
| [Get a form in a plan](actions/get-a-form-in-a-plan.md) | read | Retrieves a form in a plan from your xMatters instance. |
| [Get forms](actions/get-forms.md) | read | Retrieves forms from your xMatters instance. |
| [Get forms in a plan](actions/get-forms-in-a-plan.md) | read | Retrieves forms in a plan from your xMatters instance. |
| [Modify a plan form](actions/modify-a-plan-form.md) | update | Updates a plan form in your xMatters instance. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create a group](actions/create-a-group.md) | create | Creates a group in your xMatters instance. |
| [Delete a group](actions/delete-a-group.md) | delete | Deletes a group from your xMatters instance. |
| [Get a group](actions/get-a-group.md) | read | Retrieves a group from your xMatters instance. |
| [Get groups](actions/get-groups.md) | read | Retrieves groups from your xMatters instance. |
| [Modify a group](actions/modify-a-group.md) | update | Updates a group in your xMatters instance. |

### Group Membership

| Action | Operation | Description |
| --- | --- | --- |
| [Get a person's groups](actions/get-a-person-s-groups.md) | read | Retrieves a person's groups from your xMatters instance. |

### Import

| Action | Operation | Description |
| --- | --- | --- |
| [Get an import job](actions/get-an-import-job.md) | read | Retrieves an import job from your xMatters instance. |
| [Get import jobs](actions/get-import-jobs.md) | read | Retrieves import jobs from your xMatters instance. |

### Import Message

| Action | Operation | Description |
| --- | --- | --- |
| [Get import job messages](actions/get-import-job-messages.md) | read | Retrieves import job messages from your xMatters instance. |

### Incident

| Action | Operation | Description |
| --- | --- | --- |
| [Create an incident](actions/create-an-incident.md) | create | Creates an incident in your xMatters instance. |
| [Get an incident](actions/get-an-incident.md) | read | Retrieves an incident from your xMatters instance. |
| [Get incidents](actions/get-incidents.md) | read | Retrieves incidents from your xMatters instance. |
| [Modify an incident](actions/modify-an-incident.md) | update | Updates an incident in your xMatters instance. |

### Integration

| Action | Operation | Description |
| --- | --- | --- |
| [Create an integration](actions/create-an-integration.md) | create | Creates an integration in your xMatters instance. |
| [Delete an integration](actions/delete-an-integration.md) | delete | Deletes an integration from your xMatters instance. |
| [Get an integration](actions/get-an-integration.md) | read | Retrieves an integration from your xMatters instance. |
| [Get integrations](actions/get-integrations.md) | read | Retrieves integrations from your xMatters instance. |
| [Modify an Integration](actions/modify-an-integration.md) | update | Updates an Integration in your xMatters instance. |

### License Quota

| Action | Operation | Description |
| --- | --- | --- |
| [Get group license quotas](actions/get-group-license-quotas.md) | read | Retrieves group license quotas from your xMatters instance. |
| [Get user license quotas](actions/get-user-license-quotas.md) | read | Retrieves user license quotas from your xMatters instance. |

### Log

| Action | Operation | Description |
| --- | --- | --- |
| [Get integration logs](actions/get-integration-logs.md) | read | Retrieves integration logs from your xMatters instance. |

### Member

| Action | Operation | Description |
| --- | --- | --- |
| [Add a member to a shift](actions/add-a-member-to-a-shift.md) | create | Adds a member to a shift in your xMatters instance. |
| [Add a member to the group](actions/add-a-member-to-the-group.md) | create | Adds a member to the group in your xMatters instance. |
| [Get group members](actions/get-group-members.md) | read | Retrieves group members from your xMatters instance. |
| [Get members in a shift](actions/get-members-in-a-shift.md) | read | Retrieves members in a shift from your xMatters instance. |
| [Remove a member from the group](actions/remove-a-member-from-the-group.md) | delete | Removes a member from the group from your xMatters instance. |

### Message Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create form message templates](actions/create-form-message-templates.md) | create | Creates form message templates in your xMatters instance. |
| [Modify a form message template](actions/modify-a-form-message-template.md) | update | Updates a form message template in your xMatters instance. |

### Occurrence

| Action | Operation | Description |
| --- | --- | --- |
| [Get shift occurrences](actions/get-shift-occurrences.md) | read | Retrieves shift occurrences from your xMatters instance. |
| [Restore deleted shift occurrences](actions/restore-deleted-shift-occurrences.md) | create | Restores deleted shift occurrences in your xMatters instance. |

### On Call

| Action | Operation | Description |
| --- | --- | --- |
| [Get on-call summary](actions/get-on-call-summary.md) | read | Retrieves on-call summary from your xMatters instance. |
| [Get who is on call](actions/get-who-is-on-call.md) | read | Retrieves who is on call from your xMatters instance. |

### Person

| Action | Operation | Description |
| --- | --- | --- |
| [Create a person](actions/create-a-person.md) | create | Creates a person in your xMatters instance. |
| [Delete a person](actions/delete-a-person.md) | delete | Deletes a person from your xMatters instance. |
| [Get a person (by id)](actions/get-a-person-by-id.md) | read | Retrieves a person by ID from your xMatters instance. |
| [Get People](actions/get-people.md) | read | Retrieves people from your xMatters instance. |
| [Modify a person](actions/modify-a-person.md) | update | Updates a person in your xMatters instance. |

### Plan

| Action | Operation | Description |
| --- | --- | --- |
| [Create a communication plan](actions/create-a-communication-plan.md) | create | Creates a communication plan in your xMatters instance. |
| [Delete a plan](actions/delete-a-plan.md) | delete | Deletes a plan from your xMatters instance. |
| [Get a communication plan](actions/get-a-communication-plan.md) | read | Retrieves a communication plan from your xMatters instance. |
| [Get communication plans](actions/get-communication-plans.md) | read | Retrieves communication plans from your xMatters instance. |
| [Modify communication plan](actions/modify-communication-plan.md) | update | Updates communication plan in your xMatters instance. |

### Property Definition

| Action | Operation | Description |
| --- | --- | --- |
| [Create plan properties](actions/create-plan-properties.md) | create | Creates plan properties in your xMatters instance. |
| [Get plan properties](actions/get-plan-properties.md) | read | Retrieves plan properties from your xMatters instance. |
| [Modify plan properties](actions/modify-plan-properties.md) | update | Updates plan properties in your xMatters instance. |

### Recipient

| Action | Operation | Description |
| --- | --- | --- |
| [Get a group's recipients](actions/get-a-group-s-recipients.md) | read | Retrieves a group's recipients from your xMatters instance. |
| [Update form recipients](actions/update-form-recipients.md) | update | Updates form recipients in your xMatters instance. |

### Response Option

| Action | Operation | Description |
| --- | --- | --- |
| [Create form response options](actions/create-form-response-options.md) | create | Creates form response options in your xMatters instance. |
| [Get form response options](actions/get-form-response-options.md) | read | Retrieves form response options from your xMatters instance. |
| [Modify a form response option](actions/modify-a-form-response-option.md) | update | Updates a form response option in your xMatters instance. |

### Role

| Action | Operation | Description |
| --- | --- | --- |
| [Get roles](actions/get-roles.md) | read | Retrieves roles from your xMatters instance. |

### Scenario

| Action | Operation | Description |
| --- | --- | --- |
| [Create a scenario](actions/create-a-scenario.md) | create | Creates a scenario in your xMatters instance. |
| [Get a scenario](actions/get-a-scenario.md) | read | Retrieves a scenario from your xMatters instance. |
| [Get scenarios](actions/get-scenarios.md) | read | Retrieves scenarios from your xMatters instance. |
| [Get scenarios in a form](actions/get-scenarios-in-a-form.md) | read | Retrieves scenarios in a form from your xMatters instance. |
| [Modify a scenario](actions/modify-a-scenario.md) | update | Updates a scenario in your xMatters instance. |

### Scheduled Message

| Action | Operation | Description |
| --- | --- | --- |
| [Create a scheduled message](actions/create-a-scheduled-message.md) | create | Creates a scheduled message in your xMatters instance. |
| [Delete a scheduled message](actions/delete-a-scheduled-message.md) | delete | Deletes a scheduled message from your xMatters instance. |
| [Get a scheduled message](actions/get-a-scheduled-message.md) | read | Retrieves a scheduled message from your xMatters instance. |
| [Get scheduled messages](actions/get-scheduled-messages.md) | read | Retrieves scheduled messages from your xMatters instance. |
| [Modify a scheduled message](actions/modify-a-scheduled-message.md) | update | Updates a scheduled message in your xMatters instance. |

### Section

| Action | Operation | Description |
| --- | --- | --- |
| [Create a form section](actions/create-a-form-section.md) | create | Creates a form section in your xMatters instance. |
| [Get form sections](actions/get-form-sections.md) | read | Retrieves form sections from your xMatters instance. |
| [Modify a form section](actions/modify-a-form-section.md) | update | Updates a form section in your xMatters instance. |

### Sender Permission

| Action | Operation | Description |
| --- | --- | --- |
| [Get scenario sender permissions](actions/get-scenario-sender-permissions.md) | read | Retrieves scenario sender permissions from your xMatters instance. |
| [Set scenario sender permissions](actions/set-scenario-sender-permissions.md) | update | Sets scenario sender permissions in your xMatters instance. |
| [Update sender permissions](actions/update-sender-permissions.md) | update | Updates sender permissions in your xMatters instance. |

### Service

| Action | Operation | Description |
| --- | --- | --- |
| [Create a service](actions/create-a-service.md) | create | Creates a service in your xMatters instance. |
| [Delete a service](actions/delete-a-service.md) | delete | Deletes a service from your xMatters instance. |
| [Get a service](actions/get-a-service.md) | read | Retrieves a service from your xMatters instance. |
| [Get services](actions/get-services.md) | read | Retrieves services from your xMatters instance. |
| [Modify a service](actions/modify-a-service.md) | update | Updates a service in your xMatters instance. |

### Service Dependency

| Action | Operation | Description |
| --- | --- | --- |
| [Create a service dependency](actions/create-a-service-dependency.md) | create | Creates a service dependency in your xMatters instance. |
| [Delete a service dependency](actions/delete-a-service-dependency.md) | delete | Deletes a service dependency from your xMatters instance. |
| [Get service dependencies](actions/get-service-dependencies.md) | read | Retrieves service dependencies from your xMatters instance. |
| [Modify a service dependency](actions/modify-a-service-dependency.md) | update | Updates a service dependency in your xMatters instance. |

### Share Permission

| Action | Operation | Description |
| --- | --- | --- |
| [Get subscription share permissions](actions/get-subscription-share-permissions.md) | read | Retrieves subscription share permissions from your xMatters instance. |
| [Set subscription share permissions](actions/set-subscription-share-permissions.md) | update | Sets subscription share permissions in your xMatters instance. |

### Shared Library

| Action | Operation | Description |
| --- | --- | --- |
| [Create a shared library](actions/create-a-shared-library.md) | create | Creates a shared library in your xMatters instance. |
| [Delete a shared library](actions/delete-a-shared-library.md) | delete | Deletes a shared library from your xMatters instance. |
| [Get a shared library](actions/get-a-shared-library.md) | read | Retrieves a shared library from your xMatters instance. |
| [Get shared libraries](actions/get-shared-libraries.md) | read | Retrieves shared libraries from your xMatters instance. |
| [Modify a shared library](actions/modify-a-shared-library.md) | update | Updates a shared library in your xMatters instance. |

### Shift

| Action | Operation | Description |
| --- | --- | --- |
| [Create a shift](actions/create-a-shift.md) | create | Creates a shift in your xMatters instance. |
| [Delete a shift](actions/delete-a-shift.md) | delete | Deletes a shift from your xMatters instance. |
| [Get a shift](actions/get-a-shift.md) | read | Retrieves a shift from your xMatters instance. |
| [Get shifts](actions/get-shifts.md) | read | Retrieves shifts from your xMatters instance. |
| [Update a shift](actions/update-a-shift.md) | update | Updates a shift in your xMatters instance. |

### Signal

| Action | Operation | Description |
| --- | --- | --- |
| [Get a signal](actions/get-a-signal.md) | read | Retrieves a signal from your xMatters instance. |
| [Get signals](actions/get-signals.md) | read | Retrieves signals from your xMatters instance. |

### Site

| Action | Operation | Description |
| --- | --- | --- |
| [Create a site](actions/create-a-site.md) | create | Creates a site in your xMatters instance. |
| [Delete a site](actions/delete-a-site.md) | delete | Deletes a site from your xMatters instance. |
| [Get a site](actions/get-a-site.md) | read | Retrieves a site from your xMatters instance. |
| [Get sites](actions/get-sites.md) | read | Retrieves sites from your xMatters instance. |
| [Modify a site](actions/modify-a-site.md) | update | Updates a site in your xMatters instance. |

### Subscriber

| Action | Operation | Description |
| --- | --- | --- |
| [Add subscribers](actions/add-subscribers.md) | create | Adds subscribers in your xMatters instance. |
| [Get subscribers](actions/get-subscribers.md) | read | Retrieves subscribers from your xMatters instance. |
| [Unsubscribe a user](actions/unsubscribe-a-user.md) | delete | Unsubscribes a user from your xMatters instance. |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Create a subscription](actions/create-a-subscription.md) | create | Creates a subscription in your xMatters instance. |
| [Delete a subscription](actions/delete-a-subscription.md) | delete | Deletes a subscription from your xMatters instance. |
| [Get a subscription](actions/get-a-subscription.md) | read | Retrieves a subscription from your xMatters instance. |
| [Get subscriptions](actions/get-subscriptions.md) | read | Retrieves subscriptions from your xMatters instance. |
| [Modify a subscription](actions/modify-a-subscription.md) | update | Updates a subscription in your xMatters instance. |

### Subscription Form

| Action | Operation | Description |
| --- | --- | --- |
| [Create a subscription form](actions/create-a-subscription-form.md) | create | Creates a subscription form in your xMatters instance. |
| [Get a subscription form](actions/get-a-subscription-form.md) | read | Retrieves a subscription form from your xMatters instance. |
| [Get subscription forms](actions/get-subscription-forms.md) | read | Retrieves subscription forms from your xMatters instance. |
| [Get subscription forms in a plan](actions/get-subscription-forms-in-a-plan.md) | read | Retrieves subscription forms in a plan from your xMatters instance. |
| [Modify a subscription form](actions/modify-a-subscription-form.md) | update | Updates a subscription form in your xMatters instance. |

### Supervisor

| Action | Operation | Description |
| --- | --- | --- |
| [Get a group's supervisors](actions/get-a-group-s-supervisors.md) | read | Retrieves a group's supervisors from your xMatters instance. |
| [Get a person's supervisors](actions/get-a-person-s-supervisors.md) | read | Retrieves a person's supervisors from your xMatters instance. |

### Temporary Absence

| Action | Operation | Description |
| --- | --- | --- |
| [Create a temporary absence](actions/create-a-temporary-absence.md) | create | Creates a temporary absence in your xMatters instance. |
| [Delete a temporary absence](actions/delete-a-temporary-absence.md) | delete | Deletes a temporary absence from your xMatters instance. |
| [Get temporary absences](actions/get-temporary-absences.md) | read | Retrieves temporary absences from your xMatters instance. |

### Timeline Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Add a timeline note](actions/add-a-timeline-note.md) | create | Adds a timeline note in your xMatters instance. |

### Trigger

| Action | Operation | Description |
| --- | --- | --- |
| [Trigger an incident](actions/trigger-an-incident.md) | create | Triggers an incident in your xMatters instance. |

### Upload

| Action | Operation | Description |
| --- | --- | --- |
| [Upload a User Upload file](actions/upload-a-user-upload-file.md) | create | Uploads a User Upload file to your xMatters instance. |
| [Upload an EPIC ZipSync file](actions/upload-an-epic-zip-sync-file.md) | create | Uploads an EPIC ZipSync file to your xMatters instance. |

### User Delivery

| Action | Operation | Description |
| --- | --- | --- |
| [Get user delivery data](actions/get-user-delivery-data.md) | read | Retrieves user delivery data from your xMatters instance. |

