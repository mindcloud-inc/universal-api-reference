# <img src="https://images.mindcloud.co/apps/icons/omniconvert-explore_1774879907723.png" alt="Omniconvert Explore logo" width="28" height="28"> Omniconvert Explore: Universal API

Run experiments and analyze website stats, growth, and segments

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/omniconvertExplore/latest
- **Category:** Marketing
- **Actions:** 12
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.omniconvert.com
- **Vendor API docs:** https://api.omniconvert.com/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Websites](actions/list-websites.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/omniconvertExplore/actions/list-websites/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (12)

### Connection

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Account](actions/validate-account.md) | read | Retrieves account validation details from Omniconvert Explore. |

### Experiment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Experiment](actions/get-experiment.md) | read | Retrieves an experiment from Omniconvert Explore. |
| [Get Experiment Stats](actions/get-experiment-stats.md) | read | Retrieves experiment statistics from Omniconvert Explore. |
| [List Active Experiments](actions/list-active-experiments.md) | read | Retrieves active experiments from Omniconvert Explore. |
| [List Experiments](actions/list-experiments.md) | read | Retrieves experiments for a website from Omniconvert Explore. |
| [Start or Stop Experiment](actions/start-or-stop-experiment.md) | update | Updates an experiment by starting or stopping it in Omniconvert Explore. |

### Segment

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Segment](actions/delete-segment.md) | delete | Deletes an existing segment from Omniconvert Explore. |
| [Get Segment](actions/get-segment.md) | read | Retrieves a segment from Omniconvert Explore. |
| [List Segments](actions/list-segments.md) | read | Retrieves account segments from Omniconvert Explore. |

### Website

| Action | Operation | Description |
| --- | --- | --- |
| [Get Website Growth](actions/get-website-growth.md) | read | Retrieves website growth metrics from Omniconvert Explore. |
| [Get Website Stats](actions/get-website-stats.md) | read | Retrieves website statistics from Omniconvert Explore. |
| [List Websites](actions/list-websites.md) | read | Retrieves account websites from Omniconvert Explore. |

