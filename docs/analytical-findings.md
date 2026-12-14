# Analytical Findings

## 1. Purpose

This document presents the main analytical findings identified during the Event & Venue Data Analytics portfolio project.

The analysis explored event distribution, time patterns, geographical concentration, cancellation records, venue usage, and relationships between events and places.

The objective was to move beyond individual data checks and identify broader patterns, interpret their significance, and communicate findings supported by the available dataset.

All findings refer to records in the supplied datasets. They should not automatically be interpreted as a complete representation of real-world event activity.

## 2. Dataset Overview

The analysis covered the following datasets:

| Dataset | Records | Description |
|---|---:|---|
| Events | 128,064 | Event-level information |
| Places | 84,247 | Venue and location information |
| Event Places | 114,045 | Relationships between events and places |
| Event Performers | 128,064 | Supplementary event-related export, excluded from analytical use due to detected data damage |

The main event analysis used 128,064 event records. Where information was missing or a metric required a narrower scope, the relevant denominator is stated separately.

## 3. Event Distribution

### 3.1 Event Types

The dataset is primarily composed of concerts and festivals.

| Event Type | Records | Share of All Events |
|---|---:|---:|
| Concert | 84,519 | 66.0% |
| Festival | 31,992 | 25.0% |
| Unspecified | 7,329 | 5.7% |
| Other types | 4,224 | 3.3% |
| **Total** | **128,064** | **100%** |

Concerts represent approximately two-thirds of the dataset, while festivals account for one-quarter.

The distribution provides important context for interpreting other metrics. For example, a festival may be represented by multiple event records, including separate days or sub-events.

### 3.2 Event Hierarchies

The event dataset contains both top-level events and sub-events.

- Top-level events: 99,958.
- Sub-events: 28,106.
- Total: 128,064.

A total of 7,382 events have child records.

The largest event tree contains 422 records, and the identified hierarchy depth ranges from 0 to 4.

These structures demonstrate that event records are not always independent entries. Hierarchical relationships need to be considered when interpreting event volumes and distributions.

## 4. Temporal Patterns

### 4.1 Event Distribution Over Time

Among the 128,064 event records:

- 127,492 contain a begin date.
- 126,147 have a begin year between 1900 and 2026.
- 746 are dated before 1900.
- 599 are dated after 2026.
- 572 have no begin date.

The following distribution uses the 126,147 records dated between 1900 and 2026.

| Period | Event Records |
|---|---:|
| Before 2000 | 24,349 |
| 2000–2009 | 18,351 |
| 2010–2019 | 41,994 |
| 2020–2026 | 41,453 |
| **Total** | **126,147** |

The 2010s contain the largest number of records among these broad periods.

Top-level event records increased from 4,492 in 2019 to 6,854 in 2024, representing an increase of approximately 52.6%.

This describes the distribution of records in the supplied dataset and does not, by itself, establish a change in real-world event activity.

### 4.2 Monthly Seasonality

Monthly patterns were examined using records from 2015–2019.

The analysis included 26,732 records with a populated begin month, out of 26,819 dated records in this period.

| Month | Share |
|---|---:|
| July | 13.8% |
| June | 11.5% |
| November | 10.4% |
| January | 3.2% |

July represents the largest share among the months examined, while January has the smallest share.

This indicates a seasonal pattern within the available records. It should be interpreted as a dataset-level observation rather than proof of a universal event-seasonality pattern.

## 5. Geographical Distribution

### 5.1 Country Coverage

Country information is available for 116,364 event records, representing 90.86% of the full dataset.

A total of 11,700 records have no country value.

The most represented countries are:

| Country | Event Records | Share of Events with Known Country |
|---|---:|---:|
| United States | 41,345 | 35.5% |
| Germany | 14,380 | 12.4% |
| United Kingdom | 12,412 | 10.7% |
| Japan | 6,979 | 6.0% |
| Canada | 5,602 | 4.8% |
| Netherlands | 4,783 | 4.1% |
| France | 4,481 | 3.9% |

The three most represented countries account for 68,137 records, or 58.6% of events with known country information.

The ten most represented countries account for 83.1%, while the twenty most represented account for 92.9%.

This indicates a strong geographical concentration in the supplied dataset.

### 5.2 Country Distribution and Concentration

The United States represents the largest share of event records with known country information.

The distribution is not evenly spread across countries:

- 212 country codes were observed.
- 141 codes have fewer than 10 event records.
- 84 country codes appear only once.
- The calculated Herfindahl-Hirschman Index (HHI) is 1,643, using the distribution of events with known country information.

The concentration measures describe the dataset's geographical distribution. They should not be interpreted as a measure of market share or the global distribution of events.

## 6. Cancellation Patterns

A total of 3,343 event records are marked as cancelled.

This represents 2.61% of all 128,064 event records.

The distribution varies considerably across years.

| Year | Cancelled Records | Total Records | Cancellation Rate |
|---|---:|---:|---:|
| 2015–2019 | 339 | 26,819 | 1.26% |
| 2020 | 948 | 2,440 | 38.9% |
| 2021 | 288 | 2,547 | 11.3% |
| 2022 | — | — | 3.6% |
| 2023 | — | — | 3.9% |
| 2024 | — | — | 3.4% |
| 2025 | — | — | 1.3% |
| 2026 | — | — | 2.2% |

The 2020 cancellation rate is substantially higher than the rates observed in the surrounding periods.

A total of 1,236 cancelled records, representing approximately 37% of all cancellations, are dated in 2020–2021.

Excluding these two years, the cancellation rate is 1.73% (2,098 / 121,160).

The difference is an important temporal pattern in the dataset. The available records alone do not establish the cause of the higher cancellation rates.

## 7. Venue and Location Analysis

### 7.1 Venue Usage

The Places dataset contains 84,247 place records.

Of these:

- 21,074 places are referenced by event records.
- 63,173 places are not referenced by events.
- 25.01% of all place records are used.

The high number of unused place records should not automatically be interpreted as a data quality issue. Some place types, such as studios, may have different purposes from event venues.

### 7.2 Geographical Information

The geographical completeness of used places was examined separately from the full Places dataset.

| Indicator | Used Places | All Places |
|---|---:|---:|
| Recorded coordinates | 65.02% | 37.08% |
| Valid coordinates | 65.00% | 37.06% |
| Address populated | 77.31% | 44.60% |
| Country populated | 98.41% | 89.44% |
| Venue type populated | 94.31% | 91.41% |

Used places have stronger geographical and descriptive coverage than the overall Places dataset.

The distinction between recorded and valid coordinates is important. Fifteen place records contain coordinates outside valid geographical ranges, including three places referenced by events.

Geographical visualisations should therefore use valid coordinates only.

### 7.3 Venue Concentration

Venue usage is concentrated among a smaller portion of the available place records.

A small number of frequently referenced places account for a substantial share of direct event-place relationships.

The top 1% of used places account for 23.2% of direct-place event records.

This indicates that event records are not distributed evenly across all available places.

## 8. Event and Place Relationships

The relationship analysis identified 21,074 distinct places referenced by events.

The relationship structure can be reconciled as follows:

- 20,775 places are referenced directly through `events.place_id`.
- 299 additional places are referenced only through the `event_places` relationship table.
- Total distinct places used: 21,074.

The `event_places` table contains 114,045 relationship records:

- 112,404 records correspond to direct place references.
- 1,641 additional relationship records belong to multi-place events.

A total of 584 events are associated with multiple places.

These results show why both direct references and relationship-table records must be considered when analysing event location coverage.

## 9. Missing Location Information

A total of 15,076 event records have no associated place.

The records can be divided into:

| Location Category | Records |
|---|---:|
| Area-only location | 5,198 |
| Location unknown | 9,878 |
| **Total** | **15,076** |

The distribution varies across event types.

| Event Type | Events Without a Place | Total Events | Share |
|---|---:|---:|---:|
| Festival | 6,874 | 31,992 | 21.5% |
| Concert | 5,362 | 84,519 | 6.3% |
| Unspecified | 1,859 | 7,329 | 25.4% |
| Launch | 337 | 846 | 39.8% |

This suggests that missing place associations are not evenly distributed across event categories.

The results provide a basis for further investigation into location coverage and the way different event types are represented.

## 10. Potential Duplicate Patterns

The analysis identified 1,245 stronger candidate duplicate groups, involving 2,501 event records.

These represent 2.23% of the 112,280 eligible dated events with direct place references.

The candidates were identified through combinations of event attributes and matching patterns.

However, similar records can represent legitimate separate events, such as different festival days or repeated performances.

For this reason, the results are classified as potential duplicates requiring further investigation, not confirmed duplicate records.

## 11. Key Analytical Findings

The main findings can be summarised as follows:

### Finding 1 – Geographical concentration

The three most represented countries account for 58.6% of events with known country information. The dataset has a strong geographical concentration.

### Finding 2 – Temporal variation

The distribution of event records varies across years. The 2020 cancellation rate is particularly high compared with surrounding periods.

### Finding 3 – Uneven venue usage

Only 25.01% of place records are referenced by events. The most frequently used places account for a substantial share of direct event-place relationships.

### Finding 4 – Different levels of location completeness

Used places have better address and country coverage than the full Places dataset, while coordinate coverage remains lower.

### Finding 5 – Relationship complexity

Direct event-place references alone do not describe the complete location structure. The additional relationship table identifies 299 places that would otherwise be missed.

## 12. Limitations and Interpretation

The findings should be interpreted within the limitations of the supplied datasets.

- Event records do not necessarily represent unique real-world events.
- Festival days and sub-events may be represented as separate records.
- Missing country or location information affects the denominator of geographical analysis.
- Cancellation rates describe the records and date fields available in the dataset; they do not establish causes.
- Potential duplicate groups require further investigation.
- Unusual dates and special country codes require contextual interpretation.
- Venue usage does not automatically indicate venue quality or operational activity.
- The dataset's extraction date and full collection methodology were not established.

## 13. Conclusion

The analysis identified meaningful patterns in event distribution, geographical concentration, temporal variation, cancellation records, venue usage, and event-place relationships.

By combining structured data exploration with validation and interpretation, the project demonstrates how detailed data investigation can be extended into broader analytical insights.

The findings provide the analytical foundation for the interactive dashboard, connecting data quality observations with measurable patterns and clear visual communication.
