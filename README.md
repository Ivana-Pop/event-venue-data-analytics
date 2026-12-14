# Event & Venue Data Analytics

### Independent Data Analytics & Data Quality Portfolio Project

An independent analytical project exploring event and venue datasets through structured data exploration, data quality assessment, relationship validation, statistical analysis, and an interactive dashboard.

The project demonstrates an end-to-end analytical approach: understanding data structures, identifying quality issues, validating relationships, calculating meaningful metrics, interpreting patterns, and communicating findings through visualisation.

---

## Project Overview

The analysis examines a dataset containing event records, venue information, and relationships between events and places.

The objective is to understand the structure, reliability, completeness, and consistency of the data, while identifying meaningful patterns and potential data quality issues.

The project follows a structured analytical workflow, from initial data exploration to validation, statistical analysis, interpretation, and dashboard development.

## Dataset Overview

The analysis covered the following datasets:

| Dataset | Records | Description |
|---|---:|---|
| Events | 128,064 | Event-level information |
| Places | 84,247 | Venue and location information |
| Event Places | 114,045 | Relationships between events and places |
| Event Performers | 128,064 | Additional event-related export, excluded from analytical use due to detected data damage |

The datasets were examined for structure, uniqueness, completeness, consistency, validity, and referential integrity.

## Analytical Scope

### 1. Data Exploration

- Examined dataset structure, fields, record counts, and key identifiers.
- Identified primary and foreign key relationships.
- Explored event types, dates, countries, and venue characteristics.
- Investigated parent-child event structures and multi-place relationships.

### 2. Data Quality Assessment

The assessment covered five main dimensions:

- **Completeness** – presence of important fields and location information.
- **Uniqueness** – unique identifiers and potential duplicate records.
- **Consistency** – agreement between related fields and datasets.
- **Validity** – date formats, geographical coordinates, country codes, and other field-level rules.
- **Referential Integrity** – validity of relationships between events, places, and parent records.

### 3. Relationship Analysis

- Validated event-to-place relationships.
- Examined parent-child event hierarchies.
- Checked relationship counts against source records.
- Investigated multi-place events and location coverage.
- Identified circular hierarchy relationships and other exceptions.

### 4. Statistical Analysis

- Analysed event distribution by type, year, and country.
- Examined cancellation patterns over time.
- Explored venue usage and geographical coverage.
- Investigated country concentration and event seasonality.
- Identified patterns in missing data and potential duplicate records.

---

## Key Analytical Findings

The analysis identified several important patterns and data quality observations:

- **Event and place relationships:** 128,064 event records and 84,247 place records were examined, with 21,074 distinct places referenced by events.
- **Location coverage:** 88.23% of event records have at least one associated place.
- **Country completeness:** Country information is available for 90.86% of event records.
- **Venue coordinates:** 65.02% of used places have recorded coordinates; after excluding invalid coordinates, valid coordinate coverage is 65.00%.
- **Country concentration:** The three most represented countries account for 58.6% of events with a known country.
- **Cancellation patterns:** 3,343 records are marked as cancelled (2.61% of all event records).
- **Relationship integrity:** No orphan records were found in the six applicable referential integrity checks.
- **Potential duplicate events:** 1,245 stronger candidate groups were identified for further review. These are candidates, not confirmed duplicates.

The analysis also identified specific issues, including circular event hierarchies, invalid geographical coordinates, date inconsistencies, and a damaged supplementary export.

These findings are reported with their relevant scope, numerator, denominator, and interpretation. Missing information and potential duplicates are not automatically classified as confirmed errors.

---

## Interactive Dashboard

The project includes a standalone interactive HTML dashboard designed to communicate the analysis through six sections:

1. **Executive Overview** – key metrics and overall dataset observations.
2. **Event Analysis** – event distribution, time patterns, country concentration, and cancellations.
3. **Venue & Location** – venue coverage, types, and geographical completeness.
4. **Event Relationships** – event-place relationships and parent-child structures.
5. **Data Quality & Analytical Insights** – detailed quality indicators and validation results.
6. **Methodology & Findings** – definitions, analytical decisions, limitations, and key findings.

The dashboard uses interactive charts, filters, tables, and KPI indicators to make the results accessible to both technical and non-technical audiences.

---

## Methodology

The project followed a structured process:

**Data Structure → Exploration → Validation → Analysis → Interpretation → Visualisation**

Key methodological principles:

- Validate relationships using identifiers rather than row positions.
- Use explicit denominators for percentages and rates.
- Distinguish missing values from confirmed data quality issues.
- Separate recorded geographical coordinates from valid coordinates.
- Treat potential duplicates as candidates requiring further investigation.
- Document ambiguous field definitions instead of making unsupported assumptions.
- Preserve the original source datasets during analysis.

The data quality assessment uses four outcome categories:

- Pass
- Observation
- Confirmed issue
- Definition unclear

No single overall data quality score is presented because the different indicators measure distinct aspects of data quality.

---

## Tools & Approach

- **Microsoft Excel** – data inspection, structured validation, and result review.
- **Python / Pandas** – data exploration, calculations, and validation.
- **SQL** – independent validation of analytical counts and results.
- **Claude AI** – AI-assisted analytical development, dashboard implementation, and code support.
- **HTML, CSS, JavaScript, and Chart.js** – interactive dashboard presentation.

AI-assisted development was used as a technical support approach. The analytical questions, validation requirements, review of results, and interpretation of findings formed the basis of the project.

---

## Limitations & Considerations

- Dataset records represent entries in the supplied datasets and should not automatically be interpreted as unique real-world events.
- Potential duplicate records require further investigation before being classified as duplicates.
- Some fields have unclear definitions and are therefore reported as such.
- Missing information is not automatically treated as incorrect information.
- Geographical coverage metrics distinguish between recorded and valid coordinates.
- The supplementary event-performers export was excluded from analytical use after data integrity issues were identified.

---

## Data Privacy

This public portfolio repository is intended to contain the dashboard, methodology, and aggregated analytical findings only.

Original datasets, private validation workbooks, record-level findings, and detailed exception lists are not included.

---

## Project Status

Analytical assessment and dashboard development completed. Portfolio documentation and public presentation are being finalised.

---

## About This Project

This project demonstrates the application of data research, structured validation, data quality assessment, analytical thinking, and AI-assisted dashboard development.

It reflects an approach that connects detailed data investigation with measurable findings and clear communication.
