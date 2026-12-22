# <img src="https://images.mindcloud.co/apps/icons/kameleoon-icon_1775152950010.png" alt="Kameleoon logo" width="28" height="28"> Kameleoon: Universal API

Kameleoon is an experimentation and personalization platform. This app wraps Kameleoon REST APIs (Automation/Data/Product Recommendation) for account, experiment, and related management operations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/kameleoon/latest
- **Category:** Marketing
- **Actions:** 22
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.kameleoon.com/
- **Vendor API docs:** https://developers.kameleoon.com/apis/automation-api-rest/get-started/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get all accounts](actions/get-all-accounts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kameleoon/actions/get-all-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "paramsIo": "page=1, perPage=20"
  }
}'
```

## Actions (22)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Create account](actions/create-account.md) | create |  |
| [Delete account](actions/delete-account.md) | delete |  |
| [Get account](actions/get-account.md) | read |  |
| [Update account](actions/update-account.md) | update |  |

### Block

| Action | Operation | Description |
| --- | --- | --- |
| [Get all studio recommender blocks](actions/get-all-studio-recommender-blocks.md) | read |  |

### Data

| Action | Operation | Description |
| --- | --- | --- |
| [Get all custom data](actions/get-all-custom-data.md) | read |  |

### Experiment

| Action | Operation | Description |
| --- | --- | --- |
| [Get all experiments](actions/get-all-experiments.md) | read |  |

### Goal

| Action | Operation | Description |
| --- | --- | --- |
| [Get all goals](actions/get-all-goals.md) | read |  |

### Image

| Action | Operation | Description |
| --- | --- | --- |
| [Get all images](actions/get-all-images.md) | read |  |

### Moment

| Action | Operation | Description |
| --- | --- | --- |
| [Get all key moments](actions/get-all-key-moments.md) | read |  |

### Page

| Action | Operation | Description |
| --- | --- | --- |
| [Get all key pages](actions/get-all-key-pages.md) | read |  |

### Personalization

| Action | Operation | Description |
| --- | --- | --- |
| [Get all personalizations](actions/get-all-personalizations.md) | read |  |

### Referrer

| Action | Operation | Description |
| --- | --- | --- |
| [Get all referrers](actions/get-all-referrers.md) | read |  |

### Rule

| Action | Operation | Description |
| --- | --- | --- |
| [Get all targeting rules](actions/get-all-targeting-rules.md) | read |  |

### Segment

| Action | Operation | Description |
| --- | --- | --- |
| [Get all segments](actions/get-all-segments.md) | read |  |

### Site

| Action | Operation | Description |
| --- | --- | --- |
| [Get all sites](actions/get-all-sites.md) | read |  |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Get all tags](actions/get-all-tags.md) | read |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get all accounts](actions/get-all-accounts.md) | read |  |

### Variation

| Action | Operation | Description |
| --- | --- | --- |
| [Get all variations](actions/get-all-variations.md) | read |  |

### Widget

| Action | Operation | Description |
| --- | --- | --- |
| [Get all widget studio templates](actions/get-all-widget-studio-templates.md) | read |  |
| [Get all widget studios](actions/get-all-widget-studios.md) | read |  |
| [Get all widget templates](actions/get-all-widget-templates.md) | read |  |

