# <img src="https://images.mindcloud.co/apps/icons/svix-icon-square_1776352983054.png" alt="Svix logo" width="28" height="28"> Svix: Universal API

Svix is a webhook and event streaming platform for managing applications, endpoints, integrations, messages, streams, sinks, ingest sources, and operational webhooks through a single API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/svix/latest
- **Category:** IT Operations / Integration & Automation
- **Actions:** 128
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.svix.com
- **Vendor API docs:** https://api.svix.com/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Applications](actions/list-applications.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/svix/actions/list-applications/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (128)

### Application

| Action | Operation | Description |
| --- | --- | --- |
| [Create Application](actions/create-application.md) | create | Creates an application in Svix. |
| [Delete Application](actions/delete-application.md) | delete | Deletes an application from Svix. |
| [Get Application](actions/get-application.md) | read | Retrieves an application from Svix. |
| [List Applications](actions/list-applications.md) | read | Retrieves applications from Svix. |
| [Patch Application](actions/patch-application.md) | update | Updates an application in Svix. |
| [Update Application](actions/update-application.md) | update | Updates an application in Svix. |

### Authentication

| Action | Operation | Description |
| --- | --- | --- |
| [Expire All](actions/expire-all.md) | create | Expires all application tokens in Svix. |
| [Get Consumer App Portal Access](actions/get-consumer-app-portal-access.md) | create | Retrieves consumer app portal access from Svix. |
| [Logout](actions/logout.md) | create | Logs out an application token in Svix. |

### Background Task

| Action | Operation | Description |
| --- | --- | --- |
| [Get Background Task](actions/get-background-task.md) | read | Retrieves a background task from Svix. |
| [List Background Tasks](actions/list-background-tasks.md) | read | Retrieves background tasks from Svix. |

### Connector

| Action | Operation | Description |
| --- | --- | --- |
| [Create Connector](actions/create-connector.md) | create | Creates a connector in Svix. |
| [Delete Connector](actions/delete-connector.md) | delete | Deletes a connector from Svix. |
| [Get Connector](actions/get-connector.md) | read | Retrieves a connector from Svix. |
| [List Connectors](actions/list-connectors.md) | read | Retrieves connectors from Svix. |
| [Patch Connector](actions/patch-connector.md) | update | Updates a connector in Svix. |
| [Update Connector](actions/update-connector.md) | update | Updates a connector in Svix. |

### Endpoint

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Replay Messages](actions/bulk-replay-messages.md) | create | Replays messages for a specific Svix endpoint. |
| [Create Endpoint](actions/create-endpoint.md) | create | Creates an endpoint in Svix. |
| [Delete Endpoint](actions/delete-endpoint.md) | delete | Deletes an endpoint from Svix. |
| [Endpoint Stats](actions/endpoint-stats.md) | read | Retrieves statistics for a specific Svix endpoint. |
| [Get Endpoint](actions/get-endpoint.md) | read | Retrieves an endpoint from Svix. |
| [Get Endpoint Headers](actions/get-endpoint-headers.md) | read | Retrieves endpoint headers from Svix. |
| [Get Endpoint Secret](actions/get-endpoint-secret.md) | read | Retrieves an endpoint secret from Svix. |
| [Get Endpoint Transformation](actions/get-endpoint-transformation.md) | read | Retrieves an endpoint transformation from Svix. |
| [List Endpoints](actions/list-endpoints.md) | read | Retrieves endpoints from Svix. |
| [Patch Endpoint](actions/patch-endpoint.md) | update | Updates an endpoint in Svix. |
| [Patch Endpoint Headers](actions/patch-endpoint-headers.md) | update | Updates endpoint headers in Svix. |
| [Patch Endpoint Transformation](actions/patch-endpoint-transformation.md) | update | Updates an endpoint transformation in Svix. |
| [Recover Failed Webhooks](actions/recover-failed-webhooks.md) | create | Recovers failed webhooks for a specific Svix endpoint. |
| [Replay Missing Webhooks](actions/replay-missing-webhooks.md) | create | Replays missing webhooks to a specific Svix endpoint. |
| [Rotate Endpoint Secret](actions/rotate-endpoint-secret.md) | create | Rotates an endpoint secret in Svix. |
| [Send Event Type Example Message](actions/send-event-type-example-message.md) | create | Sends an example event message to a Svix endpoint. |
| [Update Endpoint](actions/update-endpoint.md) | update | Updates an endpoint in Svix. |
| [Update Endpoint Headers](actions/update-endpoint-headers.md) | update | Updates endpoint headers in Svix. |

### Environment

| Action | Operation | Description |
| --- | --- | --- |
| [Export Environment Configuration](actions/export-environment-configuration.md) | create | Exports environment configuration from Svix. |
| [Import Environment Configuration](actions/import-environment-configuration.md) | create | Imports environment configuration into Svix. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Create Events](actions/create-events.md) | create | Creates stream events in Svix. |
| [Poller Sink Stream Events](actions/poller-sink-stream-events.md) | read | Retrieves stream events from a Svix sink. |

### Event Type

| Action | Operation | Description |
| --- | --- | --- |
| [Create Event Type](actions/create-event-type.md) | create | Creates or unarchives an event type in Svix. |
| [Delete Event Type](actions/delete-event-type.md) | delete | Archives an event type in Svix. |
| [Event Type Import From Openapi](actions/event-type-import-from-openapi.md) | create | Imports event types from an OpenAPI spec into Svix. |
| [Get Event Type](actions/get-event-type.md) | read | Retrieves an event type from Svix. |
| [List Event Types](actions/list-event-types.md) | read | Retrieves event types from Svix. |
| [Patch Event Type](actions/patch-event-type.md) | update | Updates an event type in Svix. |
| [Update Event Type](actions/update-event-type.md) | update | Updates an event type in Svix. |

### Health

| Action | Operation | Description |
| --- | --- | --- |
| [Health](actions/health.md) | read | Verifies the Svix API is running. |

### Ingest Endpoint

| Action | Operation | Description |
| --- | --- | --- |
| [Create Ingest Endpoint](actions/create-ingest-endpoint.md) | create | Creates an ingest endpoint in Svix. |
| [Delete Ingest Endpoint](actions/delete-ingest-endpoint.md) | delete | Deletes an ingest endpoint from Svix. |
| [Get Ingest Endpoint](actions/get-ingest-endpoint.md) | read | Retrieves an ingest endpoint from Svix. |
| [Get Ingest Endpoint Headers](actions/get-ingest-endpoint-headers.md) | read | Retrieves ingest endpoint headers from Svix. |
| [Get Ingest Endpoint Secret](actions/get-ingest-endpoint-secret.md) | read | Retrieves an ingest endpoint secret from Svix. |
| [Get Ingest Endpoint Transformation](actions/get-ingest-endpoint-transformation.md) | read | Retrieves an ingest endpoint transformation from Svix. |
| [List Ingest Endpoints](actions/list-ingest-endpoints.md) | read | Retrieves ingest endpoints from Svix. |
| [Patch Ingest Endpoint Transformation](actions/patch-ingest-endpoint-transformation.md) | update | Updates an ingest endpoint transformation in Svix. |
| [Rotate Ingest Endpoint Secret](actions/rotate-ingest-endpoint-secret.md) | create | Rotates an ingest endpoint secret in Svix. |
| [Update Ingest Endpoint](actions/update-ingest-endpoint.md) | update | Updates an ingest endpoint in Svix. |
| [Update Ingest Endpoint Headers](actions/update-ingest-endpoint-headers.md) | update | Updates ingest endpoint headers in Svix. |

### Ingest Source

| Action | Operation | Description |
| --- | --- | --- |
| [Create Ingest Source](actions/create-ingest-source.md) | create | Creates an ingest source in Svix. |
| [Delete Ingest Source](actions/delete-ingest-source.md) | delete | Deletes an ingest source from Svix. |
| [Get Ingest Source](actions/get-ingest-source.md) | read | Retrieves an ingest source from Svix. |
| [Ingest Source Consumer Portal](actions/ingest-source-consumer-portal.md) | create | Retrieves ingest source portal access from Svix. |
| [List Ingest Sources](actions/list-ingest-sources.md) | read | Retrieves ingest sources from Svix. |
| [Rotate Ingest Token](actions/rotate-ingest-token.md) | create | Rotates an ingest source token in Svix. |
| [Update Source](actions/update-source.md) | update | Updates an ingest source in Svix. |

### Integration

| Action | Operation | Description |
| --- | --- | --- |
| [Create Integration](actions/create-integration.md) | create | Creates an integration in Svix. |
| [Delete Integration](actions/delete-integration.md) | delete | Deletes an integration from Svix. |
| [Get Integration](actions/get-integration.md) | read | Retrieves an integration from Svix. |
| [Get Integration Key](actions/get-integration-key.md) | read | Retrieves an integration key from Svix. |
| [List Integrations](actions/list-integrations.md) | read | Retrieves integrations from Svix. |
| [Rotate Integration Key](actions/rotate-integration-key.md) | create | Rotates an integration key in Svix. |
| [Update Integration](actions/update-integration.md) | update | Updates an integration in Svix. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Create Message](actions/create-message.md) | create | Creates a message in Svix. |
| [Create Message Precheck](actions/create-message-precheck.md) | create | Checks active Svix endpoints before creating a message. |
| [Delete Message Payload](actions/delete-message-payload.md) | delete | Deletes a message payload from Svix. |
| [Expunge All Message Contents](actions/expunge-all-message-contents.md) | create | Deletes all message payloads from a Svix application. |
| [Get Message](actions/get-message.md) | read | Retrieves a message from Svix. |
| [List Messages](actions/list-messages.md) | read | Retrieves messages from Svix. |
| [Poller Consumer Poll](actions/poller-consumer-poll.md) | read | Retrieves polled messages for a Svix sink consumer. |
| [Poller Consumer Seek](actions/poller-consumer-seek.md) | create | Sets a Svix sink consumer poller offset. |
| [Poller Poll](actions/poller-poll.md) | read | Retrieves polled messages from a Svix sink. |

### Message Attempt

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Attempt Response Body](actions/delete-attempt-response-body.md) | delete | Deletes an attempt response body from Svix. |
| [Get Attempt](actions/get-attempt.md) | read | Retrieves a specific delivery attempt from Svix. |
| [List Attempted Destinations](actions/list-attempted-destinations.md) | read | Retrieves attempted destinations for a specific Svix message. |
| [List Attempted Messages](actions/list-attempted-messages.md) | read | Retrieves attempted messages for a specific Svix endpoint. |
| [List Attempts By Endpoint](actions/list-attempts-by-endpoint.md) | read | Retrieves delivery attempts for a specific Svix endpoint. |
| [List Attempts By Msg](actions/list-attempts-by-msg.md) | read | Retrieves delivery attempts for a specific Svix message. |
| [Resend Webhook](actions/resend-webhook.md) | create | Resends a webhook to a specific Svix endpoint. |

### Sink

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sink](actions/create-sink.md) | create | Creates a sink in Svix. |
| [Delete Sink](actions/delete-sink.md) | delete | Deletes a sink from Svix. |
| [Get Sink](actions/get-sink.md) | read | Retrieves a sink from Svix. |
| [Get Sink Headers](actions/get-sink-headers.md) | read | Retrieves sink headers from Svix. |
| [Get Sink Secret](actions/get-sink-secret.md) | read | Retrieves a sink secret from Svix. |
| [Get Sink Transformation](actions/get-sink-transformation.md) | read | Retrieves a sink transformation from Svix. |
| [List Sinks](actions/list-sinks.md) | read | Retrieves sinks from Svix. |
| [Patch Sink](actions/patch-sink.md) | update | Updates a sink in Svix. |
| [Patch Sink Headers](actions/patch-sink-headers.md) | update | Updates sink headers in Svix. |
| [Rotate Sink Secret](actions/rotate-sink-secret.md) | create | Rotates a sink secret in Svix. |
| [Set Sink Transformation](actions/set-sink-transformation.md) | update | Updates transformation code for a Svix sink. |
| [Update Sink](actions/update-sink.md) | update | Updates a sink in Svix. |

### Statistics

| Action | Operation | Description |
| --- | --- | --- |
| [Aggregate App Stats](actions/aggregate-app-stats.md) | create | Starts background aggregation of Svix application statistics. |
| [Aggregate Event Types](actions/aggregate-event-types.md) | update | Starts background aggregation of Svix event types. |

### Stream

| Action | Operation | Description |
| --- | --- | --- |
| [Create Stream](actions/create-stream.md) | create | Creates a stream in Svix. |
| [Delete Stream](actions/delete-stream.md) | delete | Deletes a stream from Svix. |
| [Get Stream](actions/get-stream.md) | read | Retrieves a stream from Svix. |
| [List Streams](actions/list-streams.md) | read | Retrieves streams from Svix. |
| [Patch Stream](actions/patch-stream.md) | update | Updates a stream in Svix. |
| [Update Stream](actions/update-stream.md) | update | Updates a stream in Svix. |

### Stream Authentication

| Action | Operation | Description |
| --- | --- | --- |
| [Get Poller Token](actions/get-poller-token.md) | read | Retrieves the current Svix poller token. |
| [Get Stream Portal Access](actions/get-stream-portal-access.md) | create | Retrieves stream portal access from Svix. |
| [Rotate Poller Token](actions/rotate-poller-token.md) | create | Rotates the current Svix poller token. |
| [Stream Expire All](actions/stream-expire-all.md) | create | Expires all stream tokens in Svix. |
| [Stream Logout](actions/stream-logout.md) | create | Logs out a stream token in Svix. |

### Stream Event Type

| Action | Operation | Description |
| --- | --- | --- |
| [Create Stream Event Type](actions/create-stream-event-type.md) | create | Creates a stream event type in Svix. |
| [Delete Stream Event Type](actions/delete-stream-event-type.md) | delete | Deletes a stream event type from Svix. |
| [Get Stream Event Type](actions/get-stream-event-type.md) | read | Retrieves a stream event type from Svix. |
| [List Stream Event Types](actions/list-stream-event-types.md) | read | Retrieves stream event types from Svix. |
| [Patch Stream Event Type](actions/patch-stream-event-type.md) | update | Updates a stream event type in Svix. |
| [Update Stream Event Type](actions/update-stream-event-type.md) | update | Creates or updates a stream event type in Svix. |

### Webhook Endpoint

| Action | Operation | Description |
| --- | --- | --- |
| [Create Operational Webhook Endpoint](actions/create-operational-webhook-endpoint.md) | create | Creates an operational webhook endpoint in Svix. |
| [Delete Operational Webhook Endpoint](actions/delete-operational-webhook-endpoint.md) | delete | Deletes an operational webhook endpoint from Svix. |
| [Get Operational Webhook Endpoint](actions/get-operational-webhook-endpoint.md) | read | Retrieves an operational webhook endpoint from Svix. |
| [Get Operational Webhook Endpoint Headers](actions/get-operational-webhook-endpoint-headers.md) | read | Retrieves operational webhook endpoint headers from Svix. |
| [Get Operational Webhook Endpoint Secret](actions/get-operational-webhook-endpoint-secret.md) | read | Retrieves an operational webhook endpoint secret from Svix. |
| [List Operational Webhook Endpoints](actions/list-operational-webhook-endpoints.md) | read | Retrieves operational webhook endpoints from Svix. |
| [Rotate Operational Webhook Endpoint Secret](actions/rotate-operational-webhook-endpoint-secret.md) | create | Rotates an operational webhook endpoint secret in Svix. |
| [Update Operational Webhook Endpoint](actions/update-operational-webhook-endpoint.md) | update | Updates an operational webhook endpoint in Svix. |
| [Update Operational Webhook Endpoint Headers](actions/update-operational-webhook-endpoint-headers.md) | update | Updates operational webhook endpoint headers in Svix. |

