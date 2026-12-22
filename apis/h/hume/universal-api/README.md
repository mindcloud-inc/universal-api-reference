# <img src="https://images.mindcloud.co/apps/icons/favicon-dev-hume-ai-48x48_1777484824019.png" alt="Hume logo" width="28" height="28"> Hume: Universal API

Hume provides emotionally intelligent voice AI APIs for speech-to-speech conversations, expressive text-to-speech, custom voices, and expression measurement.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/hume/latest
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.hume.ai
- **Vendor API docs:** https://dev.hume.ai/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get chat audio](actions/get-chat-audio.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hume/actions/get-chat-audio/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

## Actions (40)

### Chat Audio

| Action | Operation | Description |
| --- | --- | --- |
| [Get chat audio](actions/get-chat-audio.md) | read |  |

### Chat Event

| Action | Operation | Description |
| --- | --- | --- |
| [List chat events](actions/list-chat-events.md) | read |  |

### Chat Group Audio

| Action | Operation | Description |
| --- | --- | --- |
| [Get chat group audio](actions/get-chat-group-audio.md) | read |  |

### Chat Group Event

| Action | Operation | Description |
| --- | --- | --- |
| [List chat group events](actions/list-chat-group-events.md) | read |  |

### Evi Chat

| Action | Operation | Description |
| --- | --- | --- |
| [List chats](actions/list-chats.md) | read |  |

### Evi Chat Group

| Action | Operation | Description |
| --- | --- | --- |
| [Get chat group](actions/get-chat-group.md) | read |  |
| [List chat groups](actions/list-chat-groups.md) | read |  |

### Evi Config

| Action | Operation | Description |
| --- | --- | --- |
| [Create config](actions/create-config.md) | create |  |
| [Delete config](actions/delete-config.md) | delete |  |
| [List configs](actions/list-configs.md) | read |  |
| [Update config name](actions/update-config-name.md) | update |  |

### Evi Config Version

| Action | Operation | Description |
| --- | --- | --- |
| [Create config version](actions/create-config-version.md) | create |  |
| [Delete config version](actions/delete-config-version.md) | delete |  |
| [Get config version](actions/get-config-version.md) | read |  |
| [List config versions](actions/list-config-versions.md) | read |  |
| [Update config description](actions/update-config-description.md) | update |  |

### Evi Prompt

| Action | Operation | Description |
| --- | --- | --- |
| [Create prompt](actions/create-prompt.md) | create |  |
| [Delete prompt](actions/delete-prompt.md) | delete |  |
| [List prompts](actions/list-prompts.md) | read |  |
| [Update prompt name](actions/update-prompt-name.md) | update |  |

### Evi Prompt Version

| Action | Operation | Description |
| --- | --- | --- |
| [Create prompt version](actions/create-prompt-version.md) | create |  |
| [Delete prompt version](actions/delete-prompt-version.md) | delete |  |
| [Get prompt version](actions/get-prompt-version.md) | read |  |
| [List prompt versions](actions/list-prompt-versions.md) | read |  |
| [Update prompt description](actions/update-prompt-description.md) | update |  |

### Evi Tool

| Action | Operation | Description |
| --- | --- | --- |
| [Create tool](actions/create-tool.md) | create |  |
| [Delete tool](actions/delete-tool.md) | delete |  |
| [List tools](actions/list-tools.md) | read |  |
| [Update tool name](actions/update-tool-name.md) | update |  |

### Evi Tool Version

| Action | Operation | Description |
| --- | --- | --- |
| [Create tool version](actions/create-tool-version.md) | create |  |
| [Delete tool version](actions/delete-tool-version.md) | delete |  |
| [Get tool version](actions/get-tool-version.md) | read |  |
| [List tool versions](actions/list-tool-versions.md) | read |  |
| [Update tool description](actions/update-tool-description.md) | update |  |

### Expression Measurement Job

| Action | Operation | Description |
| --- | --- | --- |
| [Get job details](actions/get-job-details.md) | read |  |
| [List jobs](actions/list-jobs.md) | read |  |

### Job Artifact

| Action | Operation | Description |
| --- | --- | --- |
| [Get job artifacts](actions/get-job-artifacts.md) | read |  |

### Job Prediction

| Action | Operation | Description |
| --- | --- | --- |
| [Get job predictions](actions/get-job-predictions.md) | read |  |

### Speech Generation

| Action | Operation | Description |
| --- | --- | --- |
| [Synthesize speech](actions/synthesize-speech.md) | create |  |

### Voice

| Action | Operation | Description |
| --- | --- | --- |
| [List voices](actions/list-voices.md) | read |  |

