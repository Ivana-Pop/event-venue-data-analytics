# Project Methodology

## 1. Purpose

This document describes the analytical approach used in the Event & Venue Data Analytics portfolio project.

The project demonstrates how structured data research, validation, exploratory analysis, and analytical thinking can be applied to understand complex datasets, investigate data quality, examine relationships, and communicate findings through an interactive dashboard developed with Claude AI assistance.

The work builds on practical experience in Data Research and Data Operations, extending it into a structured analytical project.

## 2. Dataset Structure

The analysis covered four supplied datasets:

| Dataset | Records | Description |
|---|---:|---|
| Events | 128,064 | Event-level information |
| Places | 84,247 | Venue and location information |
| Event Places | 114,045 | Relationships between events and places |
| Event Performers | 128,064 | Supplementary event-related export, excluded from analytical use after data damage was identified |

The datasets were examined to understand their structure, identifiers, fields, and relationships before analytical metrics were defined.

## 3. Analytical Workflow

The project followed a structured workflow:

**Data Structure → Exploration → Validation → Analysis → Interpretation → Visualisation**

### 3.1 Data Structure and Exploration

Initial exploration focused on:

- Record counts, columns, field types, and unique identifiers.
- Primary and foreign key relationships.
- Event and venue characteristics.
- Date, country, and location coverage.
- Parent-child event structures.
- Multi-place event relationships.

### 3.2 Data Quality Assessment

The assessment covered five dimensions:

- **Completeness:** availability of important information and fields.
- **Uniqueness:** identifier uniqueness and potential duplicate records.
- **Consistency:** agreement between related fields and datasets.
- **Validity:** compliance with defined date, geographical, and field-level rules.
- **Referential Integrity:** validity of relationships between linked records.

### 3.3 Relationship Validation

Relationship checks examined:

- Event-to-place references.
- Event-place link records.
- Parent-child event relationships.
- Root event references.
- Relationship counts and hierarchy consistency.
- Potential circular relationships.

Identifiers were used to validate relationships rather than relying on row positions.

### 3.4 Exploratory and Statistical Analysis

The analysis examined:

- Event distribution by type, year, and country.
- Cancellation patterns over time.
- Venue usage and geographical coverage.
- Country concentration.
- Event seasonality.
- Missing information and potential duplicate patterns.

The objective was to identify patterns that could be interpreted in the context of the dataset, rather than automatically treating every unusual value as an error.

## 4. Validation Principles

The following principles were applied throughout the project:

1. Use explicit numerators and denominators when reporting percentages.
2. Distinguish missing information from confirmed data quality issues.
3. Separate recorded geographical coordinates from valid coordinates.
4. Treat potential duplicates as candidates requiring further investigation.
5. Document ambiguous field definitions rather than making unsupported assumptions.
6. Preserve the original source datasets during the assessment.
7. Validate important calculations independently where possible.

## 5. Data Quality Outcome Categories

Each assessment indicator was assigned one of four outcomes:

| Status | Meaning |
|---|---|
| Pass | The indicator meets the defined validation rule. |
| Observation | A condition was identified that requires context or further review, but is not automatically a confirmed error. |
| Confirmed issue | Evidence demonstrates that the defined rule has been violated. |
| Definition unclear | The available information does not provide a sufficiently clear definition to support a reliable pass/fail conclusion. |

No single overall data quality score was calculated because the indicators measure different aspects of data quality.

## 6. Analytical Verification

Important counts and calculations were reviewed using Python/Pandas and independent SQL validation.

Microsoft Excel was also used for data inspection, structured review, and validation result assessment.

The aim was to reduce calculation errors and ensure that reported metrics were supported by the underlying data.

## 7. AI-Assisted Dashboard Development

Claude AI was used as a technical development assistant during the dashboard development process.

The dashboard translates the analytical requirements and findings into an interactive presentation using HTML, CSS, JavaScript, and Chart.js.

The work involved defining the analytical scope, identifying relevant metrics, reviewing outputs, checking calculations, and evaluating whether the visual presentation communicated the findings accurately.

AI assistance supported the technical implementation; it does not replace the analytical review and interpretation performed as part of the project.

## 8. Visualisation and Communication

The final dashboard contains six sections:

1. Executive Overview
2. Event Analysis
3. Venue & Location
4. Event Relationships
5. Data Quality & Analytical Insights
6. Methodology & Findings

The dashboard is designed to make the findings accessible to both technical and non-technical audiences.

## 9. Limitations

- Dataset records should not automatically be interpreted as unique real-world events.
- Potential duplicates are not confirmed duplicates.
- Some field definitions remain unclear.
- Missing information is not automatically classified as incorrect.
- Geographical completeness and coordinate validity are measured separately.
- The supplementary Event Performers export was excluded from analytical use after data integrity issues were identified.

## 10. Project Approach

This project connects practical data research and data quality experience with analytical investigation, structured validation, interpretation, and AI-assisted dashboard development.

It demonstrates an evolving analytical skill set through a documented, evidence-based project.
