# <img src="https://images.mindcloud.co/apps/icons/invoice-api-xhub-icon_1775765856057.png" alt="Invoice.xhub logo" width="28" height="28"> Invoice.xhub: Universal API

Generate, parse, and validate electronic invoices across 14 European countries with country-specific formats such as ZUGFeRD, XRechnung, Factur-X, UBL, QR-Bill, and FatturaPA.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/invoicexhub/latest
- **Category:** Commerce / Accounting
- **Actions:** 84
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://invoice-api.xhub.io
- **Vendor API docs:** https://invoice-api.xhub.io/en/docs/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get All Supported Formats](actions/get-all-supported-formats.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/invoicexhub/actions/get-all-supported-formats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (84)

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [Auto-Detect and Parse Invoice](actions/auto-detect-and-parse-invoice.md) | read |  |
| [Generate Austria ebInterface Invoice](actions/generate-austria-eb-interface-invoice.md) | create |  |
| [Generate Austria PDF Invoice](actions/generate-austria-pdf-invoice.md) | create |  |
| [Generate Belgium PDF Invoice](actions/generate-belgium-pdf-invoice.md) | create |  |
| [Generate Belgium UBL Invoice](actions/generate-belgium-ubl-invoice.md) | create |  |
| [Generate Bulgaria PDF Invoice](actions/generate-bulgaria-pdf-invoice.md) | create |  |
| [Generate Bulgaria UBL Invoice](actions/generate-bulgaria-ubl-invoice.md) | create |  |
| [Generate Czech Republic ISDOC Invoice](actions/generate-czech-republic-isdoc-invoice.md) | create |  |
| [Generate Czech Republic PDF Invoice](actions/generate-czech-republic-pdf-invoice.md) | create |  |
| [Generate France Factur-X Invoice](actions/generate-france-factur-x-invoice.md) | create |  |
| [Generate France PDF Invoice](actions/generate-france-pdf-invoice.md) | create |  |
| [Generate Germany PDF Invoice](actions/generate-germany-pdf-invoice.md) | create |  |
| [Generate Germany XRechnung Invoice](actions/generate-germany-x-rechnung-invoice.md) | create |  |
| [Generate Germany ZUGFeRD Invoice](actions/generate-germany-zug-fe-rd-invoice.md) | create |  |
| [Generate Hungary NAV Invoice](actions/generate-hungary-nav-invoice.md) | create |  |
| [Generate Hungary PDF Invoice](actions/generate-hungary-pdf-invoice.md) | create |  |
| [Generate Italy FatturaPA Invoice](actions/generate-italy-fattura-pa-invoice.md) | create |  |
| [Generate Italy PDF Invoice](actions/generate-italy-pdf-invoice.md) | create |  |
| [Generate Netherlands PDF Invoice](actions/generate-netherlands-pdf-invoice.md) | create |  |
| [Generate Netherlands UBL Invoice](actions/generate-netherlands-ubl-invoice.md) | create |  |
| [Generate Poland PDF Invoice](actions/generate-poland-pdf-invoice.md) | create |  |
| [Generate Portugal PDF Invoice](actions/generate-portugal-pdf-invoice.md) | create |  |
| [Generate Romania PDF Invoice](actions/generate-romania-pdf-invoice.md) | create |  |
| [Generate Romania UBL Invoice](actions/generate-romania-ubl-invoice.md) | create |  |
| [Generate Spain Facturae Invoice](actions/generate-spain-facturae-invoice.md) | create |  |
| [Generate Spain PDF Invoice](actions/generate-spain-pdf-invoice.md) | create |  |
| [Generate Switzerland PDF Invoice](actions/generate-switzerland-pdf-invoice.md) | create |  |
| [Generate Switzerland QR-Bill Invoice](actions/generate-switzerland-qr-bill-invoice.md) | create |  |
| [Get All Supported Formats](actions/get-all-supported-formats.md) | read |  |
| [Get Austria Formats](actions/get-austria-formats.md) | read |  |
| [Get Belgium Formats](actions/get-belgium-formats.md) | read |  |
| [Get Bulgaria Formats](actions/get-bulgaria-formats.md) | read |  |
| [Get Czech Republic Formats](actions/get-czech-republic-formats.md) | read |  |
| [Get France Formats](actions/get-france-formats.md) | read |  |
| [Get Germany Formats](actions/get-germany-formats.md) | read |  |
| [Get Hungary Formats](actions/get-hungary-formats.md) | read |  |
| [Get Italy Formats](actions/get-italy-formats.md) | read |  |
| [Get Netherlands Formats](actions/get-netherlands-formats.md) | read |  |
| [Get Poland Formats](actions/get-poland-formats.md) | read |  |
| [Get Portugal Formats](actions/get-portugal-formats.md) | read |  |
| [Get Romania Formats](actions/get-romania-formats.md) | read |  |
| [Get Spain Formats](actions/get-spain-formats.md) | read |  |
| [Get Switzerland Formats](actions/get-switzerland-formats.md) | read |  |
| [Parse Austria ebInterface Invoice](actions/parse-austria-eb-interface-invoice.md) | read |  |
| [Parse Austria PDF Invoice](actions/parse-austria-pdf-invoice.md) | read |  |
| [Parse Belgium PDF Invoice](actions/parse-belgium-pdf-invoice.md) | read |  |
| [Parse Belgium UBL Invoice](actions/parse-belgium-ubl-invoice.md) | read |  |
| [Parse Bulgaria PDF Invoice](actions/parse-bulgaria-pdf-invoice.md) | read |  |
| [Parse Bulgaria UBL Invoice](actions/parse-bulgaria-ubl-invoice.md) | read |  |
| [Parse Czech Republic ISDOC Invoice](actions/parse-czech-republic-isdoc-invoice.md) | read |  |
| [Parse Czech Republic PDF Invoice](actions/parse-czech-republic-pdf-invoice.md) | read |  |
| [Parse France Factur-X Invoice](actions/parse-france-factur-x-invoice.md) | read |  |
| [Parse France PDF Invoice](actions/parse-france-pdf-invoice.md) | read |  |
| [Parse Germany PDF Invoice](actions/parse-germany-pdf-invoice.md) | read |  |
| [Parse Germany XRechnung Invoice](actions/parse-germany-x-rechnung-invoice.md) | read |  |
| [Parse Germany ZUGFeRD Invoice](actions/parse-germany-zug-fe-rd-invoice.md) | read |  |
| [Parse Hungary NAV Invoice](actions/parse-hungary-nav-invoice.md) | read |  |
| [Parse Hungary PDF Invoice](actions/parse-hungary-pdf-invoice.md) | read |  |
| [Parse Italy FatturaPA Invoice](actions/parse-italy-fattura-pa-invoice.md) | read |  |
| [Parse Italy PDF Invoice](actions/parse-italy-pdf-invoice.md) | read |  |
| [Parse Netherlands PDF Invoice](actions/parse-netherlands-pdf-invoice.md) | read |  |
| [Parse Netherlands UBL Invoice](actions/parse-netherlands-ubl-invoice.md) | read |  |
| [Parse Poland PDF Invoice](actions/parse-poland-pdf-invoice.md) | read |  |
| [Parse Portugal PDF Invoice](actions/parse-portugal-pdf-invoice.md) | read |  |
| [Parse Romania PDF Invoice](actions/parse-romania-pdf-invoice.md) | read |  |
| [Parse Romania UBL Invoice](actions/parse-romania-ubl-invoice.md) | read |  |
| [Parse Spain Facturae Invoice](actions/parse-spain-facturae-invoice.md) | read |  |
| [Parse Spain PDF Invoice](actions/parse-spain-pdf-invoice.md) | read |  |
| [Parse Switzerland PDF Invoice](actions/parse-switzerland-pdf-invoice.md) | read |  |
| [Parse Switzerland QR-Bill Invoice](actions/parse-switzerland-qr-bill-invoice.md) | read |  |
| [Validate Austria Invoice](actions/validate-austria-invoice.md) | read |  |
| [Validate Belgium Invoice](actions/validate-belgium-invoice.md) | read |  |
| [Validate Bulgaria Invoice](actions/validate-bulgaria-invoice.md) | read |  |
| [Validate Czech Republic Invoice](actions/validate-czech-republic-invoice.md) | read |  |
| [Validate France Invoice](actions/validate-france-invoice.md) | read |  |
| [Validate Germany Invoice](actions/validate-germany-invoice.md) | read |  |
| [Validate Hungary Invoice](actions/validate-hungary-invoice.md) | read |  |
| [Validate Italy Invoice](actions/validate-italy-invoice.md) | read |  |
| [Validate Netherlands Invoice](actions/validate-netherlands-invoice.md) | read |  |
| [Validate Poland Invoice](actions/validate-poland-invoice.md) | read |  |
| [Validate Portugal Invoice](actions/validate-portugal-invoice.md) | read |  |
| [Validate Romania Invoice](actions/validate-romania-invoice.md) | read |  |
| [Validate Spain Invoice](actions/validate-spain-invoice.md) | read |  |
| [Validate Switzerland Invoice](actions/validate-switzerland-invoice.md) | read |  |

