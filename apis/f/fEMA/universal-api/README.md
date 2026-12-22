# <img src="https://images.mindcloud.co/apps/icons/id-px3kb-q0j-1777483008641_1777483062326.jpeg" alt="FEMA logo" width="28" height="28"> FEMA: Universal API

Access FEMA disaster, assistance, mitigation, and grant data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/fEMA/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.fema.gov/about/reports-and-data/openfema
- **Vendor API docs:** https://www.fema.gov/about/openfema/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Disaster Declarations Summaries](actions/list-disaster-declarations-summaries.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fEMA/actions/list-disaster-declarations-summaries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (40)

### Declaration Denial

| Action | Operation | Description |
| --- | --- | --- |
| [List Declaration Denials](actions/list-declaration-denials.md) | read | Retrieves declaration denials from FEMA. |

### Disaster Declaration Summary

| Action | Operation | Description |
| --- | --- | --- |
| [List Disaster Declarations Summaries](actions/list-disaster-declarations-summaries.md) | read | Retrieves disaster declaration summaries from FEMA. |

### Emergency Management Performance Grant

| Action | Operation | Description |
| --- | --- | --- |
| [List Emergency Management Performance Grants](actions/list-emergency-management-performance-grants.md) | read | Retrieves emergency management performance grants from FEMA. |

### Fema Region

| Action | Operation | Description |
| --- | --- | --- |
| [List FEMA Regions](actions/list-fema-regions.md) | read | Retrieves FEMA regions. |

### Fema Web Declaration Area

| Action | Operation | Description |
| --- | --- | --- |
| [List FEMA Web Declaration Areas](actions/list-fema-web-declaration-areas.md) | read | Retrieves FEMA web declaration areas. |

### Fema Web Disaster Declaration

| Action | Operation | Description |
| --- | --- | --- |
| [List FEMA Web Disaster Declarations](actions/list-fema-web-disaster-declarations.md) | read | Retrieves FEMA web disaster declarations. |

### Fema Web Disaster Summary

| Action | Operation | Description |
| --- | --- | --- |
| [List FEMA Web Disaster Summaries](actions/list-fema-web-disaster-summaries.md) | read | Retrieves FEMA web disaster summaries. |

### Hazard Mitigation Assistance Project

| Action | Operation | Description |
| --- | --- | --- |
| [List Hazard Mitigation Assistance Projects](actions/list-hazard-mitigation-assistance-projects.md) | read | Retrieves hazard mitigation assistance projects from FEMA. |

### Hazard Mitigation Plan Status

| Action | Operation | Description |
| --- | --- | --- |
| [List Hazard Mitigation Plan Statuses](actions/list-hazard-mitigation-plan-statuses.md) | read | Retrieves hazard mitigation plan statuses from FEMA. |

### Hma Mitigated Property

| Action | Operation | Description |
| --- | --- | --- |
| [List HMA Mitigated Properties](actions/list-hma-mitigated-properties.md) | read | Retrieves HMA mitigated properties from FEMA. |

### Hma Project Financial Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [List HMA Project Financial Transactions](actions/list-hma-project-financial-transactions.md) | read | Retrieves HMA project financial transactions from FEMA. |

### Hma Subapplication

| Action | Operation | Description |
| --- | --- | --- |
| [List HMA Subapplications](actions/list-hma-subapplications.md) | read | Retrieves HMA subapplications from FEMA. |

### Hma Subapplication Financial Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [List HMA Subapplication Financial Transactions](actions/list-hma-subapplication-financial-transactions.md) | read | Retrieves HMA subapplication financial transactions from FEMA. |

### Hma Subapplication Nfip Crs Community

| Action | Operation | Description |
| --- | --- | --- |
| [List HMA Subapplications by NFIP CRS Communities](actions/list-hma-subapplications-by-nfip-crs-communities.md) | read | Retrieves HMA subapplications for NFIP CRS communities. |

### Hmgp Disaster Summary

| Action | Operation | Description |
| --- | --- | --- |
| [List HMGP Disaster Summaries](actions/list-hmgp-disaster-summaries.md) | read | Retrieves HMGP disaster summaries from FEMA. |

### Housing Assistance Owner Record

| Action | Operation | Description |
| --- | --- | --- |
| [List Housing Assistance Owners](actions/list-housing-assistance-owners.md) | read | Retrieves housing assistance owner records from FEMA. |

### Housing Assistance Renter Record

| Action | Operation | Description |
| --- | --- | --- |
| [List Housing Assistance Renters](actions/list-housing-assistance-renters.md) | read | Retrieves housing assistance renter records from FEMA. |

### Ihp Valid Registration

| Action | Operation | Description |
| --- | --- | --- |
| [List IHP Valid Registrations](actions/list-ihp-valid-registrations.md) | read | Retrieves IHP valid registrations from FEMA. |

### Individual Assistance Housing Registrant

| Action | Operation | Description |
| --- | --- | --- |
| [List Individual Assistance Housing Registrants](actions/list-individual-assistance-housing-registrants.md) | read | Retrieves individual assistance housing registrants from FEMA. |

### Ipaws Archived Alert

| Action | Operation | Description |
| --- | --- | --- |
| [List IPAWS Archived Alerts](actions/list-ipaws-archived-alerts.md) | read | Retrieves IPAWS archived alerts from FEMA. |

### Mission Assignment

| Action | Operation | Description |
| --- | --- | --- |
| [List Mission Assignments](actions/list-mission-assignments.md) | read | Retrieves mission assignments from FEMA. |

### Multiple Loss Flood Property

| Action | Operation | Description |
| --- | --- | --- |
| [List Multiple Loss Flood Properties](actions/list-multiple-loss-flood-properties.md) | read | Retrieves multiple loss flood properties from FEMA. |

### Nfip Claim

| Action | Operation | Description |
| --- | --- | --- |
| [List NFIP Claims](actions/list-nfip-claims.md) | read | Retrieves NFIP claims from FEMA. |

### Nfip Community Layer Comprehensive Record

| Action | Operation | Description |
| --- | --- | --- |
| [List NFIP Community Layer Comprehensive](actions/list-nfip-community-layer-comprehensive.md) | read | Retrieves NFIP community layer records from FEMA. |

### Nfip Community Status Book Entry

| Action | Operation | Description |
| --- | --- | --- |
| [List NFIP Community Status Book](actions/list-nfip-community-status-book.md) | read | Retrieves the NFIP Community Status Book from FEMA. |

### Nfip Multiple Loss Property

| Action | Operation | Description |
| --- | --- | --- |
| [List NFIP Multiple Loss Properties](actions/list-nfip-multiple-loss-properties.md) | read | Retrieves NFIP multiple loss properties from FEMA. |

### Nfip Policy

| Action | Operation | Description |
| --- | --- | --- |
| [List NFIP Policies](actions/list-nfip-policies.md) | read | Retrieves NFIP policies from FEMA. |

### Nfip Residential Penetration Rate

| Action | Operation | Description |
| --- | --- | --- |
| [List NFIP Residential Penetration Rates](actions/list-nfip-residential-penetration-rates.md) | read | Retrieves NFIP residential penetration rates from FEMA. |

### Non-disaster Firefighter Grant

| Action | Operation | Description |
| --- | --- | --- |
| [List Non-Disaster Firefighter Grants](actions/list-non-disaster-firefighter-grants.md) | read | Retrieves non-disaster firefighter grants from FEMA. |

### Openfema Data Set

| Action | Operation | Description |
| --- | --- | --- |
| [List OpenFEMA Data Sets](actions/list-openfema-data-sets.md) | read | Retrieves OpenFEMA data sets from FEMA. |

### Openfema Data Set Field

| Action | Operation | Description |
| --- | --- | --- |
| [List OpenFEMA Data Set Fields](actions/list-openfema-data-set-fields.md) | read | Retrieves OpenFEMA data set fields from FEMA. |

### Public Assistance Applicant

| Action | Operation | Description |
| --- | --- | --- |
| [List Public Assistance Applicants](actions/list-public-assistance-applicants.md) | read | Retrieves public assistance applicants from FEMA. |

### Public Assistance Funded Project Detail

| Action | Operation | Description |
| --- | --- | --- |
| [List Public Assistance Funded Project Details](actions/list-public-assistance-funded-project-details.md) | read | Retrieves public assistance funded project details from FEMA. |

### Public Assistance Funded Project Summary

| Action | Operation | Description |
| --- | --- | --- |
| [List Public Assistance Funded Project Summaries](actions/list-public-assistance-funded-project-summaries.md) | read | Retrieves public assistance funded project summaries from FEMA. |

### Public Assistance Grant Award Activity

| Action | Operation | Description |
| --- | --- | --- |
| [List Public Assistance Grant Award Activities](actions/list-public-assistance-grant-award-activities.md) | read | Retrieves public assistance grant award activities from FEMA. |

### Public Assistance Program Delivery

| Action | Operation | Description |
| --- | --- | --- |
| [List Public Assistance Program Deliveries](actions/list-public-assistance-program-deliveries.md) | read | Retrieves public assistance program deliveries from FEMA. |

### Public Assistance Second Appeal

| Action | Operation | Description |
| --- | --- | --- |
| [List Public Assistance Second Appeals](actions/list-public-assistance-second-appeals.md) | read | Retrieves public assistance second appeals from FEMA. |

### Registration Intake Ihp Record

| Action | Operation | Description |
| --- | --- | --- |
| [List Registration Intake IHP Records](actions/list-registration-intake-ihp-records.md) | read | Retrieves registration intake IHP records from FEMA. |

### Training Class Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [List Training Class Schedule](actions/list-training-class-schedule.md) | read | Retrieves the FEMA training class schedule. |

### Training Course Catalog Entry

| Action | Operation | Description |
| --- | --- | --- |
| [List Training Course Catalog](actions/list-training-course-catalog.md) | read | Retrieves FEMA training course catalog entries. |

