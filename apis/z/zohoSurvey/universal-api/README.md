# <img src="https://images.mindcloud.co/apps/icons/zoho-survey_1773680111282.png" alt="Zoho Survey logo" width="28" height="28"> Zoho Survey: Universal API

Send Zoho Survey email invitations using trigger-based distributions

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/zohoSurvey/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://survey.zoho.com
- **Vendor API docs:** https://help.zoho.com/portal/en/kb/survey/launch/distribution

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get OAuth User Info](actions/get-oauth-user-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoSurvey/actions/get-oauth-user-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (1)

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get OAuth User Info](actions/get-oauth-user-info.md) | read | Retrieves connected Zoho account user info for Zoho Survey. |

