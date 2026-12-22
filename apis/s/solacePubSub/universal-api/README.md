# <img src="https://images.mindcloud.co/apps/icons/solace-pub-sub_1776770908607.png" alt="Solace PubSub+ logo" width="28" height="28"> Solace PubSub+: Universal API

Solace PubSub+ Cloud provides managed event broker services, Event Portal resources, platform administration, API tokens, billing usage, and related Solace Cloud operations through REST APIs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/solacePubSub/latest
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://solace.com/products/platform/cloud/
- **Vendor API docs:** https://api.solace.dev/cloud/reference/using-the-v2-rest-apis-for-pubsub-cloud

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get API Tokens](actions/get-api-tokens.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/solacePubSub/actions/get-api-tokens/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (30)

### Api Token

| Action | Operation | Description |
| --- | --- | --- |
| [Get API Token](actions/get-api-token.md) | read | Retrieves an API token from Solace PubSub+. |
| [Get API Tokens](actions/get-api-tokens.md) | read | Retrieves API tokens from Solace PubSub+. |

### Application

| Action | Operation | Description |
| --- | --- | --- |
| [Get Application](actions/get-application.md) | read | Retrieves an application from Solace PubSub+. |
| [Get Applications](actions/get-applications.md) | read | Retrieves applications from Solace PubSub+. |

### Application Domain

| Action | Operation | Description |
| --- | --- | --- |
| [Get Application Domain](actions/get-application-domain.md) | read | Retrieves an application domain from Solace PubSub+. |
| [Get Application Domains](actions/get-application-domains.md) | read | Retrieves application domains from Solace PubSub+. |

### Broker Service Version

| Action | Operation | Description |
| --- | --- | --- |
| [Get Broker Service Versions](actions/get-broker-service-versions.md) | read | Retrieves broker service versions from Solace PubSub+. |

### Broker State

| Action | Operation | Description |
| --- | --- | --- |
| [Get Broker State](actions/get-broker-state.md) | read | Retrieves broker state from Solace PubSub+. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization Contacts](actions/get-organization-contacts.md) | read | Retrieves organization contacts from Solace PubSub+. |

### Datacenter

| Action | Operation | Description |
| --- | --- | --- |
| [Get Datacenter](actions/get-datacenter.md) | read | Retrieves a datacenter from Solace PubSub+. |
| [Get Datacenters](actions/get-datacenters.md) | read | Retrieves datacenters from Solace PubSub+. |

### Default Broker Version

| Action | Operation | Description |
| --- | --- | --- |
| [Get Default Broker Versions](actions/get-default-broker-versions.md) | read | Retrieves default broker versions from Solace PubSub+. |

### Environment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Platform Environment](actions/get-platform-environment.md) | read | Retrieves a platform environment from Solace PubSub+. |
| [Get Platform Environments](actions/get-platform-environments.md) | read | Retrieves platform environments from Solace PubSub+. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Get Events](actions/get-events.md) | read | Retrieves events from Solace PubSub+. |

### Event Broker Service

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event Broker Service](actions/get-event-broker-service.md) | read | Retrieves an event broker service from Solace PubSub+. |
| [Get Event Broker Services](actions/get-event-broker-services.md) | read | Retrieves event broker services from Solace PubSub+. |

### Maintenance Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Get Maintenance Activities](actions/get-maintenance-activities.md) | read | Retrieves maintenance activities from Solace PubSub+. |
| [Get Maintenance Activity](actions/get-maintenance-activity.md) | read | Retrieves a maintenance activity from Solace PubSub+. |

### Maintenance Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [Get Maintenance Schedule](actions/get-maintenance-schedule.md) | read | Retrieves a maintenance schedule from Solace PubSub+. |
| [Get Maintenance Schedules](actions/get-maintenance-schedules.md) | read | Retrieves maintenance schedules from Solace PubSub+. |

### Resource Assignment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Resource Assignments](actions/get-resource-assignments.md) | read | Retrieves resource assignments from Solace PubSub+. |

### Role

| Action | Operation | Description |
| --- | --- | --- |
| [Get Roles](actions/get-roles.md) | read | Retrieves roles from Solace PubSub+. |

### Service Class

| Action | Operation | Description |
| --- | --- | --- |
| [Get Service Class](actions/get-service-class.md) | read | Retrieves a service class from Solace PubSub+. |
| [Get Service Classes](actions/get-service-classes.md) | read | Retrieves service classes from Solace PubSub+. |

### Service Operation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Service Operation](actions/get-service-operation.md) | read | Retrieves a service operation from Solace PubSub+. |
| [Get Service Operations](actions/get-service-operations.md) | read | Retrieves service operations from Solace PubSub+. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Users](actions/get-users.md) | read | Retrieves users from Solace PubSub+. |

### User Group

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Group](actions/get-user-group.md) | read | Retrieves a user group from Solace PubSub+. |
| [Get User Groups](actions/get-user-groups.md) | read | Retrieves user groups from Solace PubSub+. |

