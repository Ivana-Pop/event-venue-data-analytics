# Data Quality Assessment

## 1. Purpose

This document describes the data quality assessment performed as part of the Event & Venue Data Analytics portfolio project.

The assessment focused on evaluating the completeness, uniqueness, consistency, validity, and referential integrity of the supplied datasets.

The objective was to identify data quality strengths, potential issues, unusual patterns, and areas requiring further investigation.

The assessment was designed to distinguish confirmed data quality issues from missing information, potential duplicates, and cases where the available field definitions were insufficient for a reliable conclusion.

## 2. Assessment Scope

The assessment covered four supplied datasets:

| Dataset | Records | Assessment Scope |
|---|---:|---|
| Events | 128,064 | Event attributes, dates, identifiers, locations, and relationships |
| Places | 84,247 | Venue attributes, geographical information, and identifiers |
| Event Places | 114,045 | Event-to-place relationship records |
| Event Performers | 128,064 | Supplementary export integrity; excluded from analytical use after data damage was identified |

The original source datasets were preserved during the assessment.

## 3. Data Quality Dimensions

Five dimensions were used to structure the assessment.

### 3.1 Completeness

Completeness measures whether relevant information is populated in the available records.

Key indicators included:

| Indicator | Result | Interpretation |
|---|---:|---|
| Event names populated | 128,064 / 128,064 (100%) | All event records contain a name |
| Event type populated | 128,064 / 128,064 (100%) | All records contain a type classification |
| Specific event type populated | 120,735 / 128,064 (94.28%) | Some records have no specific subtype |
| Begin date populated | 127,492 / 128,064 (99.55%) | A small number of records have no begin date |
| End date populated | 126,187 / 128,064 (98.53%) | End dates are not available for all records |
| Event country populated | 116,364 / 128,064 (90.86%) | Country information is missing for some events |
| At least one associated place | 112,988 / 128,064 (88.23%) | Most events have a place association |
| At least one artist | 111,611 / 128,064 (87.15%) | Based on the direct artist count field |

Venue completeness was also examined.

Among the 21,074 places referenced by events:

- 65.02% have recorded geographical coordinates.
- 77.31% have an address.
- 98.41% have a country.
- 94.31% have a venue type.

These measurements describe field population, not necessarily the accuracy or validity of the information.

### 3.2 Uniqueness

Uniqueness checks examined identifiers and potential duplicate records.

| Indicator | Result | Assessment |
|---|---:|---|
| Unique event IDs | 128,064 / 128,064 | Pass |
| Unique place IDs | 84,247 / 84,247 | Pass |
| Unique event-place pairs | 114,045 / 114,045 | Pass |
| Stronger candidate duplicate event groups | 1,245 groups | Further investigation required |
| Candidate duplicate places with same name and address | 26 groups | Further investigation required |

The stronger event duplicate candidates involved 2,501 records among 112,280 eligible dated events with direct place references (2.23%).

These records were classified as candidates rather than confirmed duplicates. Similar names, dates, and locations can also represent legitimate separate events.

Potential duplicate places were also investigated using name, address, country, area, and geographical coordinates. Shared attributes alone were not considered sufficient evidence for merging records.

### 3.3 Consistency

Consistency checks examined whether related fields and datasets agreed with each other.

Key results included:

| Validation | Result | Outcome |
|---|---:|---|
| `n_places` against event-place relationship counts | 128,064 / 128,064 | Pass |
| `is_sub_event` against `parent_event_id` | 128,064 / 128,064 | Pass |
| `n_child_events` against actual child records | 128,064 / 128,064 | Pass |
| Event country against associated place country | 110,574 comparable cases | Pass |
| Event area against associated place area | 111,233 comparable cases | Pass |
| Begin date components | 100% agreement | Pass |
| End date before begin date | 1 / 124,393 full-date pairs | Confirmed issue |

Additional observations included:

- Six child-parent country differences were identified among 19,134 comparable cases.
- Some child event dates fell outside the parent event date range.
- A small number of cancelled events contained setlist information.
- Some event and place attributes could not be fully assessed because their definitions were unclear.

These findings were interpreted according to the relevant relationship and field rules rather than automatically treating every difference as an error.

### 3.4 Validity

Validity checks assessed whether values complied with defined field-level rules.

The assessment included dates, country codes, geographical coordinates, and other structured fields.

| Indicator | Result | Interpretation |
|---|---:|---|
| Well-formed begin dates | 127,492 / 127,492 | Pass |
| Valid full-date calendar values | 125,715 / 125,715 | Pass |
| Begin years within 1900–2026 | 126,147 / 127,492 (98.95%) | Historical and future-date observations |
| Event country codes in ISO 3166-1 | 116,191 / 116,364 (99.85%) | Special and historical codes require interpretation |
| Place country codes in ISO 3166-1 | 75,310 / 75,350 (99.95%) | Special and historical codes require interpretation |
| Coordinates within valid geographical ranges | 31,220 / 31,235 (99.95%) | 15 confirmed coordinate issues |
| Latitude/longitude pairing | No mismatches | Pass |

#### Date observations

The dataset contained:

- 746 event records dated before 1900.
- 599 event records dated after 2026.

These values were retained as observations requiring contextual interpretation. An unusual date was not automatically classified as invalid.

#### Geographical coordinate issues

A total of 15 place records contained coordinates outside valid geographical ranges:

- 14 longitude issues.
- 1 latitude issue.

Three of these places were referenced by events.

For used places, valid coordinate coverage was 13,699 / 21,074 (65.00%). This is distinct from recorded coordinate coverage of 13,702 / 21,074 (65.02%).

#### Country code observations

A small number of country codes did not match the ISO 3166-1 list. Some represented special or historical codes, including XW, XC, XK, SU, XE, and XG.

These were not automatically classified as invalid because their interpretation depends on the context of the underlying location.

### 3.5 Referential Integrity

Referential integrity checks examined whether linked records referenced existing identifiers.

| Relationship | Orphan Records | Result |
|---|---:|---|
| `events.place_id` → `places.place_id` | 0 | Pass |
| `event_places.event_id` → `events.event_id` | 0 | Pass |
| `event_places.place_id` → `places.place_id` | 0 | Pass |
| `parent_event_id` → `events.event_id` | 0 | Pass |
| `root_event_id` → `events.event_id` | 0 | Pass |
| Direct event place references in `event_places` | 0 missing | Pass |

No orphan records were found in the six applicable referential integrity checks.

However, a separate hierarchy validation identified one circular parent-child relationship involving two event records. Five records were affected within the associated event tree.

This demonstrates that valid foreign key
