# <img src="https://images.mindcloud.co/apps/icons/simfin-icon_1776796778015.png" alt="SimFin logo" width="28" height="28"> SimFin: Universal API

Access SimFin bulk financial datasets, including company metadata, fundamentals, derived ratios, share prices, industries, and markets.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/simFin/latest
- **Actions:** 616
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.simfin.com/
- **Vendor API docs:** https://github.com/SimFin/simfin

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Download markets dataset](actions/download-markets-dataset.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/simFin/actions/download-markets-dataset/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (616)

### Dataset

| Action | Operation | Description |
| --- | --- | --- |
| [Download annual balance dataset](actions/download-annual-balance-dataset.md) | read | Retrieves the annual balance dataset from SimFin. |
| [Download annual bank balance dataset](actions/download-annual-bank-balance-dataset.md) | read | Retrieves the annual bank balance dataset from SimFin. |
| [Download annual bank cashflow dataset](actions/download-annual-bank-cashflow-dataset.md) | read | Retrieves the annual bank cashflow dataset from SimFin. |
| [Download annual bank income dataset](actions/download-annual-bank-income-dataset.md) | read | Retrieves the annual bank income dataset from SimFin. |
| [Download annual cashflow dataset](actions/download-annual-cashflow-dataset.md) | read | Retrieves the annual cashflow dataset from SimFin. |
| [Download annual income dataset](actions/download-annual-income-dataset.md) | read | Retrieves the annual income dataset from SimFin. |
| [Download annual insurance balance dataset](actions/download-annual-insurance-balance-dataset.md) | read | Retrieves the annual insurance balance dataset from SimFin. |
| [Download annual insurance cashflow dataset](actions/download-annual-insurance-cashflow-dataset.md) | read | Retrieves the annual insurance cashflow dataset from SimFin. |
| [Download annual insurance income dataset](actions/download-annual-insurance-income-dataset.md) | read | Retrieves the annual insurance income dataset from SimFin. |
| [Download Canada annual as reported balance dataset](actions/download-canada-annual-as-reported-balance-dataset.md) | read | Retrieves the Canada annual as reported balance dataset from SimFin. |
| [Download Canada annual as reported bank balance dataset](actions/download-canada-annual-as-reported-bank-balance-dataset.md) | read | Retrieves the Canada annual as reported bank balance dataset from SimFin. |
| [Download Canada annual as reported bank cashflow dataset](actions/download-canada-annual-as-reported-bank-cashflow-dataset.md) | read | Retrieves the Canada annual as reported bank cashflow dataset from SimFin. |
| [Download Canada annual as reported bank derived fundamentals dataset](actions/download-canada-annual-as-reported-bank-derived-fundamentals-dataset.md) | read | Retrieves the Canada annual as reported bank derived fundamentals dataset from SimFin. |
| [Download Canada annual as reported bank income dataset](actions/download-canada-annual-as-reported-bank-income-dataset.md) | read | Retrieves the Canada annual as reported bank income dataset from SimFin. |
| [Download Canada annual as reported cashflow dataset](actions/download-canada-annual-as-reported-cashflow-dataset.md) | read | Retrieves the Canada annual as reported cashflow dataset from SimFin. |
| [Download Canada annual as reported derived fundamentals dataset](actions/download-canada-annual-as-reported-derived-fundamentals-dataset.md) | read | Retrieves the Canada annual as reported derived fundamentals dataset from SimFin. |
| [Download Canada annual as reported income dataset](actions/download-canada-annual-as-reported-income-dataset.md) | read | Retrieves the Canada annual as reported income dataset from SimFin. |
| [Download Canada annual as reported insurance balance dataset](actions/download-canada-annual-as-reported-insurance-balance-dataset.md) | read | Retrieves the Canada annual as reported insurance balance dataset from SimFin. |
| [Download Canada annual as reported insurance cashflow dataset](actions/download-canada-annual-as-reported-insurance-cashflow-dataset.md) | read | Retrieves the Canada annual as reported insurance cashflow dataset from SimFin. |
| [Download Canada annual as reported insurance derived fundamentals dataset](actions/download-canada-annual-as-reported-insurance-derived-fundamentals-dataset.md) | read | Retrieves the Canada annual as reported insurance derived fundamentals dataset from SimFin. |
| [Download Canada annual as reported insurance income dataset](actions/download-canada-annual-as-reported-insurance-income-dataset.md) | read | Retrieves the Canada annual as reported insurance income dataset from SimFin. |
| [Download Canada annual balance dataset](actions/download-canada-annual-balance-dataset.md) | read | Retrieves the Canada annual balance dataset from SimFin. |
| [Download Canada annual bank balance dataset](actions/download-canada-annual-bank-balance-dataset.md) | read | Retrieves the Canada annual bank balance dataset from SimFin. |
| [Download Canada annual bank cashflow dataset](actions/download-canada-annual-bank-cashflow-dataset.md) | read | Retrieves the Canada annual bank cashflow dataset from SimFin. |
| [Download Canada annual bank derived fundamentals dataset](actions/download-canada-annual-bank-derived-fundamentals-dataset.md) | read | Retrieves the Canada annual bank derived fundamentals dataset from SimFin. |
| [Download Canada annual bank income dataset](actions/download-canada-annual-bank-income-dataset.md) | read | Retrieves the Canada annual bank income dataset from SimFin. |
| [Download Canada annual cashflow dataset](actions/download-canada-annual-cashflow-dataset.md) | read | Retrieves the Canada annual cashflow dataset from SimFin. |
| [Download Canada annual derived fundamentals dataset](actions/download-canada-annual-derived-fundamentals-dataset.md) | read | Retrieves the Canada annual derived fundamentals dataset from SimFin. |
| [Download Canada annual full as reported balance dataset](actions/download-canada-annual-full-as-reported-balance-dataset.md) | read | Retrieves the Canada annual full as reported balance dataset from SimFin. |
| [Download Canada annual full as reported bank balance dataset](actions/download-canada-annual-full-as-reported-bank-balance-dataset.md) | read | Retrieves the Canada annual full as reported bank balance dataset from SimFin. |
| [Download Canada annual full as reported bank cashflow dataset](actions/download-canada-annual-full-as-reported-bank-cashflow-dataset.md) | read | Retrieves the Canada annual full as reported bank cashflow dataset from SimFin. |
| [Download Canada annual full as reported bank derived fundamentals dataset](actions/download-canada-annual-full-as-reported-bank-derived-fundamentals-dataset.md) | read | Retrieves the Canada annual full as reported bank derived fundamentals dataset from SimFin. |
| [Download Canada annual full as reported bank income dataset](actions/download-canada-annual-full-as-reported-bank-income-dataset.md) | read | Retrieves the Canada annual full as reported bank income dataset from SimFin. |
| [Download Canada annual full as reported cashflow dataset](actions/download-canada-annual-full-as-reported-cashflow-dataset.md) | read | Retrieves the Canada annual full as reported cashflow dataset from SimFin. |
| [Download Canada annual full as reported derived fundamentals dataset](actions/download-canada-annual-full-as-reported-derived-fundamentals-dataset.md) | read | Retrieves the Canada annual full as reported derived fundamentals dataset from SimFin. |
| [Download Canada annual full as reported income dataset](actions/download-canada-annual-full-as-reported-income-dataset.md) | read | Retrieves the Canada annual full as reported income dataset from SimFin. |
| [Download Canada annual full as reported insurance balance dataset](actions/download-canada-annual-full-as-reported-insurance-balance-dataset.md) | read | Retrieves the Canada annual full as reported insurance balance dataset from SimFin. |
| [Download Canada annual full as reported insurance cashflow dataset](actions/download-canada-annual-full-as-reported-insurance-cashflow-dataset.md) | read | Retrieves the Canada annual full as reported insurance cashflow dataset from SimFin. |
| [Download Canada annual full as reported insurance derived fundamentals dataset](actions/download-canada-annual-full-as-reported-insurance-derived-fundamentals-dataset.md) | read | Retrieves the Canada annual full as reported insurance derived fundamentals dataset from SimFin. |
| [Download Canada annual full as reported insurance income dataset](actions/download-canada-annual-full-as-reported-insurance-income-dataset.md) | read | Retrieves the Canada annual full as reported insurance income dataset from SimFin. |
| [Download Canada annual full balance dataset](actions/download-canada-annual-full-balance-dataset.md) | read | Retrieves the Canada annual full balance dataset from SimFin. |
| [Download Canada annual full bank balance dataset](actions/download-canada-annual-full-bank-balance-dataset.md) | read | Retrieves the Canada annual full bank balance dataset from SimFin. |
| [Download Canada annual full bank cashflow dataset](actions/download-canada-annual-full-bank-cashflow-dataset.md) | read | Retrieves the Canada annual full bank cashflow dataset from SimFin. |
| [Download Canada annual full bank derived fundamentals dataset](actions/download-canada-annual-full-bank-derived-fundamentals-dataset.md) | read | Retrieves the Canada annual full bank derived fundamentals dataset from SimFin. |
| [Download Canada annual full bank income dataset](actions/download-canada-annual-full-bank-income-dataset.md) | read | Retrieves the Canada annual full bank income dataset from SimFin. |
| [Download Canada annual full cashflow dataset](actions/download-canada-annual-full-cashflow-dataset.md) | read | Retrieves the Canada annual full cashflow dataset from SimFin. |
| [Download Canada annual full derived fundamentals dataset](actions/download-canada-annual-full-derived-fundamentals-dataset.md) | read | Retrieves the Canada annual full derived fundamentals dataset from SimFin. |
| [Download Canada annual full income dataset](actions/download-canada-annual-full-income-dataset.md) | read | Retrieves the Canada annual full income dataset from SimFin. |
| [Download Canada annual full insurance balance dataset](actions/download-canada-annual-full-insurance-balance-dataset.md) | read | Retrieves the Canada annual full insurance balance dataset from SimFin. |
| [Download Canada annual full insurance cashflow dataset](actions/download-canada-annual-full-insurance-cashflow-dataset.md) | read | Retrieves the Canada annual full insurance cashflow dataset from SimFin. |
| [Download Canada annual full insurance derived fundamentals dataset](actions/download-canada-annual-full-insurance-derived-fundamentals-dataset.md) | read | Retrieves the Canada annual full insurance derived fundamentals dataset from SimFin. |
| [Download Canada annual full insurance income dataset](actions/download-canada-annual-full-insurance-income-dataset.md) | read | Retrieves the Canada annual full insurance income dataset from SimFin. |
| [Download Canada annual income dataset](actions/download-canada-annual-income-dataset.md) | read | Retrieves the Canada annual income dataset from SimFin. |
| [Download Canada annual insurance balance dataset](actions/download-canada-annual-insurance-balance-dataset.md) | read | Retrieves the Canada annual insurance balance dataset from SimFin. |
| [Download Canada annual insurance cashflow dataset](actions/download-canada-annual-insurance-cashflow-dataset.md) | read | Retrieves the Canada annual insurance cashflow dataset from SimFin. |
| [Download Canada annual insurance derived fundamentals dataset](actions/download-canada-annual-insurance-derived-fundamentals-dataset.md) | read | Retrieves the Canada annual insurance derived fundamentals dataset from SimFin. |
| [Download Canada annual insurance income dataset](actions/download-canada-annual-insurance-income-dataset.md) | read | Retrieves the Canada annual insurance income dataset from SimFin. |
| [Download Canada companies dataset](actions/download-canada-companies-dataset.md) | read | Retrieves the Canada companies dataset from SimFin. |
| [Download Canada daily as reported derived shareprices dataset](actions/download-canada-daily-as-reported-derived-shareprices-dataset.md) | read | Retrieves the Canada daily as reported derived shareprices dataset from SimFin. |
| [Download Canada daily as reported shareprices dataset](actions/download-canada-daily-as-reported-shareprices-dataset.md) | read | Retrieves the Canada daily as reported shareprices dataset from SimFin. |
| [Download Canada daily derived shareprices dataset](actions/download-canada-daily-derived-shareprices-dataset.md) | read | Retrieves the Canada daily derived shareprices dataset from SimFin. |
| [Download Canada daily shareprices dataset](actions/download-canada-daily-shareprices-dataset.md) | read | Retrieves the Canada daily shareprices dataset from SimFin. |
| [Download Canada latest as reported derived shareprices dataset](actions/download-canada-latest-as-reported-derived-shareprices-dataset.md) | read | Retrieves the Canada latest as reported derived shareprices dataset from SimFin. |
| [Download Canada latest as reported shareprices dataset](actions/download-canada-latest-as-reported-shareprices-dataset.md) | read | Retrieves the Canada latest as reported shareprices dataset from SimFin. |
| [Download Canada latest derived shareprices dataset](actions/download-canada-latest-derived-shareprices-dataset.md) | read | Retrieves the Canada latest derived shareprices dataset from SimFin. |
| [Download Canada latest shareprices dataset](actions/download-canada-latest-shareprices-dataset.md) | read | Retrieves the Canada latest shareprices dataset from SimFin. |
| [Download Canada quarterly as reported balance dataset](actions/download-canada-quarterly-as-reported-balance-dataset.md) | read | Retrieves the Canada quarterly as reported balance dataset from SimFin. |
| [Download Canada quarterly as reported bank balance dataset](actions/download-canada-quarterly-as-reported-bank-balance-dataset.md) | read | Retrieves the Canada quarterly as reported bank balance dataset from SimFin. |
| [Download Canada quarterly as reported bank cashflow dataset](actions/download-canada-quarterly-as-reported-bank-cashflow-dataset.md) | read | Retrieves the Canada quarterly as reported bank cashflow dataset from SimFin. |
| [Download Canada quarterly as reported bank derived fundamentals dataset](actions/download-canada-quarterly-as-reported-bank-derived-fundamentals-dataset.md) | read | Retrieves the Canada quarterly as reported bank derived fundamentals dataset from SimFin. |
| [Download Canada quarterly as reported bank income dataset](actions/download-canada-quarterly-as-reported-bank-income-dataset.md) | read | Retrieves the Canada quarterly as reported bank income dataset from SimFin. |
| [Download Canada quarterly as reported cashflow dataset](actions/download-canada-quarterly-as-reported-cashflow-dataset.md) | read | Retrieves the Canada quarterly as reported cashflow dataset from SimFin. |
| [Download Canada quarterly as reported derived fundamentals dataset](actions/download-canada-quarterly-as-reported-derived-fundamentals-dataset.md) | read | Retrieves the Canada quarterly as reported derived fundamentals dataset from SimFin. |
| [Download Canada quarterly as reported income dataset](actions/download-canada-quarterly-as-reported-income-dataset.md) | read | Retrieves the Canada quarterly as reported income dataset from SimFin. |
| [Download Canada quarterly as reported insurance balance dataset](actions/download-canada-quarterly-as-reported-insurance-balance-dataset.md) | read | Retrieves the Canada quarterly as reported insurance balance dataset from SimFin. |
| [Download Canada quarterly as reported insurance cashflow dataset](actions/download-canada-quarterly-as-reported-insurance-cashflow-dataset.md) | read | Retrieves the Canada quarterly as reported insurance cashflow dataset from SimFin. |
| [Download Canada quarterly as reported insurance derived fundamentals dataset](actions/download-canada-quarterly-as-reported-insurance-derived-fundamentals-dataset.md) | read | Retrieves the Canada quarterly as reported insurance derived fundamentals dataset from SimFin. |
| [Download Canada quarterly as reported insurance income dataset](actions/download-canada-quarterly-as-reported-insurance-income-dataset.md) | read | Retrieves the Canada quarterly as reported insurance income dataset from SimFin. |
| [Download Canada quarterly balance dataset](actions/download-canada-quarterly-balance-dataset.md) | read | Retrieves the Canada quarterly balance dataset from SimFin. |
| [Download Canada quarterly bank balance dataset](actions/download-canada-quarterly-bank-balance-dataset.md) | read | Retrieves the Canada quarterly bank balance dataset from SimFin. |
| [Download Canada quarterly bank cashflow dataset](actions/download-canada-quarterly-bank-cashflow-dataset.md) | read | Retrieves the Canada quarterly bank cashflow dataset from SimFin. |
| [Download Canada quarterly bank derived fundamentals dataset](actions/download-canada-quarterly-bank-derived-fundamentals-dataset.md) | read | Retrieves the Canada quarterly bank derived fundamentals dataset from SimFin. |
| [Download Canada quarterly bank income dataset](actions/download-canada-quarterly-bank-income-dataset.md) | read | Retrieves the Canada quarterly bank income dataset from SimFin. |
| [Download Canada quarterly cashflow dataset](actions/download-canada-quarterly-cashflow-dataset.md) | read | Retrieves the Canada quarterly cashflow dataset from SimFin. |
| [Download Canada quarterly derived fundamentals dataset](actions/download-canada-quarterly-derived-fundamentals-dataset.md) | read | Retrieves the Canada quarterly derived fundamentals dataset from SimFin. |
| [Download Canada quarterly full as reported balance dataset](actions/download-canada-quarterly-full-as-reported-balance-dataset.md) | read | Retrieves the Canada quarterly full as reported balance dataset from SimFin. |
| [Download Canada quarterly full as reported bank balance dataset](actions/download-canada-quarterly-full-as-reported-bank-balance-dataset.md) | read | Retrieves the Canada quarterly full as reported bank balance dataset from SimFin. |
| [Download Canada quarterly full as reported bank cashflow dataset](actions/download-canada-quarterly-full-as-reported-bank-cashflow-dataset.md) | read | Retrieves the Canada quarterly full as reported bank cashflow dataset from SimFin. |
| [Download Canada quarterly full as reported bank derived fundamentals dataset](actions/download-canada-quarterly-full-as-reported-bank-derived-fundamentals-dataset.md) | read | Retrieves the Canada quarterly full as reported bank derived fundamentals dataset from SimFin. |
| [Download Canada quarterly full as reported bank income dataset](actions/download-canada-quarterly-full-as-reported-bank-income-dataset.md) | read | Retrieves the Canada quarterly full as reported bank income dataset from SimFin. |
| [Download Canada quarterly full as reported cashflow dataset](actions/download-canada-quarterly-full-as-reported-cashflow-dataset.md) | read | Retrieves the Canada quarterly full as reported cashflow dataset from SimFin. |
| [Download Canada quarterly full as reported derived fundamentals dataset](actions/download-canada-quarterly-full-as-reported-derived-fundamentals-dataset.md) | read | Retrieves the Canada quarterly full as reported derived fundamentals dataset from SimFin. |
| [Download Canada quarterly full as reported income dataset](actions/download-canada-quarterly-full-as-reported-income-dataset.md) | read | Retrieves the Canada quarterly full as reported income dataset from SimFin. |
| [Download Canada quarterly full as reported insurance balance dataset](actions/download-canada-quarterly-full-as-reported-insurance-balance-dataset.md) | read | Retrieves the Canada quarterly full as reported insurance balance dataset from SimFin. |
| [Download Canada quarterly full as reported insurance cashflow dataset](actions/download-canada-quarterly-full-as-reported-insurance-cashflow-dataset.md) | read | Retrieves the Canada quarterly full as reported insurance cashflow dataset from SimFin. |
| [Download Canada quarterly full as reported insurance derived fundamentals dataset](actions/download-canada-quarterly-full-as-reported-insurance-derived-fundamentals-dataset.md) | read | Retrieves the Canada quarterly full as reported insurance derived fundamentals dataset from SimFin. |
| [Download Canada quarterly full as reported insurance income dataset](actions/download-canada-quarterly-full-as-reported-insurance-income-dataset.md) | read | Retrieves the Canada quarterly full as reported insurance income dataset from SimFin. |
| [Download Canada quarterly full balance dataset](actions/download-canada-quarterly-full-balance-dataset.md) | read | Retrieves the Canada quarterly full balance dataset from SimFin. |
| [Download Canada quarterly full bank balance dataset](actions/download-canada-quarterly-full-bank-balance-dataset.md) | read | Retrieves the Canada quarterly full bank balance dataset from SimFin. |
| [Download Canada quarterly full bank cashflow dataset](actions/download-canada-quarterly-full-bank-cashflow-dataset.md) | read | Retrieves the Canada quarterly full bank cashflow dataset from SimFin. |
| [Download Canada quarterly full bank derived fundamentals dataset](actions/download-canada-quarterly-full-bank-derived-fundamentals-dataset.md) | read | Retrieves the Canada quarterly full bank derived fundamentals dataset from SimFin. |
| [Download Canada quarterly full bank income dataset](actions/download-canada-quarterly-full-bank-income-dataset.md) | read | Retrieves the Canada quarterly full bank income dataset from SimFin. |
| [Download Canada quarterly full cashflow dataset](actions/download-canada-quarterly-full-cashflow-dataset.md) | read | Retrieves the Canada quarterly full cashflow dataset from SimFin. |
| [Download Canada quarterly full derived fundamentals dataset](actions/download-canada-quarterly-full-derived-fundamentals-dataset.md) | read | Retrieves the Canada quarterly full derived fundamentals dataset from SimFin. |
| [Download Canada quarterly full income dataset](actions/download-canada-quarterly-full-income-dataset.md) | read | Retrieves the Canada quarterly full income dataset from SimFin. |
| [Download Canada quarterly full insurance balance dataset](actions/download-canada-quarterly-full-insurance-balance-dataset.md) | read | Retrieves the Canada quarterly full insurance balance dataset from SimFin. |
| [Download Canada quarterly full insurance cashflow dataset](actions/download-canada-quarterly-full-insurance-cashflow-dataset.md) | read | Retrieves the Canada quarterly full insurance cashflow dataset from SimFin. |
| [Download Canada quarterly full insurance derived fundamentals dataset](actions/download-canada-quarterly-full-insurance-derived-fundamentals-dataset.md) | read | Retrieves the Canada quarterly full insurance derived fundamentals dataset from SimFin. |
| [Download Canada quarterly full insurance income dataset](actions/download-canada-quarterly-full-insurance-income-dataset.md) | read | Retrieves the Canada quarterly full insurance income dataset from SimFin. |
| [Download Canada quarterly income dataset](actions/download-canada-quarterly-income-dataset.md) | read | Retrieves the Canada quarterly income dataset from SimFin. |
| [Download Canada quarterly insurance balance dataset](actions/download-canada-quarterly-insurance-balance-dataset.md) | read | Retrieves the Canada quarterly insurance balance dataset from SimFin. |
| [Download Canada quarterly insurance cashflow dataset](actions/download-canada-quarterly-insurance-cashflow-dataset.md) | read | Retrieves the Canada quarterly insurance cashflow dataset from SimFin. |
| [Download Canada quarterly insurance derived fundamentals dataset](actions/download-canada-quarterly-insurance-derived-fundamentals-dataset.md) | read | Retrieves the Canada quarterly insurance derived fundamentals dataset from SimFin. |
| [Download Canada quarterly insurance income dataset](actions/download-canada-quarterly-insurance-income-dataset.md) | read | Retrieves the Canada quarterly insurance income dataset from SimFin. |
| [Download Canada TTM as reported balance dataset](actions/download-canada-ttm-as-reported-balance-dataset.md) | read | Retrieves the Canada TTM as reported balance dataset from SimFin. |
| [Download Canada TTM as reported bank balance dataset](actions/download-canada-ttm-as-reported-bank-balance-dataset.md) | read | Retrieves the Canada TTM as reported bank balance dataset from SimFin. |
| [Download Canada TTM as reported bank cashflow dataset](actions/download-canada-ttm-as-reported-bank-cashflow-dataset.md) | read | Retrieves the Canada TTM as reported bank cashflow dataset from SimFin. |
| [Download Canada TTM as reported bank derived fundamentals dataset](actions/download-canada-ttm-as-reported-bank-derived-fundamentals-dataset.md) | read | Retrieves the Canada TTM as reported bank derived fundamentals dataset from SimFin. |
| [Download Canada TTM as reported bank income dataset](actions/download-canada-ttm-as-reported-bank-income-dataset.md) | read | Retrieves the Canada TTM as reported bank income dataset from SimFin. |
| [Download Canada TTM as reported cashflow dataset](actions/download-canada-ttm-as-reported-cashflow-dataset.md) | read | Retrieves the Canada TTM as reported cashflow dataset from SimFin. |
| [Download Canada TTM as reported derived fundamentals dataset](actions/download-canada-ttm-as-reported-derived-fundamentals-dataset.md) | read | Retrieves the Canada TTM as reported derived fundamentals dataset from SimFin. |
| [Download Canada TTM as reported income dataset](actions/download-canada-ttm-as-reported-income-dataset.md) | read | Retrieves the Canada TTM as reported income dataset from SimFin. |
| [Download Canada TTM as reported insurance balance dataset](actions/download-canada-ttm-as-reported-insurance-balance-dataset.md) | read | Retrieves the Canada TTM as reported insurance balance dataset from SimFin. |
| [Download Canada TTM as reported insurance cashflow dataset](actions/download-canada-ttm-as-reported-insurance-cashflow-dataset.md) | read | Retrieves the Canada TTM as reported insurance cashflow dataset from SimFin. |
| [Download Canada TTM as reported insurance derived fundamentals dataset](actions/download-canada-ttm-as-reported-insurance-derived-fundamentals-dataset.md) | read | Retrieves the Canada TTM as reported insurance derived fundamentals dataset from SimFin. |
| [Download Canada TTM as reported insurance income dataset](actions/download-canada-ttm-as-reported-insurance-income-dataset.md) | read | Retrieves the Canada TTM as reported insurance income dataset from SimFin. |
| [Download Canada TTM balance dataset](actions/download-canada-ttm-balance-dataset.md) | read | Retrieves the Canada TTM balance dataset from SimFin. |
| [Download Canada TTM bank balance dataset](actions/download-canada-ttm-bank-balance-dataset.md) | read | Retrieves the Canada TTM bank balance dataset from SimFin. |
| [Download Canada TTM bank cashflow dataset](actions/download-canada-ttm-bank-cashflow-dataset.md) | read | Retrieves the Canada TTM bank cashflow dataset from SimFin. |
| [Download Canada TTM bank derived fundamentals dataset](actions/download-canada-ttm-bank-derived-fundamentals-dataset.md) | read | Retrieves the Canada TTM bank derived fundamentals dataset from SimFin. |
| [Download Canada TTM bank income dataset](actions/download-canada-ttm-bank-income-dataset.md) | read | Retrieves the Canada TTM bank income dataset from SimFin. |
| [Download Canada TTM cashflow dataset](actions/download-canada-ttm-cashflow-dataset.md) | read | Retrieves the Canada TTM cashflow dataset from SimFin. |
| [Download Canada TTM derived fundamentals dataset](actions/download-canada-ttm-derived-fundamentals-dataset.md) | read | Retrieves the Canada TTM derived fundamentals dataset from SimFin. |
| [Download Canada TTM full as reported balance dataset](actions/download-canada-ttm-full-as-reported-balance-dataset.md) | read | Retrieves the Canada TTM full as reported balance dataset from SimFin. |
| [Download Canada TTM full as reported bank balance dataset](actions/download-canada-ttm-full-as-reported-bank-balance-dataset.md) | read | Retrieves the Canada TTM full as reported bank balance dataset from SimFin. |
| [Download Canada TTM full as reported bank cashflow dataset](actions/download-canada-ttm-full-as-reported-bank-cashflow-dataset.md) | read | Retrieves the Canada TTM full as reported bank cashflow dataset from SimFin. |
| [Download Canada TTM full as reported bank derived fundamentals dataset](actions/download-canada-ttm-full-as-reported-bank-derived-fundamentals-dataset.md) | read | Retrieves the Canada TTM full as reported bank derived fundamentals dataset from SimFin. |
| [Download Canada TTM full as reported bank income dataset](actions/download-canada-ttm-full-as-reported-bank-income-dataset.md) | read | Retrieves the Canada TTM full as reported bank income dataset from SimFin. |
| [Download Canada TTM full as reported cashflow dataset](actions/download-canada-ttm-full-as-reported-cashflow-dataset.md) | read | Retrieves the Canada TTM full as reported cashflow dataset from SimFin. |
| [Download Canada TTM full as reported derived fundamentals dataset](actions/download-canada-ttm-full-as-reported-derived-fundamentals-dataset.md) | read | Retrieves the Canada TTM full as reported derived fundamentals dataset from SimFin. |
| [Download Canada TTM full as reported income dataset](actions/download-canada-ttm-full-as-reported-income-dataset.md) | read | Retrieves the Canada TTM full as reported income dataset from SimFin. |
| [Download Canada TTM full as reported insurance balance dataset](actions/download-canada-ttm-full-as-reported-insurance-balance-dataset.md) | read | Retrieves the Canada TTM full as reported insurance balance dataset from SimFin. |
| [Download Canada TTM full as reported insurance cashflow dataset](actions/download-canada-ttm-full-as-reported-insurance-cashflow-dataset.md) | read | Retrieves the Canada TTM full as reported insurance cashflow dataset from SimFin. |
| [Download Canada TTM full as reported insurance derived fundamentals dataset](actions/download-canada-ttm-full-as-reported-insurance-derived-fundamentals-dataset.md) | read | Retrieves the Canada TTM full as reported insurance derived fundamentals dataset from SimFin. |
| [Download Canada TTM full as reported insurance income dataset](actions/download-canada-ttm-full-as-reported-insurance-income-dataset.md) | read | Retrieves the Canada TTM full as reported insurance income dataset from SimFin. |
| [Download Canada TTM full balance dataset](actions/download-canada-ttm-full-balance-dataset.md) | read | Retrieves the Canada TTM full balance dataset from SimFin. |
| [Download Canada TTM full bank balance dataset](actions/download-canada-ttm-full-bank-balance-dataset.md) | read | Retrieves the Canada TTM full bank balance dataset from SimFin. |
| [Download Canada TTM full bank cashflow dataset](actions/download-canada-ttm-full-bank-cashflow-dataset.md) | read | Retrieves the Canada TTM full bank cashflow dataset from SimFin. |
| [Download Canada TTM full bank derived fundamentals dataset](actions/download-canada-ttm-full-bank-derived-fundamentals-dataset.md) | read | Retrieves the Canada TTM full bank derived fundamentals dataset from SimFin. |
| [Download Canada TTM full bank income dataset](actions/download-canada-ttm-full-bank-income-dataset.md) | read | Retrieves the Canada TTM full bank income dataset from SimFin. |
| [Download Canada TTM full cashflow dataset](actions/download-canada-ttm-full-cashflow-dataset.md) | read | Retrieves the Canada TTM full cashflow dataset from SimFin. |
| [Download Canada TTM full derived fundamentals dataset](actions/download-canada-ttm-full-derived-fundamentals-dataset.md) | read | Retrieves the Canada TTM full derived fundamentals dataset from SimFin. |
| [Download Canada TTM full income dataset](actions/download-canada-ttm-full-income-dataset.md) | read | Retrieves the Canada TTM full income dataset from SimFin. |
| [Download Canada TTM full insurance balance dataset](actions/download-canada-ttm-full-insurance-balance-dataset.md) | read | Retrieves the Canada TTM full insurance balance dataset from SimFin. |
| [Download Canada TTM full insurance cashflow dataset](actions/download-canada-ttm-full-insurance-cashflow-dataset.md) | read | Retrieves the Canada TTM full insurance cashflow dataset from SimFin. |
| [Download Canada TTM full insurance derived fundamentals dataset](actions/download-canada-ttm-full-insurance-derived-fundamentals-dataset.md) | read | Retrieves the Canada TTM full insurance derived fundamentals dataset from SimFin. |
| [Download Canada TTM full insurance income dataset](actions/download-canada-ttm-full-insurance-income-dataset.md) | read | Retrieves the Canada TTM full insurance income dataset from SimFin. |
| [Download Canada TTM income dataset](actions/download-canada-ttm-income-dataset.md) | read | Retrieves the Canada TTM income dataset from SimFin. |
| [Download Canada TTM insurance balance dataset](actions/download-canada-ttm-insurance-balance-dataset.md) | read | Retrieves the Canada TTM insurance balance dataset from SimFin. |
| [Download Canada TTM insurance cashflow dataset](actions/download-canada-ttm-insurance-cashflow-dataset.md) | read | Retrieves the Canada TTM insurance cashflow dataset from SimFin. |
| [Download Canada TTM insurance derived fundamentals dataset](actions/download-canada-ttm-insurance-derived-fundamentals-dataset.md) | read | Retrieves the Canada TTM insurance derived fundamentals dataset from SimFin. |
| [Download Canada TTM insurance income dataset](actions/download-canada-ttm-insurance-income-dataset.md) | read | Retrieves the Canada TTM insurance income dataset from SimFin. |
| [Download China annual as reported balance dataset](actions/download-china-annual-as-reported-balance-dataset.md) | read | Retrieves the China annual as reported balance dataset from SimFin. |
| [Download China annual as reported bank balance dataset](actions/download-china-annual-as-reported-bank-balance-dataset.md) | read | Retrieves the China annual as reported bank balance dataset from SimFin. |
| [Download China annual as reported bank cashflow dataset](actions/download-china-annual-as-reported-bank-cashflow-dataset.md) | read | Retrieves the China annual as reported bank cashflow dataset from SimFin. |
| [Download China annual as reported bank derived fundamentals dataset](actions/download-china-annual-as-reported-bank-derived-fundamentals-dataset.md) | read | Retrieves the China annual as reported bank derived fundamentals dataset from SimFin. |
| [Download China annual as reported bank income dataset](actions/download-china-annual-as-reported-bank-income-dataset.md) | read | Retrieves the China annual as reported bank income dataset from SimFin. |
| [Download China annual as reported cashflow dataset](actions/download-china-annual-as-reported-cashflow-dataset.md) | read | Retrieves the China annual as reported cashflow dataset from SimFin. |
| [Download China annual as reported derived fundamentals dataset](actions/download-china-annual-as-reported-derived-fundamentals-dataset.md) | read | Retrieves the China annual as reported derived fundamentals dataset from SimFin. |
| [Download China annual as reported income dataset](actions/download-china-annual-as-reported-income-dataset.md) | read | Retrieves the China annual as reported income dataset from SimFin. |
| [Download China annual as reported insurance balance dataset](actions/download-china-annual-as-reported-insurance-balance-dataset.md) | read | Retrieves the China annual as reported insurance balance dataset from SimFin. |
| [Download China annual as reported insurance cashflow dataset](actions/download-china-annual-as-reported-insurance-cashflow-dataset.md) | read | Retrieves the China annual as reported insurance cashflow dataset from SimFin. |
| [Download China annual as reported insurance derived fundamentals dataset](actions/download-china-annual-as-reported-insurance-derived-fundamentals-dataset.md) | read | Retrieves the China annual as reported insurance derived fundamentals dataset from SimFin. |
| [Download China annual as reported insurance income dataset](actions/download-china-annual-as-reported-insurance-income-dataset.md) | read | Retrieves the China annual as reported insurance income dataset from SimFin. |
| [Download China annual balance dataset](actions/download-china-annual-balance-dataset.md) | read | Retrieves the China annual balance dataset from SimFin. |
| [Download China annual bank balance dataset](actions/download-china-annual-bank-balance-dataset.md) | read | Retrieves the China annual bank balance dataset from SimFin. |
| [Download China annual bank cashflow dataset](actions/download-china-annual-bank-cashflow-dataset.md) | read | Retrieves the China annual bank cashflow dataset from SimFin. |
| [Download China annual bank derived fundamentals dataset](actions/download-china-annual-bank-derived-fundamentals-dataset.md) | read | Retrieves the China annual bank derived fundamentals dataset from SimFin. |
| [Download China annual bank income dataset](actions/download-china-annual-bank-income-dataset.md) | read | Retrieves the China annual bank income dataset from SimFin. |
| [Download China annual cashflow dataset](actions/download-china-annual-cashflow-dataset.md) | read | Retrieves the China annual cashflow dataset from SimFin. |
| [Download China annual derived fundamentals dataset](actions/download-china-annual-derived-fundamentals-dataset.md) | read | Retrieves the China annual derived fundamentals dataset from SimFin. |
| [Download China annual full as reported balance dataset](actions/download-china-annual-full-as-reported-balance-dataset.md) | read | Retrieves the China annual full as reported balance dataset from SimFin. |
| [Download China annual full as reported bank balance dataset](actions/download-china-annual-full-as-reported-bank-balance-dataset.md) | read | Retrieves the China annual full as reported bank balance dataset from SimFin. |
| [Download China annual full as reported bank cashflow dataset](actions/download-china-annual-full-as-reported-bank-cashflow-dataset.md) | read | Retrieves the China annual full as reported bank cashflow dataset from SimFin. |
| [Download China annual full as reported bank derived fundamentals dataset](actions/download-china-annual-full-as-reported-bank-derived-fundamentals-dataset.md) | read | Retrieves the China annual full as reported bank derived fundamentals dataset from SimFin. |
| [Download China annual full as reported bank income dataset](actions/download-china-annual-full-as-reported-bank-income-dataset.md) | read | Retrieves the China annual full as reported bank income dataset from SimFin. |
| [Download China annual full as reported cashflow dataset](actions/download-china-annual-full-as-reported-cashflow-dataset.md) | read | Retrieves the China annual full as reported cashflow dataset from SimFin. |
| [Download China annual full as reported derived fundamentals dataset](actions/download-china-annual-full-as-reported-derived-fundamentals-dataset.md) | read | Retrieves the China annual full as reported derived fundamentals dataset from SimFin. |
| [Download China annual full as reported income dataset](actions/download-china-annual-full-as-reported-income-dataset.md) | read | Retrieves the China annual full as reported income dataset from SimFin. |
| [Download China annual full as reported insurance balance dataset](actions/download-china-annual-full-as-reported-insurance-balance-dataset.md) | read | Retrieves the China annual full as reported insurance balance dataset from SimFin. |
| [Download China annual full as reported insurance cashflow dataset](actions/download-china-annual-full-as-reported-insurance-cashflow-dataset.md) | read | Retrieves the China annual full as reported insurance cashflow dataset from SimFin. |
| [Download China annual full as reported insurance derived fundamentals dataset](actions/download-china-annual-full-as-reported-insurance-derived-fundamentals-dataset.md) | read | Retrieves the China annual full as reported insurance derived fundamentals dataset from SimFin. |
| [Download China annual full as reported insurance income dataset](actions/download-china-annual-full-as-reported-insurance-income-dataset.md) | read | Retrieves the China annual full as reported insurance income dataset from SimFin. |
| [Download China annual full balance dataset](actions/download-china-annual-full-balance-dataset.md) | read | Retrieves the China annual full balance dataset from SimFin. |
| [Download China annual full bank balance dataset](actions/download-china-annual-full-bank-balance-dataset.md) | read | Retrieves the China annual full bank balance dataset from SimFin. |
| [Download China annual full bank cashflow dataset](actions/download-china-annual-full-bank-cashflow-dataset.md) | read | Retrieves the China annual full bank cashflow dataset from SimFin. |
| [Download China annual full bank derived fundamentals dataset](actions/download-china-annual-full-bank-derived-fundamentals-dataset.md) | read | Retrieves the China annual full bank derived fundamentals dataset from SimFin. |
| [Download China annual full bank income dataset](actions/download-china-annual-full-bank-income-dataset.md) | read | Retrieves the China annual full bank income dataset from SimFin. |
| [Download China annual full cashflow dataset](actions/download-china-annual-full-cashflow-dataset.md) | read | Retrieves the China annual full cashflow dataset from SimFin. |
| [Download China annual full derived fundamentals dataset](actions/download-china-annual-full-derived-fundamentals-dataset.md) | read | Retrieves the China annual full derived fundamentals dataset from SimFin. |
| [Download China annual full income dataset](actions/download-china-annual-full-income-dataset.md) | read | Retrieves the China annual full income dataset from SimFin. |
| [Download China annual full insurance balance dataset](actions/download-china-annual-full-insurance-balance-dataset.md) | read | Retrieves the China annual full insurance balance dataset from SimFin. |
| [Download China annual full insurance cashflow dataset](actions/download-china-annual-full-insurance-cashflow-dataset.md) | read | Retrieves the China annual full insurance cashflow dataset from SimFin. |
| [Download China annual full insurance derived fundamentals dataset](actions/download-china-annual-full-insurance-derived-fundamentals-dataset.md) | read | Retrieves the China annual full insurance derived fundamentals dataset from SimFin. |
| [Download China annual full insurance income dataset](actions/download-china-annual-full-insurance-income-dataset.md) | read | Retrieves the China annual full insurance income dataset from SimFin. |
| [Download China annual income dataset](actions/download-china-annual-income-dataset.md) | read | Retrieves the China annual income dataset from SimFin. |
| [Download China annual insurance balance dataset](actions/download-china-annual-insurance-balance-dataset.md) | read | Retrieves the China annual insurance balance dataset from SimFin. |
| [Download China annual insurance cashflow dataset](actions/download-china-annual-insurance-cashflow-dataset.md) | read | Retrieves the China annual insurance cashflow dataset from SimFin. |
| [Download China annual insurance derived fundamentals dataset](actions/download-china-annual-insurance-derived-fundamentals-dataset.md) | read | Retrieves the China annual insurance derived fundamentals dataset from SimFin. |
| [Download China annual insurance income dataset](actions/download-china-annual-insurance-income-dataset.md) | read | Retrieves the China annual insurance income dataset from SimFin. |
| [Download China companies dataset](actions/download-china-companies-dataset.md) | read | Retrieves the China companies dataset from SimFin. |
| [Download China daily as reported derived shareprices dataset](actions/download-china-daily-as-reported-derived-shareprices-dataset.md) | read | Retrieves the China daily as reported derived shareprices dataset from SimFin. |
| [Download China daily as reported shareprices dataset](actions/download-china-daily-as-reported-shareprices-dataset.md) | read | Retrieves the China daily as reported shareprices dataset from SimFin. |
| [Download China daily derived shareprices dataset](actions/download-china-daily-derived-shareprices-dataset.md) | read | Retrieves the China daily derived shareprices dataset from SimFin. |
| [Download China daily shareprices dataset](actions/download-china-daily-shareprices-dataset.md) | read | Retrieves the China daily shareprices dataset from SimFin. |
| [Download China latest as reported derived shareprices dataset](actions/download-china-latest-as-reported-derived-shareprices-dataset.md) | read | Retrieves the China latest as reported derived shareprices dataset from SimFin. |
| [Download China latest as reported shareprices dataset](actions/download-china-latest-as-reported-shareprices-dataset.md) | read | Retrieves the China latest as reported shareprices dataset from SimFin. |
| [Download China latest derived shareprices dataset](actions/download-china-latest-derived-shareprices-dataset.md) | read | Retrieves the China latest derived shareprices dataset from SimFin. |
| [Download China latest shareprices dataset](actions/download-china-latest-shareprices-dataset.md) | read | Retrieves the China latest shareprices dataset from SimFin. |
| [Download China quarterly as reported balance dataset](actions/download-china-quarterly-as-reported-balance-dataset.md) | read | Retrieves the China quarterly as reported balance dataset from SimFin. |
| [Download China quarterly as reported bank balance dataset](actions/download-china-quarterly-as-reported-bank-balance-dataset.md) | read | Retrieves the China quarterly as reported bank balance dataset from SimFin. |
| [Download China quarterly as reported bank cashflow dataset](actions/download-china-quarterly-as-reported-bank-cashflow-dataset.md) | read | Retrieves the China quarterly as reported bank cashflow dataset from SimFin. |
| [Download China quarterly as reported bank derived fundamentals dataset](actions/download-china-quarterly-as-reported-bank-derived-fundamentals-dataset.md) | read | Retrieves the China quarterly as reported bank derived fundamentals dataset from SimFin. |
| [Download China quarterly as reported bank income dataset](actions/download-china-quarterly-as-reported-bank-income-dataset.md) | read | Retrieves the China quarterly as reported bank income dataset from SimFin. |
| [Download China quarterly as reported cashflow dataset](actions/download-china-quarterly-as-reported-cashflow-dataset.md) | read | Retrieves the China quarterly as reported cashflow dataset from SimFin. |
| [Download China quarterly as reported derived fundamentals dataset](actions/download-china-quarterly-as-reported-derived-fundamentals-dataset.md) | read | Retrieves the China quarterly as reported derived fundamentals dataset from SimFin. |
| [Download China quarterly as reported income dataset](actions/download-china-quarterly-as-reported-income-dataset.md) | read | Retrieves the China quarterly as reported income dataset from SimFin. |
| [Download China quarterly as reported insurance balance dataset](actions/download-china-quarterly-as-reported-insurance-balance-dataset.md) | read | Retrieves the China quarterly as reported insurance balance dataset from SimFin. |
| [Download China quarterly as reported insurance cashflow dataset](actions/download-china-quarterly-as-reported-insurance-cashflow-dataset.md) | read | Retrieves the China quarterly as reported insurance cashflow dataset from SimFin. |
| [Download China quarterly as reported insurance derived fundamentals dataset](actions/download-china-quarterly-as-reported-insurance-derived-fundamentals-dataset.md) | read | Retrieves the China quarterly as reported insurance derived fundamentals dataset from SimFin. |
| [Download China quarterly as reported insurance income dataset](actions/download-china-quarterly-as-reported-insurance-income-dataset.md) | read | Retrieves the China quarterly as reported insurance income dataset from SimFin. |
| [Download China quarterly balance dataset](actions/download-china-quarterly-balance-dataset.md) | read | Retrieves the China quarterly balance dataset from SimFin. |
| [Download China quarterly bank balance dataset](actions/download-china-quarterly-bank-balance-dataset.md) | read | Retrieves the China quarterly bank balance dataset from SimFin. |
| [Download China quarterly bank cashflow dataset](actions/download-china-quarterly-bank-cashflow-dataset.md) | read | Retrieves the China quarterly bank cashflow dataset from SimFin. |
| [Download China quarterly bank derived fundamentals dataset](actions/download-china-quarterly-bank-derived-fundamentals-dataset.md) | read | Retrieves the China quarterly bank derived fundamentals dataset from SimFin. |
| [Download China quarterly bank income dataset](actions/download-china-quarterly-bank-income-dataset.md) | read | Retrieves the China quarterly bank income dataset from SimFin. |
| [Download China quarterly cashflow dataset](actions/download-china-quarterly-cashflow-dataset.md) | read | Retrieves the China quarterly cashflow dataset from SimFin. |
| [Download China quarterly derived fundamentals dataset](actions/download-china-quarterly-derived-fundamentals-dataset.md) | read | Retrieves the China quarterly derived fundamentals dataset from SimFin. |
| [Download China quarterly full as reported balance dataset](actions/download-china-quarterly-full-as-reported-balance-dataset.md) | read | Retrieves the China quarterly full as reported balance dataset from SimFin. |
| [Download China quarterly full as reported bank balance dataset](actions/download-china-quarterly-full-as-reported-bank-balance-dataset.md) | read | Retrieves the China quarterly full as reported bank balance dataset from SimFin. |
| [Download China quarterly full as reported bank cashflow dataset](actions/download-china-quarterly-full-as-reported-bank-cashflow-dataset.md) | read | Retrieves the China quarterly full as reported bank cashflow dataset from SimFin. |
| [Download China quarterly full as reported bank derived fundamentals dataset](actions/download-china-quarterly-full-as-reported-bank-derived-fundamentals-dataset.md) | read | Retrieves the China quarterly full as reported bank derived fundamentals dataset from SimFin. |
| [Download China quarterly full as reported bank income dataset](actions/download-china-quarterly-full-as-reported-bank-income-dataset.md) | read | Retrieves the China quarterly full as reported bank income dataset from SimFin. |
| [Download China quarterly full as reported cashflow dataset](actions/download-china-quarterly-full-as-reported-cashflow-dataset.md) | read | Retrieves the China quarterly full as reported cashflow dataset from SimFin. |
| [Download China quarterly full as reported derived fundamentals dataset](actions/download-china-quarterly-full-as-reported-derived-fundamentals-dataset.md) | read | Retrieves the China quarterly full as reported derived fundamentals dataset from SimFin. |
| [Download China quarterly full as reported income dataset](actions/download-china-quarterly-full-as-reported-income-dataset.md) | read | Retrieves the China quarterly full as reported income dataset from SimFin. |
| [Download China quarterly full as reported insurance balance dataset](actions/download-china-quarterly-full-as-reported-insurance-balance-dataset.md) | read | Retrieves the China quarterly full as reported insurance balance dataset from SimFin. |
| [Download China quarterly full as reported insurance cashflow dataset](actions/download-china-quarterly-full-as-reported-insurance-cashflow-dataset.md) | read | Retrieves the China quarterly full as reported insurance cashflow dataset from SimFin. |
| [Download China quarterly full as reported insurance derived fundamentals dataset](actions/download-china-quarterly-full-as-reported-insurance-derived-fundamentals-dataset.md) | read | Retrieves the China quarterly full as reported insurance derived fundamentals dataset from SimFin. |
| [Download China quarterly full as reported insurance income dataset](actions/download-china-quarterly-full-as-reported-insurance-income-dataset.md) | read | Retrieves the China quarterly full as reported insurance income dataset from SimFin. |
| [Download China quarterly full balance dataset](actions/download-china-quarterly-full-balance-dataset.md) | read | Retrieves the China quarterly full balance dataset from SimFin. |
| [Download China quarterly full bank balance dataset](actions/download-china-quarterly-full-bank-balance-dataset.md) | read | Retrieves the China quarterly full bank balance dataset from SimFin. |
| [Download China quarterly full bank cashflow dataset](actions/download-china-quarterly-full-bank-cashflow-dataset.md) | read | Retrieves the China quarterly full bank cashflow dataset from SimFin. |
| [Download China quarterly full bank derived fundamentals dataset](actions/download-china-quarterly-full-bank-derived-fundamentals-dataset.md) | read | Retrieves the China quarterly full bank derived fundamentals dataset from SimFin. |
| [Download China quarterly full bank income dataset](actions/download-china-quarterly-full-bank-income-dataset.md) | read | Retrieves the China quarterly full bank income dataset from SimFin. |
| [Download China quarterly full cashflow dataset](actions/download-china-quarterly-full-cashflow-dataset.md) | read | Retrieves the China quarterly full cashflow dataset from SimFin. |
| [Download China quarterly full derived fundamentals dataset](actions/download-china-quarterly-full-derived-fundamentals-dataset.md) | read | Retrieves the China quarterly full derived fundamentals dataset from SimFin. |
| [Download China quarterly full income dataset](actions/download-china-quarterly-full-income-dataset.md) | read | Retrieves the China quarterly full income dataset from SimFin. |
| [Download China quarterly full insurance balance dataset](actions/download-china-quarterly-full-insurance-balance-dataset.md) | read | Retrieves the China quarterly full insurance balance dataset from SimFin. |
| [Download China quarterly full insurance cashflow dataset](actions/download-china-quarterly-full-insurance-cashflow-dataset.md) | read | Retrieves the China quarterly full insurance cashflow dataset from SimFin. |
| [Download China quarterly full insurance derived fundamentals dataset](actions/download-china-quarterly-full-insurance-derived-fundamentals-dataset.md) | read | Retrieves the China quarterly full insurance derived fundamentals dataset from SimFin. |
| [Download China quarterly full insurance income dataset](actions/download-china-quarterly-full-insurance-income-dataset.md) | read | Retrieves the China quarterly full insurance income dataset from SimFin. |
| [Download China quarterly income dataset](actions/download-china-quarterly-income-dataset.md) | read | Retrieves the China quarterly income dataset from SimFin. |
| [Download China quarterly insurance balance dataset](actions/download-china-quarterly-insurance-balance-dataset.md) | read | Retrieves the China quarterly insurance balance dataset from SimFin. |
| [Download China quarterly insurance cashflow dataset](actions/download-china-quarterly-insurance-cashflow-dataset.md) | read | Retrieves the China quarterly insurance cashflow dataset from SimFin. |
| [Download China quarterly insurance derived fundamentals dataset](actions/download-china-quarterly-insurance-derived-fundamentals-dataset.md) | read | Retrieves the China quarterly insurance derived fundamentals dataset from SimFin. |
| [Download China quarterly insurance income dataset](actions/download-china-quarterly-insurance-income-dataset.md) | read | Retrieves the China quarterly insurance income dataset from SimFin. |
| [Download China TTM as reported balance dataset](actions/download-china-ttm-as-reported-balance-dataset.md) | read | Retrieves the China TTM as reported balance dataset from SimFin. |
| [Download China TTM as reported bank balance dataset](actions/download-china-ttm-as-reported-bank-balance-dataset.md) | read | Retrieves the China TTM as reported bank balance dataset from SimFin. |
| [Download China TTM as reported bank cashflow dataset](actions/download-china-ttm-as-reported-bank-cashflow-dataset.md) | read | Retrieves the China TTM as reported bank cashflow dataset from SimFin. |
| [Download China TTM as reported bank derived fundamentals dataset](actions/download-china-ttm-as-reported-bank-derived-fundamentals-dataset.md) | read | Retrieves the China TTM as reported bank derived fundamentals dataset from SimFin. |
| [Download China TTM as reported bank income dataset](actions/download-china-ttm-as-reported-bank-income-dataset.md) | read | Retrieves the China TTM as reported bank income dataset from SimFin. |
| [Download China TTM as reported cashflow dataset](actions/download-china-ttm-as-reported-cashflow-dataset.md) | read | Retrieves the China TTM as reported cashflow dataset from SimFin. |
| [Download China TTM as reported derived fundamentals dataset](actions/download-china-ttm-as-reported-derived-fundamentals-dataset.md) | read | Retrieves the China TTM as reported derived fundamentals dataset from SimFin. |
| [Download China TTM as reported income dataset](actions/download-china-ttm-as-reported-income-dataset.md) | read | Retrieves the China TTM as reported income dataset from SimFin. |
| [Download China TTM as reported insurance balance dataset](actions/download-china-ttm-as-reported-insurance-balance-dataset.md) | read | Retrieves the China TTM as reported insurance balance dataset from SimFin. |
| [Download China TTM as reported insurance cashflow dataset](actions/download-china-ttm-as-reported-insurance-cashflow-dataset.md) | read | Retrieves the China TTM as reported insurance cashflow dataset from SimFin. |
| [Download China TTM as reported insurance derived fundamentals dataset](actions/download-china-ttm-as-reported-insurance-derived-fundamentals-dataset.md) | read | Retrieves the China TTM as reported insurance derived fundamentals dataset from SimFin. |
| [Download China TTM as reported insurance income dataset](actions/download-china-ttm-as-reported-insurance-income-dataset.md) | read | Retrieves the China TTM as reported insurance income dataset from SimFin. |
| [Download China TTM balance dataset](actions/download-china-ttm-balance-dataset.md) | read | Retrieves the China TTM balance dataset from SimFin. |
| [Download China TTM bank balance dataset](actions/download-china-ttm-bank-balance-dataset.md) | read | Retrieves the China TTM bank balance dataset from SimFin. |
| [Download China TTM bank cashflow dataset](actions/download-china-ttm-bank-cashflow-dataset.md) | read | Retrieves the China TTM bank cashflow dataset from SimFin. |
| [Download China TTM bank derived fundamentals dataset](actions/download-china-ttm-bank-derived-fundamentals-dataset.md) | read | Retrieves the China TTM bank derived fundamentals dataset from SimFin. |
| [Download China TTM bank income dataset](actions/download-china-ttm-bank-income-dataset.md) | read | Retrieves the China TTM bank income dataset from SimFin. |
| [Download China TTM cashflow dataset](actions/download-china-ttm-cashflow-dataset.md) | read | Retrieves the China TTM cashflow dataset from SimFin. |
| [Download China TTM derived fundamentals dataset](actions/download-china-ttm-derived-fundamentals-dataset.md) | read | Retrieves the China TTM derived fundamentals dataset from SimFin. |
| [Download China TTM full as reported balance dataset](actions/download-china-ttm-full-as-reported-balance-dataset.md) | read | Retrieves the China TTM full as reported balance dataset from SimFin. |
| [Download China TTM full as reported bank balance dataset](actions/download-china-ttm-full-as-reported-bank-balance-dataset.md) | read | Retrieves the China TTM full as reported bank balance dataset from SimFin. |
| [Download China TTM full as reported bank cashflow dataset](actions/download-china-ttm-full-as-reported-bank-cashflow-dataset.md) | read | Retrieves the China TTM full as reported bank cashflow dataset from SimFin. |
| [Download China TTM full as reported bank derived fundamentals dataset](actions/download-china-ttm-full-as-reported-bank-derived-fundamentals-dataset.md) | read | Retrieves the China TTM full as reported bank derived fundamentals dataset from SimFin. |
| [Download China TTM full as reported bank income dataset](actions/download-china-ttm-full-as-reported-bank-income-dataset.md) | read | Retrieves the China TTM full as reported bank income dataset from SimFin. |
| [Download China TTM full as reported cashflow dataset](actions/download-china-ttm-full-as-reported-cashflow-dataset.md) | read | Retrieves the China TTM full as reported cashflow dataset from SimFin. |
| [Download China TTM full as reported derived fundamentals dataset](actions/download-china-ttm-full-as-reported-derived-fundamentals-dataset.md) | read | Retrieves the China TTM full as reported derived fundamentals dataset from SimFin. |
| [Download China TTM full as reported income dataset](actions/download-china-ttm-full-as-reported-income-dataset.md) | read | Retrieves the China TTM full as reported income dataset from SimFin. |
| [Download China TTM full as reported insurance balance dataset](actions/download-china-ttm-full-as-reported-insurance-balance-dataset.md) | read | Retrieves the China TTM full as reported insurance balance dataset from SimFin. |
| [Download China TTM full as reported insurance cashflow dataset](actions/download-china-ttm-full-as-reported-insurance-cashflow-dataset.md) | read | Retrieves the China TTM full as reported insurance cashflow dataset from SimFin. |
| [Download China TTM full as reported insurance derived fundamentals dataset](actions/download-china-ttm-full-as-reported-insurance-derived-fundamentals-dataset.md) | read | Retrieves the China TTM full as reported insurance derived fundamentals dataset from SimFin. |
| [Download China TTM full as reported insurance income dataset](actions/download-china-ttm-full-as-reported-insurance-income-dataset.md) | read | Retrieves the China TTM full as reported insurance income dataset from SimFin. |
| [Download China TTM full balance dataset](actions/download-china-ttm-full-balance-dataset.md) | read | Retrieves the China TTM full balance dataset from SimFin. |
| [Download China TTM full bank balance dataset](actions/download-china-ttm-full-bank-balance-dataset.md) | read | Retrieves the China TTM full bank balance dataset from SimFin. |
| [Download China TTM full bank cashflow dataset](actions/download-china-ttm-full-bank-cashflow-dataset.md) | read | Retrieves the China TTM full bank cashflow dataset from SimFin. |
| [Download China TTM full bank derived fundamentals dataset](actions/download-china-ttm-full-bank-derived-fundamentals-dataset.md) | read | Retrieves the China TTM full bank derived fundamentals dataset from SimFin. |
| [Download China TTM full bank income dataset](actions/download-china-ttm-full-bank-income-dataset.md) | read | Retrieves the China TTM full bank income dataset from SimFin. |
| [Download China TTM full cashflow dataset](actions/download-china-ttm-full-cashflow-dataset.md) | read | Retrieves the China TTM full cashflow dataset from SimFin. |
| [Download China TTM full derived fundamentals dataset](actions/download-china-ttm-full-derived-fundamentals-dataset.md) | read | Retrieves the China TTM full derived fundamentals dataset from SimFin. |
| [Download China TTM full income dataset](actions/download-china-ttm-full-income-dataset.md) | read | Retrieves the China TTM full income dataset from SimFin. |
| [Download China TTM full insurance balance dataset](actions/download-china-ttm-full-insurance-balance-dataset.md) | read | Retrieves the China TTM full insurance balance dataset from SimFin. |
| [Download China TTM full insurance cashflow dataset](actions/download-china-ttm-full-insurance-cashflow-dataset.md) | read | Retrieves the China TTM full insurance cashflow dataset from SimFin. |
| [Download China TTM full insurance derived fundamentals dataset](actions/download-china-ttm-full-insurance-derived-fundamentals-dataset.md) | read | Retrieves the China TTM full insurance derived fundamentals dataset from SimFin. |
| [Download China TTM full insurance income dataset](actions/download-china-ttm-full-insurance-income-dataset.md) | read | Retrieves the China TTM full insurance income dataset from SimFin. |
| [Download China TTM income dataset](actions/download-china-ttm-income-dataset.md) | read | Retrieves the China TTM income dataset from SimFin. |
| [Download China TTM insurance balance dataset](actions/download-china-ttm-insurance-balance-dataset.md) | read | Retrieves the China TTM insurance balance dataset from SimFin. |
| [Download China TTM insurance cashflow dataset](actions/download-china-ttm-insurance-cashflow-dataset.md) | read | Retrieves the China TTM insurance cashflow dataset from SimFin. |
| [Download China TTM insurance derived fundamentals dataset](actions/download-china-ttm-insurance-derived-fundamentals-dataset.md) | read | Retrieves the China TTM insurance derived fundamentals dataset from SimFin. |
| [Download China TTM insurance income dataset](actions/download-china-ttm-insurance-income-dataset.md) | read | Retrieves the China TTM insurance income dataset from SimFin. |
| [Download Germany annual as reported balance dataset](actions/download-germany-annual-as-reported-balance-dataset.md) | read | Retrieves the Germany annual as reported balance dataset from SimFin. |
| [Download Germany annual as reported bank balance dataset](actions/download-germany-annual-as-reported-bank-balance-dataset.md) | read | Retrieves the Germany annual as reported bank balance dataset from SimFin. |
| [Download Germany annual as reported bank cashflow dataset](actions/download-germany-annual-as-reported-bank-cashflow-dataset.md) | read | Retrieves the Germany annual as reported bank cashflow dataset from SimFin. |
| [Download Germany annual as reported bank derived fundamentals dataset](actions/download-germany-annual-as-reported-bank-derived-fundamentals-dataset.md) | read | Retrieves the Germany annual as reported bank derived fundamentals dataset from SimFin. |
| [Download Germany annual as reported bank income dataset](actions/download-germany-annual-as-reported-bank-income-dataset.md) | read | Retrieves the Germany annual as reported bank income dataset from SimFin. |
| [Download Germany annual as reported cashflow dataset](actions/download-germany-annual-as-reported-cashflow-dataset.md) | read | Retrieves the Germany annual as reported cashflow dataset from SimFin. |
| [Download Germany annual as reported derived fundamentals dataset](actions/download-germany-annual-as-reported-derived-fundamentals-dataset.md) | read | Retrieves the Germany annual as reported derived fundamentals dataset from SimFin. |
| [Download Germany annual as reported income dataset](actions/download-germany-annual-as-reported-income-dataset.md) | read | Retrieves the Germany annual as reported income dataset from SimFin. |
| [Download Germany annual as reported insurance balance dataset](actions/download-germany-annual-as-reported-insurance-balance-dataset.md) | read | Retrieves the Germany annual as reported insurance balance dataset from SimFin. |
| [Download Germany annual as reported insurance cashflow dataset](actions/download-germany-annual-as-reported-insurance-cashflow-dataset.md) | read | Retrieves the Germany annual as reported insurance cashflow dataset from SimFin. |
| [Download Germany annual as reported insurance derived fundamentals dataset](actions/download-germany-annual-as-reported-insurance-derived-fundamentals-dataset.md) | read | Retrieves the Germany annual as reported insurance derived fundamentals dataset from SimFin. |
| [Download Germany annual as reported insurance income dataset](actions/download-germany-annual-as-reported-insurance-income-dataset.md) | read | Retrieves the Germany annual as reported insurance income dataset from SimFin. |
| [Download Germany annual balance dataset](actions/download-germany-annual-balance-dataset.md) | read | Retrieves the Germany annual balance dataset from SimFin. |
| [Download Germany annual bank balance dataset](actions/download-germany-annual-bank-balance-dataset.md) | read | Retrieves the Germany annual bank balance dataset from SimFin. |
| [Download Germany annual bank cashflow dataset](actions/download-germany-annual-bank-cashflow-dataset.md) | read | Retrieves the Germany annual bank cashflow dataset from SimFin. |
| [Download Germany annual bank derived fundamentals dataset](actions/download-germany-annual-bank-derived-fundamentals-dataset.md) | read | Retrieves the Germany annual bank derived fundamentals dataset from SimFin. |
| [Download Germany annual bank income dataset](actions/download-germany-annual-bank-income-dataset.md) | read | Retrieves the Germany annual bank income dataset from SimFin. |
| [Download Germany annual cashflow dataset](actions/download-germany-annual-cashflow-dataset.md) | read | Retrieves the Germany annual cashflow dataset from SimFin. |
| [Download Germany annual derived fundamentals dataset](actions/download-germany-annual-derived-fundamentals-dataset.md) | read | Retrieves the Germany annual derived fundamentals dataset from SimFin. |
| [Download Germany annual full as reported balance dataset](actions/download-germany-annual-full-as-reported-balance-dataset.md) | read | Retrieves the Germany annual full as reported balance dataset from SimFin. |
| [Download Germany annual full as reported bank balance dataset](actions/download-germany-annual-full-as-reported-bank-balance-dataset.md) | read | Retrieves the Germany annual full as reported bank balance dataset from SimFin. |
| [Download Germany annual full as reported bank cashflow dataset](actions/download-germany-annual-full-as-reported-bank-cashflow-dataset.md) | read | Retrieves the Germany annual full as reported bank cashflow dataset from SimFin. |
| [Download Germany annual full as reported bank derived fundamentals dataset](actions/download-germany-annual-full-as-reported-bank-derived-fundamentals-dataset.md) | read | Retrieves the Germany annual full as reported bank derived fundamentals dataset from SimFin. |
| [Download Germany annual full as reported bank income dataset](actions/download-germany-annual-full-as-reported-bank-income-dataset.md) | read | Retrieves the Germany annual full as reported bank income dataset from SimFin. |
| [Download Germany annual full as reported cashflow dataset](actions/download-germany-annual-full-as-reported-cashflow-dataset.md) | read | Retrieves the Germany annual full as reported cashflow dataset from SimFin. |
| [Download Germany annual full as reported derived fundamentals dataset](actions/download-germany-annual-full-as-reported-derived-fundamentals-dataset.md) | read | Retrieves the Germany annual full as reported derived fundamentals dataset from SimFin. |
| [Download Germany annual full as reported income dataset](actions/download-germany-annual-full-as-reported-income-dataset.md) | read | Retrieves the Germany annual full as reported income dataset from SimFin. |
| [Download Germany annual full as reported insurance balance dataset](actions/download-germany-annual-full-as-reported-insurance-balance-dataset.md) | read | Retrieves the Germany annual full as reported insurance balance dataset from SimFin. |
| [Download Germany annual full as reported insurance cashflow dataset](actions/download-germany-annual-full-as-reported-insurance-cashflow-dataset.md) | read | Retrieves the Germany annual full as reported insurance cashflow dataset from SimFin. |
| [Download Germany annual full as reported insurance derived fundamentals dataset](actions/download-germany-annual-full-as-reported-insurance-derived-fundamentals-dataset.md) | read | Retrieves the Germany annual full as reported insurance derived fundamentals dataset from SimFin. |
| [Download Germany annual full as reported insurance income dataset](actions/download-germany-annual-full-as-reported-insurance-income-dataset.md) | read | Retrieves the Germany annual full as reported insurance income dataset from SimFin. |
| [Download Germany annual full balance dataset](actions/download-germany-annual-full-balance-dataset.md) | read | Retrieves the Germany annual full balance dataset from SimFin. |
| [Download Germany annual full bank balance dataset](actions/download-germany-annual-full-bank-balance-dataset.md) | read | Retrieves the Germany annual full bank balance dataset from SimFin. |
| [Download Germany annual full bank cashflow dataset](actions/download-germany-annual-full-bank-cashflow-dataset.md) | read | Retrieves the Germany annual full bank cashflow dataset from SimFin. |
| [Download Germany annual full bank derived fundamentals dataset](actions/download-germany-annual-full-bank-derived-fundamentals-dataset.md) | read | Retrieves the Germany annual full bank derived fundamentals dataset from SimFin. |
| [Download Germany annual full bank income dataset](actions/download-germany-annual-full-bank-income-dataset.md) | read | Retrieves the Germany annual full bank income dataset from SimFin. |
| [Download Germany annual full cashflow dataset](actions/download-germany-annual-full-cashflow-dataset.md) | read | Retrieves the Germany annual full cashflow dataset from SimFin. |
| [Download Germany annual full derived fundamentals dataset](actions/download-germany-annual-full-derived-fundamentals-dataset.md) | read | Retrieves the Germany annual full derived fundamentals dataset from SimFin. |
| [Download Germany annual full income dataset](actions/download-germany-annual-full-income-dataset.md) | read | Retrieves the Germany annual full income dataset from SimFin. |
| [Download Germany annual full insurance balance dataset](actions/download-germany-annual-full-insurance-balance-dataset.md) | read | Retrieves the Germany annual full insurance balance dataset from SimFin. |
| [Download Germany annual full insurance cashflow dataset](actions/download-germany-annual-full-insurance-cashflow-dataset.md) | read | Retrieves the Germany annual full insurance cashflow dataset from SimFin. |
| [Download Germany annual full insurance derived fundamentals dataset](actions/download-germany-annual-full-insurance-derived-fundamentals-dataset.md) | read | Retrieves the Germany annual full insurance derived fundamentals dataset from SimFin. |
| [Download Germany annual full insurance income dataset](actions/download-germany-annual-full-insurance-income-dataset.md) | read | Retrieves the Germany annual full insurance income dataset from SimFin. |
| [Download Germany annual income dataset](actions/download-germany-annual-income-dataset.md) | read | Retrieves the Germany annual income dataset from SimFin. |
| [Download Germany annual insurance balance dataset](actions/download-germany-annual-insurance-balance-dataset.md) | read | Retrieves the Germany annual insurance balance dataset from SimFin. |
| [Download Germany annual insurance cashflow dataset](actions/download-germany-annual-insurance-cashflow-dataset.md) | read | Retrieves the Germany annual insurance cashflow dataset from SimFin. |
| [Download Germany annual insurance derived fundamentals dataset](actions/download-germany-annual-insurance-derived-fundamentals-dataset.md) | read | Retrieves the Germany annual insurance derived fundamentals dataset from SimFin. |
| [Download Germany annual insurance income dataset](actions/download-germany-annual-insurance-income-dataset.md) | read | Retrieves the Germany annual insurance income dataset from SimFin. |
| [Download Germany companies dataset](actions/download-germany-companies-dataset.md) | read | Retrieves the Germany companies dataset from SimFin. |
| [Download Germany daily as reported derived shareprices dataset](actions/download-germany-daily-as-reported-derived-shareprices-dataset.md) | read | Retrieves the Germany daily as reported derived shareprices dataset from SimFin. |
| [Download Germany daily as reported shareprices dataset](actions/download-germany-daily-as-reported-shareprices-dataset.md) | read | Retrieves the Germany daily as reported shareprices dataset from SimFin. |
| [Download Germany daily derived shareprices dataset](actions/download-germany-daily-derived-shareprices-dataset.md) | read | Retrieves the Germany daily derived shareprices dataset from SimFin. |
| [Download Germany daily shareprices dataset](actions/download-germany-daily-shareprices-dataset.md) | read | Retrieves the Germany daily shareprices dataset from SimFin. |
| [Download Germany latest as reported derived shareprices dataset](actions/download-germany-latest-as-reported-derived-shareprices-dataset.md) | read | Retrieves the Germany latest as reported derived shareprices dataset from SimFin. |
| [Download Germany latest as reported shareprices dataset](actions/download-germany-latest-as-reported-shareprices-dataset.md) | read | Retrieves the Germany latest as reported shareprices dataset from SimFin. |
| [Download Germany latest derived shareprices dataset](actions/download-germany-latest-derived-shareprices-dataset.md) | read | Retrieves the Germany latest derived shareprices dataset from SimFin. |
| [Download Germany latest shareprices dataset](actions/download-germany-latest-shareprices-dataset.md) | read | Retrieves the Germany latest shareprices dataset from SimFin. |
| [Download Germany quarterly as reported balance dataset](actions/download-germany-quarterly-as-reported-balance-dataset.md) | read | Retrieves the Germany quarterly as reported balance dataset from SimFin. |
| [Download Germany quarterly as reported bank balance dataset](actions/download-germany-quarterly-as-reported-bank-balance-dataset.md) | read | Retrieves the Germany quarterly as reported bank balance dataset from SimFin. |
| [Download Germany quarterly as reported bank cashflow dataset](actions/download-germany-quarterly-as-reported-bank-cashflow-dataset.md) | read | Retrieves the Germany quarterly as reported bank cashflow dataset from SimFin. |
| [Download Germany quarterly as reported bank derived fundamentals dataset](actions/download-germany-quarterly-as-reported-bank-derived-fundamentals-dataset.md) | read | Retrieves the Germany quarterly as reported bank derived fundamentals dataset from SimFin. |
| [Download Germany quarterly as reported bank income dataset](actions/download-germany-quarterly-as-reported-bank-income-dataset.md) | read | Retrieves the Germany quarterly as reported bank income dataset from SimFin. |
| [Download Germany quarterly as reported cashflow dataset](actions/download-germany-quarterly-as-reported-cashflow-dataset.md) | read | Retrieves the Germany quarterly as reported cashflow dataset from SimFin. |
| [Download Germany quarterly as reported derived fundamentals dataset](actions/download-germany-quarterly-as-reported-derived-fundamentals-dataset.md) | read | Retrieves the Germany quarterly as reported derived fundamentals dataset from SimFin. |
| [Download Germany quarterly as reported income dataset](actions/download-germany-quarterly-as-reported-income-dataset.md) | read | Retrieves the Germany quarterly as reported income dataset from SimFin. |
| [Download Germany quarterly as reported insurance balance dataset](actions/download-germany-quarterly-as-reported-insurance-balance-dataset.md) | read | Retrieves the Germany quarterly as reported insurance balance dataset from SimFin. |
| [Download Germany quarterly as reported insurance cashflow dataset](actions/download-germany-quarterly-as-reported-insurance-cashflow-dataset.md) | read | Retrieves the Germany quarterly as reported insurance cashflow dataset from SimFin. |
| [Download Germany quarterly as reported insurance derived fundamentals dataset](actions/download-germany-quarterly-as-reported-insurance-derived-fundamentals-dataset.md) | read | Retrieves the Germany quarterly as reported insurance derived fundamentals dataset from SimFin. |
| [Download Germany quarterly as reported insurance income dataset](actions/download-germany-quarterly-as-reported-insurance-income-dataset.md) | read | Retrieves the Germany quarterly as reported insurance income dataset from SimFin. |
| [Download Germany quarterly balance dataset](actions/download-germany-quarterly-balance-dataset.md) | read | Retrieves the Germany quarterly balance dataset from SimFin. |
| [Download Germany quarterly bank balance dataset](actions/download-germany-quarterly-bank-balance-dataset.md) | read | Retrieves the Germany quarterly bank balance dataset from SimFin. |
| [Download Germany quarterly bank cashflow dataset](actions/download-germany-quarterly-bank-cashflow-dataset.md) | read | Retrieves the Germany quarterly bank cashflow dataset from SimFin. |
| [Download Germany quarterly bank derived fundamentals dataset](actions/download-germany-quarterly-bank-derived-fundamentals-dataset.md) | read | Retrieves the Germany quarterly bank derived fundamentals dataset from SimFin. |
| [Download Germany quarterly bank income dataset](actions/download-germany-quarterly-bank-income-dataset.md) | read | Retrieves the Germany quarterly bank income dataset from SimFin. |
| [Download Germany quarterly cashflow dataset](actions/download-germany-quarterly-cashflow-dataset.md) | read | Retrieves the Germany quarterly cashflow dataset from SimFin. |
| [Download Germany quarterly derived fundamentals dataset](actions/download-germany-quarterly-derived-fundamentals-dataset.md) | read | Retrieves the Germany quarterly derived fundamentals dataset from SimFin. |
| [Download Germany quarterly full as reported balance dataset](actions/download-germany-quarterly-full-as-reported-balance-dataset.md) | read | Retrieves the Germany quarterly full as reported balance dataset from SimFin. |
| [Download Germany quarterly full as reported bank balance dataset](actions/download-germany-quarterly-full-as-reported-bank-balance-dataset.md) | read | Retrieves the Germany quarterly full as reported bank balance dataset from SimFin. |
| [Download Germany quarterly full as reported bank cashflow dataset](actions/download-germany-quarterly-full-as-reported-bank-cashflow-dataset.md) | read | Retrieves the Germany quarterly full as reported bank cashflow dataset from SimFin. |
| [Download Germany quarterly full as reported bank derived fundamentals dataset](actions/download-germany-quarterly-full-as-reported-bank-derived-fundamentals-dataset.md) | read | Retrieves the Germany quarterly full as reported bank derived fundamentals dataset from SimFin. |
| [Download Germany quarterly full as reported bank income dataset](actions/download-germany-quarterly-full-as-reported-bank-income-dataset.md) | read | Retrieves the Germany quarterly full as reported bank income dataset from SimFin. |
| [Download Germany quarterly full as reported cashflow dataset](actions/download-germany-quarterly-full-as-reported-cashflow-dataset.md) | read | Retrieves the Germany quarterly full as reported cashflow dataset from SimFin. |
| [Download Germany quarterly full as reported derived fundamentals dataset](actions/download-germany-quarterly-full-as-reported-derived-fundamentals-dataset.md) | read | Retrieves the Germany quarterly full as reported derived fundamentals dataset from SimFin. |
| [Download Germany quarterly full as reported income dataset](actions/download-germany-quarterly-full-as-reported-income-dataset.md) | read | Retrieves the Germany quarterly full as reported income dataset from SimFin. |
| [Download Germany quarterly full as reported insurance balance dataset](actions/download-germany-quarterly-full-as-reported-insurance-balance-dataset.md) | read | Retrieves the Germany quarterly full as reported insurance balance dataset from SimFin. |
| [Download Germany quarterly full as reported insurance cashflow dataset](actions/download-germany-quarterly-full-as-reported-insurance-cashflow-dataset.md) | read | Retrieves the Germany quarterly full as reported insurance cashflow dataset from SimFin. |
| [Download Germany quarterly full as reported insurance derived fundamentals dataset](actions/download-germany-quarterly-full-as-reported-insurance-derived-fundamentals-dataset.md) | read | Retrieves the Germany quarterly full as reported insurance derived fundamentals dataset from SimFin. |
| [Download Germany quarterly full as reported insurance income dataset](actions/download-germany-quarterly-full-as-reported-insurance-income-dataset.md) | read | Retrieves the Germany quarterly full as reported insurance income dataset from SimFin. |
| [Download Germany quarterly full balance dataset](actions/download-germany-quarterly-full-balance-dataset.md) | read | Retrieves the Germany quarterly full balance dataset from SimFin. |
| [Download Germany quarterly full bank balance dataset](actions/download-germany-quarterly-full-bank-balance-dataset.md) | read | Retrieves the Germany quarterly full bank balance dataset from SimFin. |
| [Download Germany quarterly full bank cashflow dataset](actions/download-germany-quarterly-full-bank-cashflow-dataset.md) | read | Retrieves the Germany quarterly full bank cashflow dataset from SimFin. |
| [Download Germany quarterly full bank derived fundamentals dataset](actions/download-germany-quarterly-full-bank-derived-fundamentals-dataset.md) | read | Retrieves the Germany quarterly full bank derived fundamentals dataset from SimFin. |
| [Download Germany quarterly full bank income dataset](actions/download-germany-quarterly-full-bank-income-dataset.md) | read | Retrieves the Germany quarterly full bank income dataset from SimFin. |
| [Download Germany quarterly full cashflow dataset](actions/download-germany-quarterly-full-cashflow-dataset.md) | read | Retrieves the Germany quarterly full cashflow dataset from SimFin. |
| [Download Germany quarterly full derived fundamentals dataset](actions/download-germany-quarterly-full-derived-fundamentals-dataset.md) | read | Retrieves the Germany quarterly full derived fundamentals dataset from SimFin. |
| [Download Germany quarterly full income dataset](actions/download-germany-quarterly-full-income-dataset.md) | read | Retrieves the Germany quarterly full income dataset from SimFin. |
| [Download Germany quarterly full insurance balance dataset](actions/download-germany-quarterly-full-insurance-balance-dataset.md) | read | Retrieves the Germany quarterly full insurance balance dataset from SimFin. |
| [Download Germany quarterly full insurance cashflow dataset](actions/download-germany-quarterly-full-insurance-cashflow-dataset.md) | read | Retrieves the Germany quarterly full insurance cashflow dataset from SimFin. |
| [Download Germany quarterly full insurance derived fundamentals dataset](actions/download-germany-quarterly-full-insurance-derived-fundamentals-dataset.md) | read | Retrieves the Germany quarterly full insurance derived fundamentals dataset from SimFin. |
| [Download Germany quarterly full insurance income dataset](actions/download-germany-quarterly-full-insurance-income-dataset.md) | read | Retrieves the Germany quarterly full insurance income dataset from SimFin. |
| [Download Germany quarterly income dataset](actions/download-germany-quarterly-income-dataset.md) | read | Retrieves the Germany quarterly income dataset from SimFin. |
| [Download Germany quarterly insurance balance dataset](actions/download-germany-quarterly-insurance-balance-dataset.md) | read | Retrieves the Germany quarterly insurance balance dataset from SimFin. |
| [Download Germany quarterly insurance cashflow dataset](actions/download-germany-quarterly-insurance-cashflow-dataset.md) | read | Retrieves the Germany quarterly insurance cashflow dataset from SimFin. |
| [Download Germany quarterly insurance derived fundamentals dataset](actions/download-germany-quarterly-insurance-derived-fundamentals-dataset.md) | read | Retrieves the Germany quarterly insurance derived fundamentals dataset from SimFin. |
| [Download Germany quarterly insurance income dataset](actions/download-germany-quarterly-insurance-income-dataset.md) | read | Retrieves the Germany quarterly insurance income dataset from SimFin. |
| [Download Germany TTM as reported balance dataset](actions/download-germany-ttm-as-reported-balance-dataset.md) | read | Retrieves the Germany TTM as reported balance dataset from SimFin. |
| [Download Germany TTM as reported bank balance dataset](actions/download-germany-ttm-as-reported-bank-balance-dataset.md) | read | Retrieves the Germany TTM as reported bank balance dataset from SimFin. |
| [Download Germany TTM as reported bank cashflow dataset](actions/download-germany-ttm-as-reported-bank-cashflow-dataset.md) | read | Retrieves the Germany TTM as reported bank cashflow dataset from SimFin. |
| [Download Germany TTM as reported bank derived fundamentals dataset](actions/download-germany-ttm-as-reported-bank-derived-fundamentals-dataset.md) | read | Retrieves the Germany TTM as reported bank derived fundamentals dataset from SimFin. |
| [Download Germany TTM as reported bank income dataset](actions/download-germany-ttm-as-reported-bank-income-dataset.md) | read | Retrieves the Germany TTM as reported bank income dataset from SimFin. |
| [Download Germany TTM as reported cashflow dataset](actions/download-germany-ttm-as-reported-cashflow-dataset.md) | read | Retrieves the Germany TTM as reported cashflow dataset from SimFin. |
| [Download Germany TTM as reported derived fundamentals dataset](actions/download-germany-ttm-as-reported-derived-fundamentals-dataset.md) | read | Retrieves the Germany TTM as reported derived fundamentals dataset from SimFin. |
| [Download Germany TTM as reported income dataset](actions/download-germany-ttm-as-reported-income-dataset.md) | read | Retrieves the Germany TTM as reported income dataset from SimFin. |
| [Download Germany TTM as reported insurance balance dataset](actions/download-germany-ttm-as-reported-insurance-balance-dataset.md) | read | Retrieves the Germany TTM as reported insurance balance dataset from SimFin. |
| [Download Germany TTM as reported insurance cashflow dataset](actions/download-germany-ttm-as-reported-insurance-cashflow-dataset.md) | read | Retrieves the Germany TTM as reported insurance cashflow dataset from SimFin. |
| [Download Germany TTM as reported insurance derived fundamentals dataset](actions/download-germany-ttm-as-reported-insurance-derived-fundamentals-dataset.md) | read | Retrieves the Germany TTM as reported insurance derived fundamentals dataset from SimFin. |
| [Download Germany TTM as reported insurance income dataset](actions/download-germany-ttm-as-reported-insurance-income-dataset.md) | read | Retrieves the Germany TTM as reported insurance income dataset from SimFin. |
| [Download Germany TTM balance dataset](actions/download-germany-ttm-balance-dataset.md) | read | Retrieves the Germany TTM balance dataset from SimFin. |
| [Download Germany TTM bank balance dataset](actions/download-germany-ttm-bank-balance-dataset.md) | read | Retrieves the Germany TTM bank balance dataset from SimFin. |
| [Download Germany TTM bank cashflow dataset](actions/download-germany-ttm-bank-cashflow-dataset.md) | read | Retrieves the Germany TTM bank cashflow dataset from SimFin. |
| [Download Germany TTM bank derived fundamentals dataset](actions/download-germany-ttm-bank-derived-fundamentals-dataset.md) | read | Retrieves the Germany TTM bank derived fundamentals dataset from SimFin. |
| [Download Germany TTM bank income dataset](actions/download-germany-ttm-bank-income-dataset.md) | read | Retrieves the Germany TTM bank income dataset from SimFin. |
| [Download Germany TTM cashflow dataset](actions/download-germany-ttm-cashflow-dataset.md) | read | Retrieves the Germany TTM cashflow dataset from SimFin. |
| [Download Germany TTM derived fundamentals dataset](actions/download-germany-ttm-derived-fundamentals-dataset.md) | read | Retrieves the Germany TTM derived fundamentals dataset from SimFin. |
| [Download Germany TTM full as reported balance dataset](actions/download-germany-ttm-full-as-reported-balance-dataset.md) | read | Retrieves the Germany TTM full as reported balance dataset from SimFin. |
| [Download Germany TTM full as reported bank balance dataset](actions/download-germany-ttm-full-as-reported-bank-balance-dataset.md) | read | Retrieves the Germany TTM full as reported bank balance dataset from SimFin. |
| [Download Germany TTM full as reported bank cashflow dataset](actions/download-germany-ttm-full-as-reported-bank-cashflow-dataset.md) | read | Retrieves the Germany TTM full as reported bank cashflow dataset from SimFin. |
| [Download Germany TTM full as reported bank derived fundamentals dataset](actions/download-germany-ttm-full-as-reported-bank-derived-fundamentals-dataset.md) | read | Retrieves the Germany TTM full as reported bank derived fundamentals dataset from SimFin. |
| [Download Germany TTM full as reported bank income dataset](actions/download-germany-ttm-full-as-reported-bank-income-dataset.md) | read | Retrieves the Germany TTM full as reported bank income dataset from SimFin. |
| [Download Germany TTM full as reported cashflow dataset](actions/download-germany-ttm-full-as-reported-cashflow-dataset.md) | read | Retrieves the Germany TTM full as reported cashflow dataset from SimFin. |
| [Download Germany TTM full as reported derived fundamentals dataset](actions/download-germany-ttm-full-as-reported-derived-fundamentals-dataset.md) | read | Retrieves the Germany TTM full as reported derived fundamentals dataset from SimFin. |
| [Download Germany TTM full as reported income dataset](actions/download-germany-ttm-full-as-reported-income-dataset.md) | read | Retrieves the Germany TTM full as reported income dataset from SimFin. |
| [Download Germany TTM full as reported insurance balance dataset](actions/download-germany-ttm-full-as-reported-insurance-balance-dataset.md) | read | Retrieves the Germany TTM full as reported insurance balance dataset from SimFin. |
| [Download Germany TTM full as reported insurance cashflow dataset](actions/download-germany-ttm-full-as-reported-insurance-cashflow-dataset.md) | read | Retrieves the Germany TTM full as reported insurance cashflow dataset from SimFin. |
| [Download Germany TTM full as reported insurance derived fundamentals dataset](actions/download-germany-ttm-full-as-reported-insurance-derived-fundamentals-dataset.md) | read | Retrieves the Germany TTM full as reported insurance derived fundamentals dataset from SimFin. |
| [Download Germany TTM full as reported insurance income dataset](actions/download-germany-ttm-full-as-reported-insurance-income-dataset.md) | read | Retrieves the Germany TTM full as reported insurance income dataset from SimFin. |
| [Download Germany TTM full balance dataset](actions/download-germany-ttm-full-balance-dataset.md) | read | Retrieves the Germany TTM full balance dataset from SimFin. |
| [Download Germany TTM full bank balance dataset](actions/download-germany-ttm-full-bank-balance-dataset.md) | read | Retrieves the Germany TTM full bank balance dataset from SimFin. |
| [Download Germany TTM full bank cashflow dataset](actions/download-germany-ttm-full-bank-cashflow-dataset.md) | read | Retrieves the Germany TTM full bank cashflow dataset from SimFin. |
| [Download Germany TTM full bank derived fundamentals dataset](actions/download-germany-ttm-full-bank-derived-fundamentals-dataset.md) | read | Retrieves the Germany TTM full bank derived fundamentals dataset from SimFin. |
| [Download Germany TTM full bank income dataset](actions/download-germany-ttm-full-bank-income-dataset.md) | read | Retrieves the Germany TTM full bank income dataset from SimFin. |
| [Download Germany TTM full cashflow dataset](actions/download-germany-ttm-full-cashflow-dataset.md) | read | Retrieves the Germany TTM full cashflow dataset from SimFin. |
| [Download Germany TTM full derived fundamentals dataset](actions/download-germany-ttm-full-derived-fundamentals-dataset.md) | read | Retrieves the Germany TTM full derived fundamentals dataset from SimFin. |
| [Download Germany TTM full income dataset](actions/download-germany-ttm-full-income-dataset.md) | read | Retrieves the Germany TTM full income dataset from SimFin. |
| [Download Germany TTM full insurance balance dataset](actions/download-germany-ttm-full-insurance-balance-dataset.md) | read | Retrieves the Germany TTM full insurance balance dataset from SimFin. |
| [Download Germany TTM full insurance cashflow dataset](actions/download-germany-ttm-full-insurance-cashflow-dataset.md) | read | Retrieves the Germany TTM full insurance cashflow dataset from SimFin. |
| [Download Germany TTM full insurance derived fundamentals dataset](actions/download-germany-ttm-full-insurance-derived-fundamentals-dataset.md) | read | Retrieves the Germany TTM full insurance derived fundamentals dataset from SimFin. |
| [Download Germany TTM full insurance income dataset](actions/download-germany-ttm-full-insurance-income-dataset.md) | read | Retrieves the Germany TTM full insurance income dataset from SimFin. |
| [Download Germany TTM income dataset](actions/download-germany-ttm-income-dataset.md) | read | Retrieves the Germany TTM income dataset from SimFin. |
| [Download Germany TTM insurance balance dataset](actions/download-germany-ttm-insurance-balance-dataset.md) | read | Retrieves the Germany TTM insurance balance dataset from SimFin. |
| [Download Germany TTM insurance cashflow dataset](actions/download-germany-ttm-insurance-cashflow-dataset.md) | read | Retrieves the Germany TTM insurance cashflow dataset from SimFin. |
| [Download Germany TTM insurance derived fundamentals dataset](actions/download-germany-ttm-insurance-derived-fundamentals-dataset.md) | read | Retrieves the Germany TTM insurance derived fundamentals dataset from SimFin. |
| [Download Germany TTM insurance income dataset](actions/download-germany-ttm-insurance-income-dataset.md) | read | Retrieves the Germany TTM insurance income dataset from SimFin. |
| [Download industries dataset](actions/download-industries-dataset.md) | read | Retrieves the industries dataset from SimFin. |
| [Download markets dataset](actions/download-markets-dataset.md) | read | Retrieves the markets dataset from SimFin. |
| [Download quarterly balance dataset](actions/download-quarterly-balance-dataset.md) | read | Retrieves the quarterly balance dataset from SimFin. |
| [Download quarterly bank balance dataset](actions/download-quarterly-bank-balance-dataset.md) | read | Retrieves the quarterly bank balance dataset from SimFin. |
| [Download quarterly bank cashflow dataset](actions/download-quarterly-bank-cashflow-dataset.md) | read | Retrieves the quarterly bank cashflow dataset from SimFin. |
| [Download quarterly bank income dataset](actions/download-quarterly-bank-income-dataset.md) | read | Retrieves the quarterly bank income dataset from SimFin. |
| [Download quarterly cashflow dataset](actions/download-quarterly-cashflow-dataset.md) | read | Retrieves the quarterly cashflow dataset from SimFin. |
| [Download quarterly income dataset](actions/download-quarterly-income-dataset.md) | read | Retrieves the quarterly income dataset from SimFin. |
| [Download quarterly insurance balance dataset](actions/download-quarterly-insurance-balance-dataset.md) | read | Retrieves the quarterly insurance balance dataset from SimFin. |
| [Download quarterly insurance cashflow dataset](actions/download-quarterly-insurance-cashflow-dataset.md) | read | Retrieves the quarterly insurance cashflow dataset from SimFin. |
| [Download quarterly insurance income dataset](actions/download-quarterly-insurance-income-dataset.md) | read | Retrieves the quarterly insurance income dataset from SimFin. |
| [Download TTM balance dataset](actions/download-ttm-balance-dataset.md) | read | Retrieves the TTM balance dataset from SimFin. |
| [Download TTM bank balance dataset](actions/download-ttm-bank-balance-dataset.md) | read | Retrieves the TTM bank balance dataset from SimFin. |
| [Download TTM bank cashflow dataset](actions/download-ttm-bank-cashflow-dataset.md) | read | Retrieves the TTM bank cashflow dataset from SimFin. |
| [Download TTM bank income dataset](actions/download-ttm-bank-income-dataset.md) | read | Retrieves the TTM bank income dataset from SimFin. |
| [Download TTM cashflow dataset](actions/download-ttm-cashflow-dataset.md) | read | Retrieves the TTM cashflow dataset from SimFin. |
| [Download TTM income dataset](actions/download-ttm-income-dataset.md) | read | Retrieves the TTM income dataset from SimFin. |
| [Download TTM insurance balance dataset](actions/download-ttm-insurance-balance-dataset.md) | read | Retrieves the TTM insurance balance dataset from SimFin. |
| [Download TTM insurance cashflow dataset](actions/download-ttm-insurance-cashflow-dataset.md) | read | Retrieves the TTM insurance cashflow dataset from SimFin. |
| [Download TTM insurance income dataset](actions/download-ttm-insurance-income-dataset.md) | read | Retrieves the TTM insurance income dataset from SimFin. |
| [Download US annual as reported balance dataset](actions/download-us-annual-as-reported-balance-dataset.md) | read | Retrieves the US annual as reported balance dataset from SimFin. |
| [Download US annual as reported bank balance dataset](actions/download-us-annual-as-reported-bank-balance-dataset.md) | read | Retrieves the US annual as reported bank balance dataset from SimFin. |
| [Download US annual as reported bank cashflow dataset](actions/download-us-annual-as-reported-bank-cashflow-dataset.md) | read | Retrieves the US annual as reported bank cashflow dataset from SimFin. |
| [Download US annual as reported bank derived fundamentals dataset](actions/download-us-annual-as-reported-bank-derived-fundamentals-dataset.md) | read | Retrieves the US annual as reported bank derived fundamentals dataset from SimFin. |
| [Download US annual as reported bank income dataset](actions/download-us-annual-as-reported-bank-income-dataset.md) | read | Retrieves the US annual as reported bank income dataset from SimFin. |
| [Download US annual as reported cashflow dataset](actions/download-us-annual-as-reported-cashflow-dataset.md) | read | Retrieves the US annual as reported cashflow dataset from SimFin. |
| [Download US annual as reported derived fundamentals dataset](actions/download-us-annual-as-reported-derived-fundamentals-dataset.md) | read | Retrieves the US annual as reported derived fundamentals dataset from SimFin. |
| [Download US annual as reported income dataset](actions/download-us-annual-as-reported-income-dataset.md) | read | Retrieves the US annual as reported income dataset from SimFin. |
| [Download US annual as reported insurance balance dataset](actions/download-us-annual-as-reported-insurance-balance-dataset.md) | read | Retrieves the US annual as reported insurance balance dataset from SimFin. |
| [Download US annual as reported insurance cashflow dataset](actions/download-us-annual-as-reported-insurance-cashflow-dataset.md) | read | Retrieves the US annual as reported insurance cashflow dataset from SimFin. |
| [Download US annual as reported insurance derived fundamentals dataset](actions/download-us-annual-as-reported-insurance-derived-fundamentals-dataset.md) | read | Retrieves the US annual as reported insurance derived fundamentals dataset from SimFin. |
| [Download US annual as reported insurance income dataset](actions/download-us-annual-as-reported-insurance-income-dataset.md) | read | Retrieves the US annual as reported insurance income dataset from SimFin. |
| [Download US annual bank derived fundamentals dataset](actions/download-us-annual-bank-derived-fundamentals-dataset.md) | read | Retrieves the US annual bank derived fundamentals dataset from SimFin. |
| [Download US annual derived fundamentals dataset](actions/download-us-annual-derived-fundamentals-dataset.md) | read | Retrieves the US annual derived fundamentals dataset from SimFin. |
| [Download US annual full as reported balance dataset](actions/download-us-annual-full-as-reported-balance-dataset.md) | read | Retrieves the US annual full as reported balance dataset from SimFin. |
| [Download US annual full as reported bank balance dataset](actions/download-us-annual-full-as-reported-bank-balance-dataset.md) | read | Retrieves the US annual full as reported bank balance dataset from SimFin. |
| [Download US annual full as reported bank cashflow dataset](actions/download-us-annual-full-as-reported-bank-cashflow-dataset.md) | read | Retrieves the US annual full as reported bank cashflow dataset from SimFin. |
| [Download US annual full as reported bank derived fundamentals dataset](actions/download-us-annual-full-as-reported-bank-derived-fundamentals-dataset.md) | read | Retrieves the US annual full as reported bank derived fundamentals dataset from SimFin. |
| [Download US annual full as reported bank income dataset](actions/download-us-annual-full-as-reported-bank-income-dataset.md) | read | Retrieves the US annual full as reported bank income dataset from SimFin. |
| [Download US annual full as reported cashflow dataset](actions/download-us-annual-full-as-reported-cashflow-dataset.md) | read | Retrieves the US annual full as reported cashflow dataset from SimFin. |
| [Download US annual full as reported derived fundamentals dataset](actions/download-us-annual-full-as-reported-derived-fundamentals-dataset.md) | read | Retrieves the US annual full as reported derived fundamentals dataset from SimFin. |
| [Download US annual full as reported income dataset](actions/download-us-annual-full-as-reported-income-dataset.md) | read | Retrieves the US annual full as reported income dataset from SimFin. |
| [Download US annual full as reported insurance balance dataset](actions/download-us-annual-full-as-reported-insurance-balance-dataset.md) | read | Retrieves the US annual full as reported insurance balance dataset from SimFin. |
| [Download US annual full as reported insurance cashflow dataset](actions/download-us-annual-full-as-reported-insurance-cashflow-dataset.md) | read | Retrieves the US annual full as reported insurance cashflow dataset from SimFin. |
| [Download US annual full as reported insurance derived fundamentals dataset](actions/download-us-annual-full-as-reported-insurance-derived-fundamentals-dataset.md) | read | Retrieves the US annual full as reported insurance derived fundamentals dataset from SimFin. |
| [Download US annual full as reported insurance income dataset](actions/download-us-annual-full-as-reported-insurance-income-dataset.md) | read | Retrieves the US annual full as reported insurance income dataset from SimFin. |
| [Download US annual full balance dataset](actions/download-us-annual-full-balance-dataset.md) | read | Retrieves the US annual full balance dataset from SimFin. |
| [Download US annual full bank balance dataset](actions/download-us-annual-full-bank-balance-dataset.md) | read | Retrieves the US annual full bank balance dataset from SimFin. |
| [Download US annual full bank cashflow dataset](actions/download-us-annual-full-bank-cashflow-dataset.md) | read | Retrieves the US annual full bank cashflow dataset from SimFin. |
| [Download US annual full bank derived fundamentals dataset](actions/download-us-annual-full-bank-derived-fundamentals-dataset.md) | read | Retrieves the US annual full bank derived fundamentals dataset from SimFin. |
| [Download US annual full bank income dataset](actions/download-us-annual-full-bank-income-dataset.md) | read | Retrieves the US annual full bank income dataset from SimFin. |
| [Download US annual full cashflow dataset](actions/download-us-annual-full-cashflow-dataset.md) | read | Retrieves the US annual full cashflow dataset from SimFin. |
| [Download US annual full derived fundamentals dataset](actions/download-us-annual-full-derived-fundamentals-dataset.md) | read | Retrieves the US annual full derived fundamentals dataset from SimFin. |
| [Download US annual full income dataset](actions/download-us-annual-full-income-dataset.md) | read | Retrieves the US annual full income dataset from SimFin. |
| [Download US annual full insurance balance dataset](actions/download-us-annual-full-insurance-balance-dataset.md) | read | Retrieves the US annual full insurance balance dataset from SimFin. |
| [Download US annual full insurance cashflow dataset](actions/download-us-annual-full-insurance-cashflow-dataset.md) | read | Retrieves the US annual full insurance cashflow dataset from SimFin. |
| [Download US annual full insurance derived fundamentals dataset](actions/download-us-annual-full-insurance-derived-fundamentals-dataset.md) | read | Retrieves the US annual full insurance derived fundamentals dataset from SimFin. |
| [Download US annual full insurance income dataset](actions/download-us-annual-full-insurance-income-dataset.md) | read | Retrieves the US annual full insurance income dataset from SimFin. |
| [Download US annual insurance derived fundamentals dataset](actions/download-us-annual-insurance-derived-fundamentals-dataset.md) | read | Retrieves the US annual insurance derived fundamentals dataset from SimFin. |
| [Download US companies dataset](actions/download-us-companies-dataset.md) | read | Retrieves the US companies dataset from SimFin. |
| [Download US daily as reported derived shareprices dataset](actions/download-us-daily-as-reported-derived-shareprices-dataset.md) | read | Retrieves the US daily as reported derived shareprices dataset from SimFin. |
| [Download US daily as reported shareprices dataset](actions/download-us-daily-as-reported-shareprices-dataset.md) | read | Retrieves the US daily as reported shareprices dataset from SimFin. |
| [Download US daily derived shareprices dataset](actions/download-us-daily-derived-shareprices-dataset.md) | read | Retrieves the US daily derived shareprices dataset from SimFin. |
| [Download US daily shareprices dataset](actions/download-us-daily-shareprices-dataset.md) | read | Retrieves the US daily shareprices dataset from SimFin. |
| [Download US latest as reported derived shareprices dataset](actions/download-us-latest-as-reported-derived-shareprices-dataset.md) | read | Retrieves the US latest as reported derived shareprices dataset from SimFin. |
| [Download US latest as reported shareprices dataset](actions/download-us-latest-as-reported-shareprices-dataset.md) | read | Retrieves the US latest as reported shareprices dataset from SimFin. |
| [Download US latest derived shareprices dataset](actions/download-us-latest-derived-shareprices-dataset.md) | read | Retrieves the US latest derived shareprices dataset from SimFin. |
| [Download US latest shareprices dataset](actions/download-us-latest-shareprices-dataset.md) | read | Retrieves the US latest shareprices dataset from SimFin. |
| [Download US quarterly as reported balance dataset](actions/download-us-quarterly-as-reported-balance-dataset.md) | read | Retrieves the US quarterly as reported balance dataset from SimFin. |
| [Download US quarterly as reported bank balance dataset](actions/download-us-quarterly-as-reported-bank-balance-dataset.md) | read | Retrieves the US quarterly as reported bank balance dataset from SimFin. |
| [Download US quarterly as reported bank cashflow dataset](actions/download-us-quarterly-as-reported-bank-cashflow-dataset.md) | read | Retrieves the US quarterly as reported bank cashflow dataset from SimFin. |
| [Download US quarterly as reported bank derived fundamentals dataset](actions/download-us-quarterly-as-reported-bank-derived-fundamentals-dataset.md) | read | Retrieves the US quarterly as reported bank derived fundamentals dataset from SimFin. |
| [Download US quarterly as reported bank income dataset](actions/download-us-quarterly-as-reported-bank-income-dataset.md) | read | Retrieves the US quarterly as reported bank income dataset from SimFin. |
| [Download US quarterly as reported cashflow dataset](actions/download-us-quarterly-as-reported-cashflow-dataset.md) | read | Retrieves the US quarterly as reported cashflow dataset from SimFin. |
| [Download US quarterly as reported derived fundamentals dataset](actions/download-us-quarterly-as-reported-derived-fundamentals-dataset.md) | read | Retrieves the US quarterly as reported derived fundamentals dataset from SimFin. |
| [Download US quarterly as reported income dataset](actions/download-us-quarterly-as-reported-income-dataset.md) | read | Retrieves the US quarterly as reported income dataset from SimFin. |
| [Download US quarterly as reported insurance balance dataset](actions/download-us-quarterly-as-reported-insurance-balance-dataset.md) | read | Retrieves the US quarterly as reported insurance balance dataset from SimFin. |
| [Download US quarterly as reported insurance cashflow dataset](actions/download-us-quarterly-as-reported-insurance-cashflow-dataset.md) | read | Retrieves the US quarterly as reported insurance cashflow dataset from SimFin. |
| [Download US quarterly as reported insurance derived fundamentals dataset](actions/download-us-quarterly-as-reported-insurance-derived-fundamentals-dataset.md) | read | Retrieves the US quarterly as reported insurance derived fundamentals dataset from SimFin. |
| [Download US quarterly as reported insurance income dataset](actions/download-us-quarterly-as-reported-insurance-income-dataset.md) | read | Retrieves the US quarterly as reported insurance income dataset from SimFin. |
| [Download US quarterly bank derived fundamentals dataset](actions/download-us-quarterly-bank-derived-fundamentals-dataset.md) | read | Retrieves the US quarterly bank derived fundamentals dataset from SimFin. |
| [Download US quarterly derived fundamentals dataset](actions/download-us-quarterly-derived-fundamentals-dataset.md) | read | Retrieves the US quarterly derived fundamentals dataset from SimFin. |
| [Download US quarterly full as reported balance dataset](actions/download-us-quarterly-full-as-reported-balance-dataset.md) | read | Retrieves the US quarterly full as reported balance dataset from SimFin. |
| [Download US quarterly full as reported bank balance dataset](actions/download-us-quarterly-full-as-reported-bank-balance-dataset.md) | read | Retrieves the US quarterly full as reported bank balance dataset from SimFin. |
| [Download US quarterly full as reported bank cashflow dataset](actions/download-us-quarterly-full-as-reported-bank-cashflow-dataset.md) | read | Retrieves the US quarterly full as reported bank cashflow dataset from SimFin. |
| [Download US quarterly full as reported bank derived fundamentals dataset](actions/download-us-quarterly-full-as-reported-bank-derived-fundamentals-dataset.md) | read | Retrieves the US quarterly full as reported bank derived fundamentals dataset from SimFin. |
| [Download US quarterly full as reported bank income dataset](actions/download-us-quarterly-full-as-reported-bank-income-dataset.md) | read | Retrieves the US quarterly full as reported bank income dataset from SimFin. |
| [Download US quarterly full as reported cashflow dataset](actions/download-us-quarterly-full-as-reported-cashflow-dataset.md) | read | Retrieves the US quarterly full as reported cashflow dataset from SimFin. |
| [Download US quarterly full as reported derived fundamentals dataset](actions/download-us-quarterly-full-as-reported-derived-fundamentals-dataset.md) | read | Retrieves the US quarterly full as reported derived fundamentals dataset from SimFin. |
| [Download US quarterly full as reported income dataset](actions/download-us-quarterly-full-as-reported-income-dataset.md) | read | Retrieves the US quarterly full as reported income dataset from SimFin. |
| [Download US quarterly full as reported insurance balance dataset](actions/download-us-quarterly-full-as-reported-insurance-balance-dataset.md) | read | Retrieves the US quarterly full as reported insurance balance dataset from SimFin. |
| [Download US quarterly full as reported insurance cashflow dataset](actions/download-us-quarterly-full-as-reported-insurance-cashflow-dataset.md) | read | Retrieves the US quarterly full as reported insurance cashflow dataset from SimFin. |
| [Download US quarterly full as reported insurance derived fundamentals dataset](actions/download-us-quarterly-full-as-reported-insurance-derived-fundamentals-dataset.md) | read | Retrieves the US quarterly full as reported insurance derived fundamentals dataset from SimFin. |
| [Download US quarterly full as reported insurance income dataset](actions/download-us-quarterly-full-as-reported-insurance-income-dataset.md) | read | Retrieves the US quarterly full as reported insurance income dataset from SimFin. |
| [Download US quarterly full balance dataset](actions/download-us-quarterly-full-balance-dataset.md) | read | Retrieves the US quarterly full balance dataset from SimFin. |
| [Download US quarterly full bank balance dataset](actions/download-us-quarterly-full-bank-balance-dataset.md) | read | Retrieves the US quarterly full bank balance dataset from SimFin. |
| [Download US quarterly full bank cashflow dataset](actions/download-us-quarterly-full-bank-cashflow-dataset.md) | read | Retrieves the US quarterly full bank cashflow dataset from SimFin. |
| [Download US quarterly full bank derived fundamentals dataset](actions/download-us-quarterly-full-bank-derived-fundamentals-dataset.md) | read | Retrieves the US quarterly full bank derived fundamentals dataset from SimFin. |
| [Download US quarterly full bank income dataset](actions/download-us-quarterly-full-bank-income-dataset.md) | read | Retrieves the US quarterly full bank income dataset from SimFin. |
| [Download US quarterly full cashflow dataset](actions/download-us-quarterly-full-cashflow-dataset.md) | read | Retrieves the US quarterly full cashflow dataset from SimFin. |
| [Download US quarterly full derived fundamentals dataset](actions/download-us-quarterly-full-derived-fundamentals-dataset.md) | read | Retrieves the US quarterly full derived fundamentals dataset from SimFin. |
| [Download US quarterly full income dataset](actions/download-us-quarterly-full-income-dataset.md) | read | Retrieves the US quarterly full income dataset from SimFin. |
| [Download US quarterly full insurance balance dataset](actions/download-us-quarterly-full-insurance-balance-dataset.md) | read | Retrieves the US quarterly full insurance balance dataset from SimFin. |
| [Download US quarterly full insurance cashflow dataset](actions/download-us-quarterly-full-insurance-cashflow-dataset.md) | read | Retrieves the US quarterly full insurance cashflow dataset from SimFin. |
| [Download US quarterly full insurance derived fundamentals dataset](actions/download-us-quarterly-full-insurance-derived-fundamentals-dataset.md) | read | Retrieves the US quarterly full insurance derived fundamentals dataset from SimFin. |
| [Download US quarterly full insurance income dataset](actions/download-us-quarterly-full-insurance-income-dataset.md) | read | Retrieves the US quarterly full insurance income dataset from SimFin. |
| [Download US quarterly insurance derived fundamentals dataset](actions/download-us-quarterly-insurance-derived-fundamentals-dataset.md) | read | Retrieves the US quarterly insurance derived fundamentals dataset from SimFin. |
| [Download US TTM as reported balance dataset](actions/download-usttm-as-reported-balance-dataset.md) | read | Retrieves the US TTM as reported balance dataset from SimFin. |
| [Download US TTM as reported bank balance dataset](actions/download-usttm-as-reported-bank-balance-dataset.md) | read | Retrieves the US TTM as reported bank balance dataset from SimFin. |
| [Download US TTM as reported bank cashflow dataset](actions/download-usttm-as-reported-bank-cashflow-dataset.md) | read | Retrieves the US TTM as reported bank cashflow dataset from SimFin. |
| [Download US TTM as reported bank derived fundamentals dataset](actions/download-usttm-as-reported-bank-derived-fundamentals-dataset.md) | read | Retrieves the US TTM as reported bank derived fundamentals dataset from SimFin. |
| [Download US TTM as reported bank income dataset](actions/download-usttm-as-reported-bank-income-dataset.md) | read | Retrieves the US TTM as reported bank income dataset from SimFin. |
| [Download US TTM as reported cashflow dataset](actions/download-usttm-as-reported-cashflow-dataset.md) | read | Retrieves the US TTM as reported cashflow dataset from SimFin. |
| [Download US TTM as reported derived fundamentals dataset](actions/download-usttm-as-reported-derived-fundamentals-dataset.md) | read | Retrieves the US TTM as reported derived fundamentals dataset from SimFin. |
| [Download US TTM as reported income dataset](actions/download-usttm-as-reported-income-dataset.md) | read | Retrieves the US TTM as reported income dataset from SimFin. |
| [Download US TTM as reported insurance balance dataset](actions/download-usttm-as-reported-insurance-balance-dataset.md) | read | Retrieves the US TTM as reported insurance balance dataset from SimFin. |
| [Download US TTM as reported insurance cashflow dataset](actions/download-usttm-as-reported-insurance-cashflow-dataset.md) | read | Retrieves the US TTM as reported insurance cashflow dataset from SimFin. |
| [Download US TTM as reported insurance derived fundamentals dataset](actions/download-usttm-as-reported-insurance-derived-fundamentals-dataset.md) | read | Retrieves the US TTM as reported insurance derived fundamentals dataset from SimFin. |
| [Download US TTM as reported insurance income dataset](actions/download-usttm-as-reported-insurance-income-dataset.md) | read | Retrieves the US TTM as reported insurance income dataset from SimFin. |
| [Download US TTM bank derived fundamentals dataset](actions/download-usttm-bank-derived-fundamentals-dataset.md) | read | Retrieves the US TTM bank derived fundamentals dataset from SimFin. |
| [Download US TTM derived fundamentals dataset](actions/download-usttm-derived-fundamentals-dataset.md) | read | Retrieves the US TTM derived fundamentals dataset from SimFin. |
| [Download US TTM full as reported balance dataset](actions/download-usttm-full-as-reported-balance-dataset.md) | read | Retrieves the US TTM full as reported balance dataset from SimFin. |
| [Download US TTM full as reported bank balance dataset](actions/download-usttm-full-as-reported-bank-balance-dataset.md) | read | Retrieves the US TTM full as reported bank balance dataset from SimFin. |
| [Download US TTM full as reported bank cashflow dataset](actions/download-usttm-full-as-reported-bank-cashflow-dataset.md) | read | Retrieves the US TTM full as reported bank cashflow dataset from SimFin. |
| [Download US TTM full as reported bank derived fundamentals dataset](actions/download-usttm-full-as-reported-bank-derived-fundamentals-dataset.md) | read | Retrieves the US TTM full as reported bank derived fundamentals dataset from SimFin. |
| [Download US TTM full as reported bank income dataset](actions/download-usttm-full-as-reported-bank-income-dataset.md) | read | Retrieves the US TTM full as reported bank income dataset from SimFin. |
| [Download US TTM full as reported cashflow dataset](actions/download-usttm-full-as-reported-cashflow-dataset.md) | read | Retrieves the US TTM full as reported cashflow dataset from SimFin. |
| [Download US TTM full as reported derived fundamentals dataset](actions/download-usttm-full-as-reported-derived-fundamentals-dataset.md) | read | Retrieves the US TTM full as reported derived fundamentals dataset from SimFin. |
| [Download US TTM full as reported income dataset](actions/download-usttm-full-as-reported-income-dataset.md) | read | Retrieves the US TTM full as reported income dataset from SimFin. |
| [Download US TTM full as reported insurance balance dataset](actions/download-usttm-full-as-reported-insurance-balance-dataset.md) | read | Retrieves the US TTM full as reported insurance balance dataset from SimFin. |
| [Download US TTM full as reported insurance cashflow dataset](actions/download-usttm-full-as-reported-insurance-cashflow-dataset.md) | read | Retrieves the US TTM full as reported insurance cashflow dataset from SimFin. |
| [Download US TTM full as reported insurance derived fundamentals dataset](actions/download-usttm-full-as-reported-insurance-derived-fundamentals-dataset.md) | read | Retrieves the US TTM full as reported insurance derived fundamentals dataset from SimFin. |
| [Download US TTM full as reported insurance income dataset](actions/download-usttm-full-as-reported-insurance-income-dataset.md) | read | Retrieves the US TTM full as reported insurance income dataset from SimFin. |
| [Download US TTM full balance dataset](actions/download-usttm-full-balance-dataset.md) | read | Retrieves the US TTM full balance dataset from SimFin. |
| [Download US TTM full bank balance dataset](actions/download-usttm-full-bank-balance-dataset.md) | read | Retrieves the US TTM full bank balance dataset from SimFin. |
| [Download US TTM full bank cashflow dataset](actions/download-usttm-full-bank-cashflow-dataset.md) | read | Retrieves the US TTM full bank cashflow dataset from SimFin. |
| [Download US TTM full bank derived fundamentals dataset](actions/download-usttm-full-bank-derived-fundamentals-dataset.md) | read | Retrieves the US TTM full bank derived fundamentals dataset from SimFin. |
| [Download US TTM full bank income dataset](actions/download-usttm-full-bank-income-dataset.md) | read | Retrieves the US TTM full bank income dataset from SimFin. |
| [Download US TTM full cashflow dataset](actions/download-usttm-full-cashflow-dataset.md) | read | Retrieves the US TTM full cashflow dataset from SimFin. |
| [Download US TTM full derived fundamentals dataset](actions/download-usttm-full-derived-fundamentals-dataset.md) | read | Retrieves the US TTM full derived fundamentals dataset from SimFin. |
| [Download US TTM full income dataset](actions/download-usttm-full-income-dataset.md) | read | Retrieves the US TTM full income dataset from SimFin. |
| [Download US TTM full insurance balance dataset](actions/download-usttm-full-insurance-balance-dataset.md) | read | Retrieves the US TTM full insurance balance dataset from SimFin. |
| [Download US TTM full insurance cashflow dataset](actions/download-usttm-full-insurance-cashflow-dataset.md) | read | Retrieves the US TTM full insurance cashflow dataset from SimFin. |
| [Download US TTM full insurance derived fundamentals dataset](actions/download-usttm-full-insurance-derived-fundamentals-dataset.md) | read | Retrieves the US TTM full insurance derived fundamentals dataset from SimFin. |
| [Download US TTM full insurance income dataset](actions/download-usttm-full-insurance-income-dataset.md) | read | Retrieves the US TTM full insurance income dataset from SimFin. |
| [Download US TTM insurance derived fundamentals dataset](actions/download-usttm-insurance-derived-fundamentals-dataset.md) | read | Retrieves the US TTM insurance derived fundamentals dataset from SimFin. |
| [List SimFin bulk column metadata](actions/list-sim-fin-bulk-column-metadata.md) | read | Retrieves SimFin bulk column metadata. |
| [List SimFin bulk dataset metadata](actions/list-sim-fin-bulk-dataset-metadata.md) | read | Retrieves SimFin bulk dataset metadata. |

