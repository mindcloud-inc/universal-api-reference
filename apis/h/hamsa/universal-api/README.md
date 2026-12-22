# <img src="https://images.mindcloud.co/apps/icons/download-5_1776186918032.png" alt="Hamsa logo" width="28" height="28"> Hamsa: Universal API

Build and manage AI voice agents for phone and web

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/hamsa/latest
- **Category:** Support / Contact Center
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://tryhamsa.com
- **Vendor API docs:** https://docs.tryhamsa.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Project By API Key](actions/get-project-by-api-key.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hamsa/actions/get-project-by-api-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Actions

| Action | Operation | Description |
| --- | --- | --- |
| [Create Web Tool](actions/create-web-tool.md) | create | Creates a new web tool in Hamsa. |
| [Generate Speech to Text Transcription](actions/generate-speech-to-text-transcription.md) | create | Generates a speech-to-text transcription with Hamsa. |
| [Generate Streamed Text to Speech File Data](actions/generate-streamed-text-to-speech-file-data.md) | create | Generates streamed text-to-speech audio data with Hamsa. |
| [Generate Text to Speech File Data](actions/generate-text-to-speech-file-data.md) | create | Generates text-to-speech file data with Hamsa. |
| [Get a web tool by ID](actions/get-web-tool-by-id.md) | read | Retrieves a web tool from Hamsa. |
| [List Web Tools](actions/list-web-tools.md) | read | Retrieves available web tools from Hamsa. |

### Conversations

| Action | Operation | Description |
| --- | --- | --- |
| [Clone Voice Agent](actions/clone-voice-agent.md) | create | Clones a voice agent in Hamsa. |
| [Create Voice Agent](actions/create-voice-agent.md) | create | Creates a new voice agent in Hamsa. |
| [Get Voice Agent By Id](actions/get-voice-agent-by-id.md) | read | Retrieves a voice agent from Hamsa. |
| [List Voice Agents](actions/list-voice-agents.md) | read | Retrieves voice agents from your Hamsa project. |
| [Update Voice Agent](actions/update-voice-agent.md) | update | Updates an existing voice agent in Hamsa. |

### Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [Call Voice Agent via Twilio](actions/call-voice-agent-via-twilio.md) | create | Starts a Twilio call to a Hamsa voice agent. |
| [Create AI Content](actions/create-ai-content.md) | create | Creates AI content in Hamsa. |
| [Create Customized AI Content](actions/create-customized-ai-content.md) | create | Creates customized AI content in Hamsa. |
| [Generate Text to Speech Route](actions/generate-text-to-speech-route.md) | create | Generates text-to-speech output in Hamsa. |
| [Get AI Content](actions/get-ai-content.md) | read | Retrieves AI content from Hamsa. |
| [Get AI Content Cost Estimate](actions/get-ai-content-cost-estimate.md) | read | Retrieves an AI content cost estimate from Hamsa. |

### Keywords

| Action | Operation | Description |
| --- | --- | --- |
| [Create Voice Dictionary](actions/create-voice-dictionary.md) | create | Creates a new voice dictionary in Hamsa. |
| [Update Voice Dictionary](actions/update-voice-dictionary.md) | update | Updates an existing voice dictionary in Hamsa. |

### Metrics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Overview Analytics](actions/get-overview-analytics.md) | read | Retrieves voice agent overview analytics from Hamsa. |
| [Get Performance Analytics](actions/get-performance-analytics.md) | read | Retrieves voice agent performance analytics from Hamsa. |
| [Get Satisfaction and Outcome Analytics](actions/get-satisfaction-and-outcome-analytics.md) | read | Retrieves voice agent satisfaction and outcome analytics from Hamsa. |
| [Get Usage Statistics Chart](actions/get-usage-statistics-chart.md) | read | Retrieves usage statistics chart data from Hamsa. |
| [Get Usage Statistics Numbers](actions/get-usage-statistics-numbers.md) | read | Retrieves usage statistic totals from Hamsa. |

### Phone Numbers

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Phone Number to Voice Agent](actions/assign-phone-number-to-voice-agent.md) | create | Assigns a phone number to a Hamsa voice agent. |
| [Assign Twilio Number to Voice Agent](actions/assign-twilio-number-to-voice-agent.md) | create | Assigns a Twilio number to a Hamsa voice agent. |
| [Get Phone Number by its ID](actions/get-phone-number-by-its-id.md) | read | Retrieves a phone number from Hamsa by ID. |
| [List User Phone Numbers](actions/list-user-phone-numbers.md) | read | Retrieves your phone numbers from Hamsa. |
| [Unassign Phone Number from Voice Agent](actions/unassign-phone-number-from-voice-agent.md) | create | Unassigns a phone number from a Hamsa voice agent. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project By API Key](actions/get-project-by-api-key.md) | read | Retrieves a project from Hamsa by API key. |

