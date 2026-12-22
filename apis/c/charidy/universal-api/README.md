# <img src="https://images.mindcloud.co/apps/icons/charidy_1775681496722.png" alt="Charidy logo" width="28" height="28"> Charidy: Universal API

View Charidy campaigns, donations, and teams in the public API

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/charidy/latest
- **Category:** Marketing
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.charidy.com
- **Vendor API docs:** https://documenter.getpostman.com/view/1118680/S1a4WS4g

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Campaign](actions/get-campaign.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/charidy/actions/get-campaign/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "campaignId": "96"
  }
}'
```

## Actions (3)

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign](actions/get-campaign.md) | read | Retrieves a campaign from Charidy. |

### Donation

| Action | Operation | Description |
| --- | --- | --- |
| [List Campaign Donations](actions/list-campaign-donations.md) | read | Retrieves donations for a campaign from Charidy. |

### Teams

| Action | Operation | Description |
| --- | --- | --- |
| [List Campaign Teams](actions/list-campaign-teams.md) | read | Retrieves teams for a campaign from Charidy. |

