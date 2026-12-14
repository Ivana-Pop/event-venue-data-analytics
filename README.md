# Event & Venue Data Exploration, Quality Assessment & AI-Assisted Dashboard

## Live Dashboard

**[Open the Interactive Dashboard](https://ivana-pop.github.io/event-venue-data-analytics/)**

Explore the project findings through six interactive sections covering event analysis, venue and location data, entity relationships, data quality assessment, and methodology.


### Independent Portfolio Project

An independent portfolio project demonstrating how data research, structured validation, exploratory analysis, and analytical thinking can be applied to understand complex datasets, identify data quality issues, investigate relationships, and communicate findings through an interactive dashboard developed with Claude AI assistance.

The project builds on my professional experience in Data Research and Data Operations, extending it into practical data exploration, descriptive analysis, metric evaluation, and AI-assisted data visualisation.

---

## Project Overview

The project explores a collection of event and venue datasets, focusing on their structure, completeness, consistency, relationships, and analytical value.

Rather than focusing only on record-level checks, the work involved investigating how the datasets connect, evaluating the reliability of their information, identifying patterns and exceptions, and interpreting what the results reveal about the underlying data.

The project followed a structured process involving:

- Understanding dataset structures and relationships.
- Exploring distributions, patterns, and data coverage.
- Assessing data quality across multiple dimensions.
- Validating relationships and consistency between datasets.
- Identifying anomalies, potential duplicates, and definition gaps.
- Calculating and reviewing analytical metrics.
- Interpreting findings and identifying potential areas for improvement.
- Communicating results through an AI-assisted interactive dashboard.

## Dataset Overview

The analysis covered the following datasets:

| **Dataset** | **Records** | **Description** |
|---|---:|---|
| Events | 128,064 | Event-level information |
| Places | 84,247 | Venue and location information |
| Event Places | 114,045 | Relationships between events and places |
| Event Performers | 128,064 | Additional event-related export, excluded from analytical use due to detected data damage |

The datasets were examined for structure, uniqueness, completeness, consistency, validity, and referential integrity.

## Areas of Investigation

### 1. Data Exploration & Understanding

- Examined dataset structures, fields, record counts, and identifiers.
- Identified primary and foreign key relationships.
- Explored event types, dates, countries, and venue characteristics.
- Investigated parent-child event structures and multi-place relationships.
- Examined distributions and coverage across the available data.

### 2. Data Quality Assessment

The assessment covered five dimensions:

- **Completeness** – presence of important fields and location information.
- **Uniqueness** – identifier uniqueness and potential duplicate records.
- **Consistency** – agreement between related fields and datasets.
- **Validity** – date values, geographical coordinates, country codes, and field-level rules.
- **Referential Integrity** – validity of relationships between events, places, and parent records.

The assessment distinguished between missing information, observations, confirmed issues, and fields with unclear definitions.

### 3. Relationship & Structural Validation

- Validated event-to-place relationships using record identifiers.
- Examined parent-child event hierarchies.
- Compared relationship counts against actual linked records.
- Investigated multi-place events and location coverage.
- Checked for orphan records and circular hierarchy relationships.
- Reviewed consistency between related event and venue attributes.

### 4. Exploratory & Descriptive Analysis

- Examined event distribution by type, year, and country.
- Explored event volume patterns and historical trends.
- Reviewed cancellation patterns over time.
- Investigated venue usage and geographical coverage.
- Examined country concentration and event seasonality.
- Identified patterns in missing information and potential duplicate records.

### 5. Analytical Interpretation

The work extended beyond calculating metrics. Results were reviewed in context to distinguish meaningful findings from misleading indicators.

This included:

- Comparing recorded and valid geographical coverage.
- Evaluating percentages using explicit numerators and denominators.
- Distinguishing potential duplicates from confirmed duplicates.
- Investigating unusual values and relationship exceptions.
- Documenting ambiguous field definitions rather than making unsupported assumptions.
- Translating validation results into understandable findings and potential areas for improvement.

---

## Key Analytical Findings

The analysis identified the following patterns and data quality observations:

- **Dataset scope:** 128,064 event records and 84,247 place records were examined.
- **Place coverage:** 88.23% of event records have at least one associated place.
- **Country completeness:** Country information is available for 90.86% of event records.
- **Used venues:** 21,074 distinct places are referenced by event records, representing 25.01% of all place records.
- **Venue coordinates:** 65.02% of used places have recorded coordinates. After excluding invalid coordinates, valid coordinate coverage is 65.00%.
- **Country concentration:** The three most represented countries account for 58.6% of events with a known country.
- **Cancellation patterns:** 3,343 event records are marked as cancelled, representing 2.61% of all event records.
- **Relationship integrity:** No orphan records were found across the six applicable referential integrity checks.
- **Potential duplicate events:** 1,245 stronger candidate groups were identified for further investigation. These are candidates, not confirmed duplicates.

Additional issues included circular event hierarchies, invalid geographical coordinates, date inconsistencies, and a damaged supplementary export.

All findings are interpreted within their relevant scope and denominator. Missing values and potential duplicates are not automatically classified as confirmed errors.

---

## Interactive Dashboard

The project includes a standalone HTML dashboard developed with Claude AI assistance to present the analytical results in an accessible and interactive format.

The dashboard contains six sections:

1. **Executive Overview** – key dataset metrics, coverage indicators, and important observations.
2. **Event Analysis** – event distribution, time patterns, country concentration, and cancellations.
3. **Venue & Location** – venue usage, venue types, and geographical data completeness.
4. **Event Relationships** – event-place relationships, multi-place records, and parent-child structures.
5. **Data Quality & Analytical Insights** – detailed quality indicators, validation results, and identified issues.
6. **Methodology & Findings** – analytical definitions, validation approach, limitations, and key findings.

The dashboard includes KPI cards, interactive charts, filters, and sortable tables.

### My Contribution & AI-Assisted Development

## Project Documentation

- [Project Methodology](docs/methodology.md) – analytical workflow, validation approach, and methodology principles.
- [Data Quality Assessment](docs/data-quality-assessment.md) – detailed data quality dimensions, checks, results, and status definitions.
- [Analytical Findings](docs/analytical-findings.md) – key findings, metrics, patterns, and areas identified for further investigation.

### My Contribution & AI-Assisted Development

My contribution focused on the analytical direction, investigation, and review of the project:

- Defining the areas of investigation and analytical questions.
- Identifying relevant metrics and validation requirements.
- Reviewing dataset structures and relationships.
- Examining data quality results and analytical findings.
- Reviewing calculations, denominators, and interpretations.
- Identifying issues and distinguishing confirmed findings from observations.
- Structuring the information and deciding how findings should be communicated.

Claude AI was used as a technical development assistant to support data exploration workflows, analytical calculations, code generation, dashboard implementation, and interactive visualisation.

The dashboard development represents a practical application of the Udemy training **Dashboards in Minutes with Claude AI: Stunning and NOW!**

The project demonstrates an AI-assisted approach to analytical work. It does not claim independent software development or advanced programming expertise.

---

## Methodology

The project followed a structured analytical workflow:

**Data Understanding → Exploration → Validation → Analysis → Interpretation → Visualisation**

Key principles included:

- Validate relationships using identifiers rather than row positions.
- Use explicit numerators and denominators for percentages and rates.
- Distinguish missing values from confirmed data quality issues.
- Separate recorded geographical coordinates from valid coordinates.
- Treat potential duplicates as candidates requiring further investigation.
- Document ambiguous field definitions instead of making unsupported assumptions.
- Preserve the original source datasets during the assessment.
- Review calculated results against validation outputs.

### Data Quality Assessment Status

Four outcome categories were used:

- **Pass** – the tested rule was satisfied.
- **Observation** – a finding requiring context or further review.
- **Confirmed issue** – a verified data quality problem.
- **Definition unclear** – the available information does not establish a reliable expected rule.

No single overall data quality score was calculated because the indicators measure different aspects of data quality.

---

## Tools & Learning Context

The project combines practical data research and validation experience with developing analytical and AI-assisted dashboard capabilities.

| **Tool / Area** | **Application** |
|---|---|
| Microsoft Excel | Data inspection, structured review, and validation results |
| SQL | Foundational query knowledge and SQL-supported validation checks |
| Python / Pandas | AI-assisted data exploration, calculations, and validation workflows |
| Claude AI | AI-assisted analysis, code generation, and dashboard development |
| HTML, CSS, JavaScript, Chart.js | Technical components of the interactive dashboard |

The project was developed as a practical learning and portfolio exercise. The technical implementation was supported by Claude AI. The use of these technologies in this project should not be interpreted as a claim of advanced or independent programming proficiency.

### Relevant Training

- **Dashboards in Minutes with Claude AI: Stunning and NOW!** – Udemy, completed.
- **SQL & Power BI: Your Data Analytics & Visualisation Journey** – Data Civilisation.
- **Data Quality Masterclass** – George Smarts.
- **AWS Data Analytics Specialty (DAS-C01) Training** – completed; not certified.

The SQL and Power BI training represents foundational learning and development, not professional Power BI implementation experience.

---

## Limitations & Considerations

- Dataset records represent entries in the supplied datasets and should not automatically be interpreted as unique real-world events.
- Potential duplicate records require further investigation before being classified as duplicates.
- Some field definitions are unclear and are reported accordingly.
- Missing information is not automatically treated as incorrect information.
- Geographical coverage metrics distinguish between recorded and valid coordinates.
- The supplementary event-performers export was excluded from analytical use after data integrity issues were identified.
- The analysis reflects the supplied datasets and their available fields; it does not establish the completeness of the underlying real-world event universe.

---

## Data Privacy

This public portfolio repository is intended to contain the interactive dashboard, project documentation, methodology, and aggregated analytical findings only.

Original datasets, private validation workbooks, record-level findings, and detailed exception lists are excluded from the public repository.

---

## Project Status

Data exploration, quality assessment, analytical review, and interactive dashboard development completed. Public portfolio documentation and presentation are being finalised.

---

## About This Project

This project reflects the intersection of my professional experience in Data Research, Data Operations, and Data Quality with my developing interest in data analytics and AI-assisted visualisation.

It demonstrates how detailed research, structured validation, analytical thinking, and the interpretation of data can be brought together to produce meaningful findings and communicate them through an interactive dashboard.
