# <img src="https://images.mindcloud.co/apps/icons/daily-med-logo_1777482396223.png" alt="DailyMed logo" width="28" height="28"> DailyMed: Universal API

Access current DailyMed Structured Product Labeling (SPL) information, including drug labels, NDCs, RxCUIs, drug classes, application numbers, media links, packaging, and ingredient identifiers from the National Library of Medicine.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dailyMed/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 12
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://dailymed.nlm.nih.gov/dailymed/
- **Vendor API docs:** https://dailymed.nlm.nih.gov/dailymed/app-support-web-services.cfm

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List SPLs](actions/list-spls.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dailyMed/actions/list-spls/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (12)

### Application Number

| Action | Operation | Description |
| --- | --- | --- |
| [List Application Numbers](actions/list-application-numbers.md) | read | Retrieves application numbers from DailyMed. |

### Drug Class

| Action | Operation | Description |
| --- | --- | --- |
| [List Drug Classes](actions/list-drug-classes.md) | read | Retrieves drug classes from DailyMed. |

### Drug Name

| Action | Operation | Description |
| --- | --- | --- |
| [List Drug Names](actions/list-drug-names.md) | read | Retrieves drug names from DailyMed. |

### Ndc

| Action | Operation | Description |
| --- | --- | --- |
| [List NDCs](actions/list-ndcs.md) | read | Retrieves NDCs from DailyMed. |

### Rxcui

| Action | Operation | Description |
| --- | --- | --- |
| [List RxCUIs](actions/list-rxcuis.md) | read | Retrieves RxCUIs from DailyMed. |

### Spl

| Action | Operation | Description |
| --- | --- | --- |
| [List SPLs](actions/list-spls.md) | read | Retrieves SPLs from DailyMed. |

### Spl History

| Action | Operation | Description |
| --- | --- | --- |
| [List SPL History](actions/list-spl-history.md) | read | Retrieves SPL version history from DailyMed. |

### Spl Media

| Action | Operation | Description |
| --- | --- | --- |
| [List SPL Media](actions/list-spl-media.md) | read | Retrieves SPL media from DailyMed. |

### Spl Ndc

| Action | Operation | Description |
| --- | --- | --- |
| [List SPL NDCs](actions/list-spl-ndcs.md) | read | Retrieves NDCs for an SPL from DailyMed. |

### Spl Packaging

| Action | Operation | Description |
| --- | --- | --- |
| [List SPL Packaging](actions/list-spl-packaging.md) | read | Retrieves SPL packaging details from DailyMed. |

### Spl Xml Document

| Action | Operation | Description |
| --- | --- | --- |
| [Get SPL XML Document](actions/get-spl-xml-document.md) | read | Retrieves an SPL XML document from DailyMed. |

### Unii

| Action | Operation | Description |
| --- | --- | --- |
| [List UNIIs](actions/list-uniis.md) | read | Retrieves UNIIs from DailyMed. |

