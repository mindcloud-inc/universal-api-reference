# <img src="https://images.mindcloud.co/apps/icons/voice-genie_1774904446856.png" alt="VoiceGenie logo" width="28" height="28"> VoiceGenie: Universal API

Manage voice agents, campaigns, and AI calling workflows

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/voiceGenie/latest
- **Category:** Support / Contact Center
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://voicegenie.ai
- **Vendor API docs:** https://voicegenie.gitbook.io/voicegenie-ai/integrations/public-api-integration

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Inbound Call Updates](actions/get-inbound-call-updates.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/voiceGenie/actions/get-inbound-call-updates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "campaignId": "string"
  }
}'
```

## Actions (6)

### Call

| Action | Operation | Description |
| --- | --- | --- |
| [Check Call Transfer Status](actions/check-call-transfer-status.md) | read | Retrieves call transfer status from VoiceGenie. |
| [Get Call Analysis or Status](actions/get-call-analysis-or-status.md) | read | Retrieves call analysis or status from VoiceGenie. |
| [Get Inbound Call Updates](actions/get-inbound-call-updates.md) | read | Retrieves inbound call updates from VoiceGenie. |
| [Place a Call](actions/place-a-call.md) | create | Creates a new call in VoiceGenie. |

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Pause or Resume Campaign](actions/pause-or-resume-campaign.md) | update | Updates a campaign's running state in VoiceGenie. |
| [Remove Customer from Campaign](actions/remove-customer-from-campaign.md) | update | Removes a customer from a VoiceGenie campaign. |

