# <img src="https://images.mindcloud.co/apps/icons/signal-wire_1774060660894.png" alt="SignalWire logo" width="28" height="28"> SignalWire: Universal API

Manage SignalWire calling, datasphere, fabric, fax, messaging, and voice resources from your SignalWire space.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/signalWire/latest
- **Category:** Support / Contact Center
- **Actions:** 120
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://signalwire.com
- **Vendor API docs:** https://signalwire.com/docs/apis

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Fabric Resources](actions/list-fabric-resources.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/signalWire/actions/list-fabric-resources/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (120)

### Ai Agent

| Action | Operation | Description |
| --- | --- | --- |
| [Create AI Agent](actions/create-ai-agent.md) | create | Creates a new AI agent in SignalWire. |
| [Delete AI Agent](actions/delete-ai-agent.md) | delete | Deletes an existing AI agent from SignalWire. |
| [Get AI Agent](actions/get-ai-agent.md) | read | Retrieves an AI agent from SignalWire. |
| [List AI Agents](actions/list-ai-agents.md) | read | Retrieves AI agents from SignalWire. |
| [Update AI Agent](actions/update-ai-agent.md) | update | Updates an existing AI agent in SignalWire. |

### Ai Agent Address

| Action | Operation | Description |
| --- | --- | --- |
| [List AI Agent Addresses](actions/list-ai-agent-addresses.md) | read | Retrieves AI agent addresses from SignalWire. |

### Assign A Resource As A Call Handler For A Domain Application.

| Action | Operation | Description |
| --- | --- | --- |
| [Assign a resource as a call handler for a Domain Application.](actions/assign-a-resource-as-a-call-handler-for-a-domain-application.md) | update | Assigns a resource as a call handler for a domain application in SignalWire. |

### Assign A Resource To A Phone Route

| Action | Operation | Description |
| --- | --- | --- |
| [Assign a Resource to a Phone Route](actions/assign-a-resource-to-a-phone-route.md) | update | Assigns a resource to a phone route in SignalWire. |

### Assign A Resource To A Sip Endpoint

| Action | Operation | Description |
| --- | --- | --- |
| [Assign a Resource to a SIP endpoint](actions/assign-a-resource-to-a-sip-endpoint.md) | update | Assigns a resource to a SIP endpoint in SignalWire. |

### C Xml Application

| Action | Operation | Description |
| --- | --- | --- |
| [Get cXML Application](actions/get-cxml-application.md) | read | Retrieves a cXML application from SignalWire. |
| [List cXML Applications](actions/list-cxml-applications.md) | read | Retrieves cXML applications from SignalWire. |
| [Update cXML Application](actions/update-cxml-application.md) | update | Updates an existing cXML application in SignalWire. |

### C Xml Application Address

| Action | Operation | Description |
| --- | --- | --- |
| [List cXML Application Addresses](actions/list-cxml-application-addresses.md) | read | Retrieves cXML application addresses from SignalWire. |

### C Xml Script

| Action | Operation | Description |
| --- | --- | --- |
| [Create cXML Script](actions/create-cxml-script.md) | create | Creates a new cXML script in SignalWire. |
| [Delete cXML Script](actions/delete-cxml-script.md) | delete | Deletes an existing cXML script from SignalWire. |
| [Get cXML Script](actions/get-cxml-script.md) | read | Retrieves a cXML script from SignalWire. |
| [List cXML Scripts](actions/list-cxml-scripts.md) | read | Retrieves cXML scripts from SignalWire. |
| [Update cXML Script](actions/update-cxml-script.md) | update | Updates an existing cXML script in SignalWire. |

### C Xml Script Address

| Action | Operation | Description |
| --- | --- | --- |
| [List cXML Script Addresses](actions/list-cxml-script-addresses.md) | read | Retrieves cXML script addresses from SignalWire. |

### C Xml Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create cXML Webhook](actions/create-cxml-webhook.md) | create | Creates a new cXML webhook in SignalWire. |
| [Delete cXML Webhook](actions/delete-cxml-webhook.md) | delete | Deletes an existing cXML webhook from SignalWire. |
| [Get cXML Webhook](actions/get-cxml-webhook.md) | read | Retrieves a cXML webhook from SignalWire. |
| [List cXML Webhooks](actions/list-cxml-webhooks.md) | read | Retrieves cXML webhooks from SignalWire. |
| [Update cXML Webhook](actions/update-cxml-webhook.md) | update | Updates an existing cXML webhook in SignalWire. |

### C Xml Webhook Address

| Action | Operation | Description |
| --- | --- | --- |
| [List cXML Webhook Addresses](actions/list-cxml-webhook-addresses.md) | read | Retrieves cXML webhook addresses from SignalWire. |

### Call Command

| Action | Operation | Description |
| --- | --- | --- |
| [Send Call Commands](actions/send-call-commands.md) | update | Sends call commands to SignalWire calls. |

### Call Flow

| Action | Operation | Description |
| --- | --- | --- |
| [Create Call Flow](actions/create-call-flow.md) | create | Creates a new call flow in SignalWire. |
| [Delete Call Flow](actions/delete-call-flow.md) | delete | Deletes an existing call flow from SignalWire. |
| [Get Call Flow](actions/get-call-flow.md) | read | Retrieves a call flow from SignalWire. |
| [List Call Flows](actions/list-call-flows.md) | read | Retrieves call flows from SignalWire. |
| [Update Call Flow](actions/update-call-flow.md) | update | Updates an existing call flow in SignalWire. |

### Call Flow Address

| Action | Operation | Description |
| --- | --- | --- |
| [List Call Flow Addresses](actions/list-call-flow-addresses.md) | read | Retrieves call flow addresses from SignalWire. |

### Call Flow Version

| Action | Operation | Description |
| --- | --- | --- |
| [Deploy Call Flow Version](actions/deploy-call-flow-version.md) | update | Deploys a call flow version in SignalWire. |
| [List Call Flow Versions](actions/list-call-flow-versions.md) | read | Retrieves call flow versions from SignalWire. |

### Chat Token

| Action | Operation | Description |
| --- | --- | --- |
| [Create Chat Token](actions/create-chat-token.md) | create | Creates a new chat token in SignalWire. |

### Chunk

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Chunk](actions/delete-chunk.md) | delete | Deletes an existing chunk from SignalWire. |
| [List Chunks](actions/list-chunks.md) | read | Retrieves chunks from SignalWire. |
| [Retrieve Chunk](actions/retrieve-chunk.md) | read | Retrieves a chunk from SignalWire. |

### Conference

| Action | Operation | Description |
| --- | --- | --- |
| [List Conferences](actions/list-conferences.md) | read | Retrieves conferences from SignalWire. |

### Conference Room

| Action | Operation | Description |
| --- | --- | --- |
| [Create Conference Room](actions/create-conference-room.md) | create | Creates a new conference room in SignalWire. |
| [Delete Conference Room](actions/delete-conference-room.md) | delete | Deletes an existing conference room from SignalWire. |
| [Get Conference Room](actions/get-conference-room.md) | read | Retrieves a conference room from SignalWire. |
| [List Conference Rooms](actions/list-conference-rooms.md) | read | Retrieves conference rooms from SignalWire. |
| [Update Conference Room](actions/update-conference-room.md) | update | Updates an existing conference room in SignalWire. |

### Conference Room Address

| Action | Operation | Description |
| --- | --- | --- |
| [List Conference Room Addresses](actions/list-conference-room-addresses.md) | read | Retrieves conference room addresses from SignalWire. |

### Dialogflow Agent

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Dialogflow Agent](actions/delete-dialogflow-agent.md) | delete | Deletes an existing Dialogflow agent from SignalWire. |
| [Get Dialogflow Agent](actions/get-dialogflow-agent.md) | read | Retrieves a Dialogflow agent from SignalWire. |
| [List Dialogflow Agents](actions/list-dialogflow-agents.md) | read | Retrieves Dialogflow agents from SignalWire. |
| [Update Dialogflow Agent](actions/update-dialogflow-agent.md) | update | Updates an existing Dialogflow agent in SignalWire. |

### Dialogflow Agent Address

| Action | Operation | Description |
| --- | --- | --- |
| [List Dialogflow Agent Addresses](actions/list-dialogflow-agent-addresses.md) | read | Retrieves Dialogflow agent addresses from SignalWire. |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Create a Document](actions/create-a-document.md) | create | Creates a new document in SignalWire. |
| [Delete a Document](actions/delete-a-document.md) | delete | Deletes an existing document from SignalWire. |
| [List Documents](actions/list-documents.md) | read | Retrieves documents from SignalWire. |
| [Update a Document](actions/update-a-document.md) | update | Updates an existing document in SignalWire. |

### Embeds Token

| Action | Operation | Description |
| --- | --- | --- |
| [Create Guest Embed Token](actions/create-guest-embed-token.md) | create | Creates a new guest embed token in SignalWire. |

### Exchange A Refresh Token For A New Subscriber Access Token

| Action | Operation | Description |
| --- | --- | --- |
| [Refresh Subscriber Token](actions/refresh-subscriber-token.md) | create | Refreshes a subscriber token in SignalWire. |

### Fabric Addresses Assigned To A Sip Gateway

| Action | Operation | Description |
| --- | --- | --- |
| [List Fabric Addresses assigned to a SIP Gateway](actions/list-fabric-addresses-assigned-to-a-sip-gateway.md) | read | Retrieves Fabric addresses assigned to a SIP gateway from SignalWire. |

### Find A Log By Id

| Action | Operation | Description |
| --- | --- | --- |
| [Get Fax Log](actions/get-fax-log.md) | read | Retrieves a fax log from SignalWire. |
| [Get Message Log](actions/get-message-log.md) | read | Retrieves a message log from SignalWire. |
| [Get Voice Log](actions/get-voice-log.md) | read | Retrieves a voice log from SignalWire. |

### Free Switch Connector

| Action | Operation | Description |
| --- | --- | --- |
| [Create FreeSWITCH Connector](actions/create-freeswitch-connector.md) | create | Creates a new FreeSWITCH connector in SignalWire. |
| [Delete FreeSWITCH Connector](actions/delete-freeswitch-connector.md) | delete | Deletes an existing FreeSWITCH connector from SignalWire. |
| [Get FreeSWITCH Connector](actions/get-freeswitch-connector.md) | read | Retrieves a FreeSWITCH connector from SignalWire. |
| [List FreeSWITCH Connectors](actions/list-freeswitch-connectors.md) | read | Retrieves FreeSWITCH connectors from SignalWire. |
| [Update FreeSWITCH Connector](actions/update-freeswitch-connector.md) | update | Updates an existing FreeSWITCH connector in SignalWire. |

### Free Switch Connector Address

| Action | Operation | Description |
| --- | --- | --- |
| [List FreeSWITCH Connector Addresses](actions/list-freeswitch-connector-addresses.md) | read | Retrieves FreeSWITCH connector addresses from SignalWire. |

### Laml Application

| Action | Operation | Description |
| --- | --- | --- |
| [Delete cXML Application](actions/delete-cxml-application.md) | delete | Deletes an existing cXML application from SignalWire. |

### Log

| Action | Operation | Description |
| --- | --- | --- |
| [List Fax Logs](actions/list-fax-logs.md) | read | Retrieves fax logs from SignalWire. |
| [List Message Logs](actions/list-message-logs.md) | read | Retrieves message logs from SignalWire. |
| [List Voice Logs](actions/list-voice-logs.md) | read | Retrieves voice logs from SignalWire. |

### Log Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Log Events](actions/list-log-events.md) | read | Retrieves voice log events from SignalWire. |

### Pub Sub Token

| Action | Operation | Description |
| --- | --- | --- |
| [Create PubSub Token](actions/create-pubsub-token.md) | create | Creates a new PubSub token in SignalWire. |

### Relay Application

| Action | Operation | Description |
| --- | --- | --- |
| [Create Relay Application](actions/create-relay-application.md) | create | Creates a new relay application in SignalWire. |
| [Delete Relay Application](actions/delete-relay-application.md) | delete | Deletes an existing relay application from SignalWire. |
| [Get Relay Application](actions/get-relay-application.md) | read | Retrieves a relay application from SignalWire. |
| [List Relay Applications](actions/list-relay-applications.md) | read | Retrieves relay applications from SignalWire. |
| [Update Relay Application](actions/update-relay-application.md) | update | Updates an existing relay application in SignalWire. |

### Relay Application Address

| Action | Operation | Description |
| --- | --- | --- |
| [List Relay Application Addresses](actions/list-relay-application-addresses.md) | read | Retrieves relay application addresses from SignalWire. |

### Resource

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Resource](actions/delete-resource.md) | delete | Deletes an existing resource from SignalWire. |
| [Get Resource](actions/get-resource.md) | read | Retrieves a resource from SignalWire. |
| [List Fabric Resources](actions/list-fabric-resources.md) | read | Retrieves Fabric resources from SignalWire. |

### Resource Address

| Action | Operation | Description |
| --- | --- | --- |
| [List Resource Addresses](actions/list-resource-addresses.md) | read | Retrieves resource addresses from SignalWire. |

### Search Document

| Action | Operation | Description |
| --- | --- | --- |
| [Search Documents](actions/search-documents.md) | read | Searches documents in SignalWire by query string. |

### Sip Endpoint

| Action | Operation | Description |
| --- | --- | --- |
| [Create SIP Endpoint](actions/create-sip-endpoint.md) | create | Creates a new SIP endpoint in SignalWire. |
| [Delete SIP Endpoint](actions/delete-sip-endpoint.md) | delete | Deletes an existing SIP endpoint from SignalWire. |
| [Get SIP Endpoint](actions/get-sip-endpoint.md) | read | Retrieves a SIP endpoint from SignalWire. |
| [List SIP Endpoints](actions/list-sip-endpoints.md) | read | Retrieves SIP endpoints from SignalWire. |
| [Update SIP Endpoint](actions/update-sip-endpoint.md) | update | Updates an existing SIP endpoint in SignalWire. |

### Sip Endpoint Address

| Action | Operation | Description |
| --- | --- | --- |
| [List SIP Endpoint Addresses](actions/list-sip-endpoint-addresses.md) | read | Retrieves SIP endpoint addresses from SignalWire. |

### Sip Gateway

| Action | Operation | Description |
| --- | --- | --- |
| [Create SIP Gateway](actions/create-sip-gateway.md) | create | Creates a new SIP gateway in SignalWire. |
| [Delete SIP Gateway](actions/delete-sip-gateway.md) | delete | Deletes an existing SIP gateway from SignalWire. |
| [Get SIP Gateway](actions/get-sip-gateway.md) | read | Retrieves a SIP gateway from SignalWire. |
| [List SIP Gateways](actions/list-sip-gateways.md) | read | Retrieves SIP gateways from SignalWire. |
| [Update SIP Gateway](actions/update-sip-gateway.md) | update | Updates an existing SIP gateway in SignalWire. |

### Subscriber

| Action | Operation | Description |
| --- | --- | --- |
| [Create Subscriber](actions/create-subscriber.md) | create | Creates a new subscriber in SignalWire. |
| [Delete Subscriber](actions/delete-subscriber.md) | delete | Deletes an existing subscriber from SignalWire. |
| [Get Subscriber](actions/get-subscriber.md) | read | Retrieves a subscriber from SignalWire. |
| [List Subscribers](actions/list-subscribers.md) | read | Retrieves subscribers from SignalWire. |
| [Update Subscriber](actions/update-subscriber.md) | update | Updates an existing subscriber in SignalWire. |

### Subscriber Address

| Action | Operation | Description |
| --- | --- | --- |
| [List Subscriber Addresses](actions/list-subscriber-addresses.md) | read | Retrieves subscriber addresses from SignalWire. |

### Subscriber Guest Token

| Action | Operation | Description |
| --- | --- | --- |
| [Create Subscriber Guest Token](actions/create-subscriber-guest-token.md) | create | Creates a new subscriber guest token in SignalWire. |

### Subscriber Invite Token

| Action | Operation | Description |
| --- | --- | --- |
| [Create Subscriber Invite Token](actions/create-subscriber-invite-token.md) | create | Creates a new subscriber invite token in SignalWire. |

### Subscriber Sip Endpoint

| Action | Operation | Description |
| --- | --- | --- |
| [Create Subscriber SIP Endpoint](actions/create-subscriber-sip-endpoint.md) | create | Creates a new subscriber SIP endpoint in SignalWire. |
| [Delete Subscriber SIP Endpoint](actions/delete-subscriber-sip-endpoint.md) | delete | Deletes an existing subscriber SIP endpoint from SignalWire. |
| [Get Subscriber SIP Endpoint](actions/get-subscriber-sip-endpoint.md) | read | Retrieves a subscriber SIP endpoint from SignalWire. |
| [List Subscriber SIP Endpoints](actions/list-subscriber-sip-endpoints.md) | read | Retrieves subscriber SIP endpoints from SignalWire. |
| [Update Subscriber SIP Endpoint](actions/update-subscriber-sip-endpoint.md) | update | Updates an existing subscriber SIP endpoint in SignalWire. |

### Subscriber Token

| Action | Operation | Description |
| --- | --- | --- |
| [Create Subscriber Token](actions/create-subscriber-token.md) | create | Creates a new subscriber token in SignalWire. |

### Swml Script

| Action | Operation | Description |
| --- | --- | --- |
| [Create SWML Script](actions/create-swml-script.md) | create | Creates a new SWML script in SignalWire. |
| [Delete SWML Script](actions/delete-swml-script.md) | delete | Deletes an existing SWML script from SignalWire. |
| [Get SWML Script](actions/get-swml-script.md) | read | Retrieves a SWML script from SignalWire. |
| [List SWML Scripts](actions/list-swml-scripts.md) | read | Retrieves SWML scripts from SignalWire. |
| [Update SWML Script](actions/update-swml-script.md) | update | Updates an existing SWML script in SignalWire. |

### Swml Script Address

| Action | Operation | Description |
| --- | --- | --- |
| [List SWML Script Addresses](actions/list-swml-script-addresses.md) | read | Retrieves SWML script addresses from SignalWire. |

### Swml Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create SWML Webhook](actions/create-swml-webhook.md) | create | Creates a new SWML webhook in SignalWire. |
| [Delete SWML Webhook](actions/delete-swml-webhook.md) | delete | Deletes an existing SWML webhook from SignalWire. |
| [Get SWML Webhook](actions/get-swml-webhook.md) | read | Retrieves a SWML webhook from SignalWire. |
| [List SWML Webhooks](actions/list-swml-webhooks.md) | read | Retrieves SWML webhooks from SignalWire. |
| [Update SWML Webhook](actions/update-swml-webhook.md) | update | Updates an existing SWML webhook in SignalWire. |

### Swml Webhook Address

| Action | Operation | Description |
| --- | --- | --- |
| [List SWML Webhook Addresses](actions/list-swml-webhook-addresses.md) | read | Retrieves SWML webhook addresses from SignalWire. |

