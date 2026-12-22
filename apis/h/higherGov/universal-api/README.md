# <img src="https://images.mindcloud.co/apps/icons/higher-gov_1778005600533.png" alt="HigherGov logo" width="28" height="28"> HigherGov: Universal API

Access HigherGov government market intelligence data, including opportunities, contract and grant awards, awardees, agencies, documents, people, pursuits, and reference data.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/higherGov/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 19
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.highergov.com/
- **Vendor API docs:** https://docs.highergov.com/import-and-export/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Agencies](actions/list-agencies.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/higherGov/actions/list-agencies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (19)

### Agency

| Action | Operation | Description |
| --- | --- | --- |
| [List Agencies](actions/list-agencies.md) | read | Retrieves agencies from HigherGov. |

### Awardee

| Action | Operation | Description |
| --- | --- | --- |
| [List Awardees](actions/list-awardees.md) | read | Retrieves awardees from HigherGov. |

### Awardee Partnership

| Action | Operation | Description |
| --- | --- | --- |
| [List Awardee Partnerships](actions/list-awardee-partnerships.md) | read | Retrieves awardee partnerships from HigherGov. |

### Contract Vehicle

| Action | Operation | Description |
| --- | --- | --- |
| [List Contract Vehicles](actions/list-contract-vehicles.md) | read | Retrieves contract vehicles from HigherGov. |

### Federal Contract

| Action | Operation | Description |
| --- | --- | --- |
| [List Federal Contracts](actions/list-federal-contracts.md) | read | Retrieves federal contract awards from HigherGov. |

### Federal Grant

| Action | Operation | Description |
| --- | --- | --- |
| [List Federal Grants](actions/list-federal-grants.md) | read | Retrieves federal grant awards from HigherGov. |

### Grant Program

| Action | Operation | Description |
| --- | --- | --- |
| [List Grant Programs](actions/list-grant-programs.md) | read | Retrieves grant programs from HigherGov. |

### Idv Award

| Action | Operation | Description |
| --- | --- | --- |
| [List IDV Awards](actions/list-idv-awards.md) | read | Retrieves federal IDV awards from HigherGov. |

### Mentor Protege Relationship

| Action | Operation | Description |
| --- | --- | --- |
| [List Mentor Protege Relationships](actions/list-mentor-protege-relationships.md) | read | Retrieves mentor-protege relationships from HigherGov. |

### Naics Code

| Action | Operation | Description |
| --- | --- | --- |
| [List NAICS Codes](actions/list-naics-codes.md) | read | Retrieves NAICS codes from HigherGov. |

### National Stock Number

| Action | Operation | Description |
| --- | --- | --- |
| [List NSNs](actions/list-nsns.md) | read | Retrieves national stock numbers from HigherGov. |

### Opportunity

| Action | Operation | Description |
| --- | --- | --- |
| [List Opportunities](actions/list-opportunities.md) | read | Retrieves government opportunities from HigherGov. |

### Opportunity Document

| Action | Operation | Description |
| --- | --- | --- |
| [List Opportunity Documents](actions/list-opportunity-documents.md) | read | Retrieves opportunity documents from HigherGov. |

### Person

| Action | Operation | Description |
| --- | --- | --- |
| [List People](actions/list-people.md) | read | Retrieves people from HigherGov. |

### Psc Code

| Action | Operation | Description |
| --- | --- | --- |
| [List PSC Codes](actions/list-psc-codes.md) | read | Retrieves PSC codes from HigherGov. |

### Pursuit

| Action | Operation | Description |
| --- | --- | --- |
| [List Pursuits](actions/list-pursuits.md) | read | Retrieves authenticated pursuits from HigherGov. |

### State And Local Contract

| Action | Operation | Description |
| --- | --- | --- |
| [List State And Local Contracts](actions/list-state-and-local-contracts.md) | read | Retrieves state and local contract awards from HigherGov. |

### Subcontract

| Action | Operation | Description |
| --- | --- | --- |
| [List Subcontracts](actions/list-subcontracts.md) | read | Retrieves subcontract awards from HigherGov. |

### Subgrant

| Action | Operation | Description |
| --- | --- | --- |
| [List Subgrants](actions/list-subgrants.md) | read | Retrieves subgrant awards from HigherGov. |

