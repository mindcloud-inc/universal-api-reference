# <img src="https://images.mindcloud.co/apps/icons/images_1775137462966.png" alt="Greip - Fraud Prevention logo" width="28" height="28"> Greip - Fraud Prevention: Universal API

Greip - Fraud Prevention provides IP intelligence, validation, and fraud-scoring APIs for geolocation, reputation checks, email and phone verification, domain and BIN/IBAN lookup, and payment risk analysis.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/greip/latest
- **Category:** IT Operations / Security & Compliance
- **Actions:** 15
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://greip.io
- **Vendor API docs:** https://docs.greip.io/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get IP Geolocation](actions/get-ip-geolocation.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/greip/actions/get-ip-geolocation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (15)

### Asn

| Action | Operation | Description |
| --- | --- | --- |
| [Get ASN Lookup](actions/get-asn-lookup.md) | read | Retrieves ASN lookup data from Greip. |

### Bin

| Action | Operation | Description |
| --- | --- | --- |
| [Get BIN/IIN Lookup](actions/get-bin-iin-lookup.md) | read | Retrieves BIN/IIN lookup data from Greip. |

### Country

| Action | Operation | Description |
| --- | --- | --- |
| [Get Country Lookup](actions/get-country-lookup.md) | read | Retrieves country lookup data from Greip. |

### Domain

| Action | Operation | Description |
| --- | --- | --- |
| [Get Domain Lookup](actions/get-domain-lookup.md) | read | Retrieves domain lookup data from Greip. |

### Email

| Action | Operation | Description |
| --- | --- | --- |
| [Get Email Scoring](actions/get-email-scoring.md) | read | Retrieves email risk scoring from Greip. |

### Iban

| Action | Operation | Description |
| --- | --- | --- |
| [Get IBAN Lookup](actions/get-iban-lookup.md) | read | Retrieves IBAN lookup data from Greip. |

### Ip

| Action | Operation | Description |
| --- | --- | --- |
| [Get Bulk IP Lookup](actions/get-bulk-ip-lookup.md) | read | Retrieves lookup data for multiple IP addresses from Greip. |
| [Get Free IP](actions/get-free-ip.md) | read | Retrieves a visitor's IP address from Greip. |
| [Get IP Geolocation](actions/get-ip-geolocation.md) | read | Retrieves IP geolocation data from Greip. |
| [Get IP Lookup](actions/get-ip-lookup.md) | read | Retrieves lookup data for an IP address from Greip. |
| [Get IP Reputation](actions/get-ip-reputation.md) | read | Retrieves IP reputation data from Greip. |

### Payment

| Action | Operation | Description |
| --- | --- | --- |
| [Run Payment Fraud Detection](actions/run-payment-fraud-detection.md) | read | Runs payment fraud detection in Greip. |

### Phone Number

| Action | Operation | Description |
| --- | --- | --- |
| [Get Phone Number Scoring](actions/get-phone-number-scoring.md) | read | Retrieves phone number risk scoring from Greip. |

### Text

| Action | Operation | Description |
| --- | --- | --- |
| [Get Profanity Detection](actions/get-profanity-detection.md) | read | Detects profanity in text with Greip. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Delete User Data](actions/delete-user-data.md) | delete | Deletes stored user data from Greip. |

