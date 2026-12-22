# <img src="https://images.mindcloud.co/apps/icons/ironsource-icon_1777304314946.png" alt="ironSource logo" width="28" height="28"> ironSource: Universal API

Build automations and reporting workflows for Unity LevelPlay / ironSource Ads, including applications, monetization reports, ad units, mediation groups, network instances, placements, impression-level revenue reports, and Ad Quality raw-data report URLs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ironSource/latest
- **Category:** Marketing / Advertising
- **Actions:** 21
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.is.com/
- **Vendor API docs:** https://docs.unity.com/en-us/grow/levelplay/platform/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Bearer Token](actions/get-bearer-token.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ironSource/actions/get-bearer-token/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (21)

### Access Token

| Action | Operation | Description |
| --- | --- | --- |
| [Get Bearer Token](actions/get-bearer-token.md) | read | Retrieves a bearer token from ironSource. |

### Ad Unit

| Action | Operation | Description |
| --- | --- | --- |
| [Create Ad Units](actions/create-ad-units.md) | create | Creates new ad units in ironSource. |
| [Get Ad Units](actions/get-ad-units.md) | read | Retrieves ad units from ironSource. |
| [Update Ad Units](actions/update-ad-units.md) | update | Updates existing ad units in ironSource. |

### Application

| Action | Operation | Description |
| --- | --- | --- |
| [Create Application](actions/create-application.md) | create | Creates a new application in ironSource. |
| [List Applications](actions/list-applications.md) | read | Lists applications in ironSource. |

### Impression Level Revenue Report Url

| Action | Operation | Description |
| --- | --- | --- |
| [Get Impression Level Revenue Report URL](actions/get-impression-level-revenue-report-url.md) | read | Retrieves an impression-level revenue report URL from ironSource. |

### Mediation Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Mediation Groups](actions/create-mediation-groups.md) | create | Creates new mediation groups in ironSource. |
| [Delete Mediation Groups](actions/delete-mediation-groups.md) | delete | Deletes existing mediation groups from ironSource. |
| [Get Mediation Groups](actions/get-mediation-groups.md) | read | Retrieves mediation groups from ironSource. |
| [Update Mediation Groups](actions/update-mediation-groups.md) | update | Updates existing mediation groups in ironSource. |

### Network Instance

| Action | Operation | Description |
| --- | --- | --- |
| [Create Network Instances](actions/create-network-instances.md) | create | Creates new network instances in ironSource. |
| [Delete Network Instances](actions/delete-network-instances.md) | delete | Deletes existing network instances from ironSource. |
| [Get Network Instances](actions/get-network-instances.md) | read | Retrieves network instances from ironSource. |
| [Update Network Instances](actions/update-network-instances.md) | update | Updates existing network instances in ironSource. |

### Placement

| Action | Operation | Description |
| --- | --- | --- |
| [Create Placements](actions/create-placements.md) | create | Creates new placements in ironSource. |
| [Delete Placement](actions/delete-placement.md) | delete | Deletes an existing placement from ironSource by archiving it. |
| [Get Placements](actions/get-placements.md) | read | Retrieves placements from ironSource. |
| [Update Placements](actions/update-placements.md) | update | Updates existing placements in ironSource. |

### Reporting Row

| Action | Operation | Description |
| --- | --- | --- |
| [Get Reporting](actions/get-reporting.md) | read | Retrieves reporting data from ironSource. |

### User Ad Revenue Report Url

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Ad Revenue Report URL](actions/get-user-ad-revenue-report-url.md) | read | Retrieves a user ad revenue report URL from ironSource. |

