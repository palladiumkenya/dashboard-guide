# HCF Automation Dashboards — Build Guide

This guide maps every chart in the HCF Automation Dashboards (Overall Snapshot, HIV Program, Communicable Diseases, Maternal Care) to the dbt analytics tables, providing the exact Superset chart type, dataset, and metric SQL needed to build each component.

For column-level reference see [superset_guide.md](superset_guide.md).

---

## Quick-Start Checklist

### 1. Superset Database Connection

Connect Superset to the PostgreSQL instance, scoped to the `analytics` schema.

### 2. Datasets to Create

Create one Superset dataset per program fact table. All live in the `analytics` schema.

| Superset Dataset Name | Table | Used by |
|---|---|---|
| HIV Data Values | `fct_hiv_data_values` | HIV dashboard, Overall Snapshot |
| HCF Data Values | `fct_hcf_data_values` | Maternal Care, Overall Snapshot |
| TB Data Values | `fct_tb_data_values` | Communicable Diseases, Overall Snapshot |
| Malaria Data Values | `fct_malaria_data_values` | Communicable Diseases, Overall Snapshot |
| Organisation Units | `dim_organisation_units` | Cascading geo filters, map charts |
| Periods | `dim_periods` | Period labels on axes |

### 3. Native Filters (shared across all dashboards)

Add these as native Superset filters. Set scope to all relevant charts.

| Filter | Column | Type | Cascades from |
|---|---|---|---|
| County | `county_name` | Value (multi-select) | — |
| Sub County | `sub_county_name` | Value (multi-select) | County |
| Facility | `facility_name` | Value (multi-select) | Sub County |
| Period | `period_date` | Date Range | — |
| Sex | `sex` | Value | — (HIV charts only) |
| Age Group | `broad_age_group` | Value | — (HIV charts only) |

### 4. Rate / Coverage Metric Pattern

All coverage and treatment rates in the data use a numerator/denominator split via the `metric_type` or `role` column. Always compute rates as:

```sql
SUM(CASE WHEN metric_type = 'numerator' THEN value_numeric END)
/ NULLIF(SUM(CASE WHEN metric_type = 'denominator' THEN value_numeric END), 0)
```

### 5. Known Gaps

| Gap | Resolution |
|---|---|
| UNAIDS national estimates (PLHIV, HIV Prevalence, New Infections, AIDS Deaths) | These are not in DHIS2. Create `seeds/reference/ref_hiv_national_estimates.csv` with columns `year, plhiv, hiv_prevalence_pct, new_infections, aids_deaths` and a simple pass-through dbt model |
| Partner / Agency filters | Not currently in the DHIS2 aggregate data model. Requires a separate metadata source |
| Kenya county GeoJSON | Required for choropleth maps. Download the Kenya county boundaries GeoJSON and register it in Superset under **Maps → Import** |

---

## Dashboard 1: Overall Snapshot

**Purpose:** Single-page KPI summary across all programs.

**Source tables:** `fct_hiv_data_values`, `fct_hcf_data_values`, `fct_tb_data_values`, `fct_malaria_data_values`

**Filters active:** County, Sub County, Facility, Period, Sex, Age Group

---

### HIV KPI Block

#### # People on ART
- **Chart type:** Big Number
- **Dataset:** HIV Data Values
- **Metric:**
```sql
SUM(CASE WHEN indicator_name = 'People on ART' AND metric_type = 'count'
    THEN value_numeric END)
```

#### # New HIV Diagnoses — Infants
- **Chart type:** Big Number
- **Dataset:** HIV Data Values
- **Metric:**
```sql
SUM(CASE WHEN indicator_group = 'HTS' AND age_group = '<1'
    THEN value_numeric END)
```

#### # New HIV Diagnoses — Children & Adults
- **Chart type:** Big Number
- **Dataset:** HIV Data Values
- **Metric:**
```sql
SUM(CASE WHEN indicator_group = 'HTS' AND broad_age_group IN ('0-14', '15+')
    THEN value_numeric END)
```

#### % Pregnant & Breastfeeding Women with HIV on ART
- **Chart type:** Big Number
- **Dataset:** HIV Data Values
- **Metric:**
```sql
SUM(CASE WHEN indicator_group = 'PMTCT' AND metric_type = 'numerator'
    THEN value_numeric END)
/ NULLIF(SUM(CASE WHEN indicator_group = 'PMTCT' AND metric_type = 'denominator'
    THEN value_numeric END), 0)
```

---

### TB KPI Block

#### # Patients with TB Notified
- **Chart type:** Big Number
- **Dataset:** TB Data Values
- **Metric:**
```sql
SUM(CASE WHEN indicator_name = '# TB notified' THEN value_numeric END)
```

---

### MCH KPI Block

#### % Pregnant Women with 4+ ANC Visits
- **Chart type:** Big Number with Gauge overlay
- **Dataset:** HCF Data Values
- **Metric (pre-computed coverage — use AVG):**
```sql
AVG(CASE WHEN indicator_name = 'ANC4 Coverage' THEN value_numeric END)
```
- If computing from raw counts, use:
```sql
SUM(CASE WHEN indicator_name = 'ANC 4+ Visits' AND metric_type = 'numerator'
    THEN value_numeric END)
/ NULLIF(SUM(CASE WHEN indicator_name = 'Estimated Pregnant Women'
    THEN value_numeric END), 0)
```

---

### Malaria KPI Block

#### % Confirmed Malaria Cases Receiving First-Line Treatment
- **Chart type:** Gauge + Big Number
- **Dataset:** Malaria Data Values
- **Metric:**
```sql
SUM(CASE WHEN indicator_name = '% confirmed malaria cases treated with AL'
    AND role = 'Numerator' THEN value_numeric END)
/ NULLIF(SUM(CASE WHEN indicator_name = '% confirmed malaria cases treated with AL'
    AND role = 'Denominator' THEN value_numeric END), 0)
```

#### Total Confirmed Malaria Cases (vs last period)
- **Chart type:** Big Number with Trend Line
- **Dataset:** Malaria Data Values
- **Metric:** `SUM(value_numeric)` where `role = 'Numerator'` and `indicator_name = '% confirmed malaria cases treated with AL'`
- **Enable period-over-period comparison** in chart settings

#### Confirmed Cases — 12-Month Trend
- **Chart type:** Line Chart
- **Dataset:** Malaria Data Values
- **X-axis:** `period_date`
- **Metric:** `SUM(CASE WHEN role = 'Numerator' THEN value_numeric END)`
- **Filter:** `indicator_name = '% confirmed malaria cases treated with AL'`

#### Treatment Coverage (%) — 12-Month Trend
- **Chart type:** Line Chart
- **Dataset:** Malaria Data Values
- **X-axis:** `period_date`
- **Metric:** numerator / denominator ratio (see above)

---

### Immunization KPI Block

#### MCV1 Coverage (%) — 12-Month Trend
- **Chart type:** Line Chart
- **Dataset:** HCF Data Values
- **X-axis:** `period_date`
- **Metric:** `AVG(CASE WHEN indicator_name = 'MR1 Coverage' THEN value_numeric END)`

#### IPV1 Coverage (%) — 12-Month Trend
- **Chart type:** Line Chart
- **Dataset:** HCF Data Values
- **X-axis:** `period_date`
- **Metric:** `AVG(CASE WHEN indicator_name = 'IPV Coverage' THEN value_numeric END)`

---

### Kenya County Map

- **Chart type:** Deck.gl Polygon or Choropleth Map (Country)
- **Dataset:** HIV Data Values (or whichever program to display)
- **Geometry key:** `county_name` — must match the `name` property in the Kenya GeoJSON
- **Metric:** Program-specific (e.g. `SUM(value_numeric)` for ART, filtered by indicator)
- **Color scheme:** Sequential (green shades for coverage, red for mortality)
- **Join for population denominator:** Use `dim_organisation_units.county_population_2019` via a virtual dataset or custom SQL

**Virtual dataset SQL (HIV prevalence on map):**
```sql
SELECT
    h.county_name,
    SUM(CASE WHEN h.indicator_group = 'HTS' THEN h.value_numeric END) AS new_diagnoses,
    MAX(o.county_population_2019) AS county_population,
    SUM(CASE WHEN h.indicator_group = 'HTS' THEN h.value_numeric END)
        * 100.0 / NULLIF(MAX(o.county_population_2019), 0) AS prevalence_proxy_pct
FROM analytics.fct_hiv_data_values h
JOIN analytics.dim_organisation_units o ON o.county_id = h.county_id
WHERE h.org_unit_level = 2
GROUP BY h.county_name
```

---

## Dashboard 2: HIV Program Dashboard

**Source table:** `fct_hiv_data_values`

**Filters active:** County, Sub County, Facility, Period

---

### National Estimates Block (top row)

> These 4 KPIs are UNAIDS national estimates, **not computed from DHIS2**. They require a separate seed:
>
> `seeds/reference/ref_hiv_national_estimates.csv`
> ```
> year,plhiv,hiv_prevalence_pct,new_infections,aids_deaths
> 2023,1400000,4.5,32000,15000
> 2024,...
> ```
>
> Create a pass-through dbt model `analytics/hiv/fct_hiv_estimates.sql` and a separate Superset dataset from it.

| KPI | Column from estimates model |
|---|---|
| People Living with HIV (Est.) | `plhiv` |
| HIV Prevalence | `hiv_prevalence_pct` |
| New HIV Infections (Est.) | `new_infections` |
| AIDS-Related Deaths (Est.) | `aids_deaths` |

All as **Big Number** charts, filter by `year` matching the selected period year.

---

### 95-95-95 Cascade

Three horizontal progress bars showing the treatment cascade. All from `fct_hiv_data_values`, `indicator_group = 'VL'` and `indicator_group = 'ART'`.

- **Chart type:** Big Number (with subtitle showing absolute count) — or use a custom horizontal bar chart

#### Bar 1: People on ART (95% target)
```sql
-- Count
SUM(CASE WHEN indicator_name = 'People on ART' AND metric_type = 'count'
    THEN value_numeric END)

-- % of PLHIV (requires estimates table join)
-- Use the estimates table for denominator
```

#### Bar 2: VL Testing Coverage (89% — "with Suppression")
```sql
SUM(CASE WHEN indicator_group = 'VL' AND metric_type = 'numerator'
    THEN value_numeric END)
/ NULLIF(SUM(CASE WHEN indicator_group = 'VL' AND metric_type = 'denominator'
    THEN value_numeric END), 0)
```

#### Bar 3: Viral Load Suppression (81% — "Virally Suppressed")

The VL suppression rate is the suppressed count (copies < 1000) over total tested:
```sql
-- Identify the suppression numerator by indicator_name in ref_hiv_data_elements.csv
-- Then:
SUM(CASE WHEN indicator_name = 'VL Suppression' AND metric_type = 'numerator'
    THEN value_numeric END)
/ NULLIF(SUM(CASE WHEN indicator_name = 'VL Suppression' AND metric_type = 'denominator'
    THEN value_numeric END), 0)
```

---

### HIV Prevalence by County (Map + Bar)

#### Choropleth Map
- **Chart type:** Deck.gl Polygon / Choropleth
- **Dataset:** Virtual dataset (see map SQL above), color bucket by prevalence proxy:
  - < 3% → light
  - 3–5% → medium
  - > 5% → dark
- **GeoJSON join key:** `county_name`

#### New Infections by County (horizontal bar alongside map)
- **Chart type:** Bar Chart (horizontal)
- **Dataset:** HIV Data Values
- **Dimension:** `county_name`
- **Metric:** `SUM(CASE WHEN indicator_group = 'HTS' THEN value_numeric END)`
- **Sort:** Descending by metric

---

### HIV Cases by Sex

- **Chart type:** Grouped Bar Chart
- **Dataset:** HIV Data Values
- **Dimension:** `sex`
- **Metric:** `SUM(CASE WHEN indicator_group = 'HTS' THEN value_numeric END)`
- **Filter:** `sex IN ('M', 'F')` (exclude 'All' rollup rows)

---

### HIV Cases by Age Group

- **Chart type:** Horizontal Bar Chart
- **Dataset:** HIV Data Values
- **Dimension:** `age_group`
- **Metric:** `SUM(CASE WHEN indicator_group = 'HTS' THEN value_numeric END)`
- **Sort order:** Ascending by age group (`<15`, `15-24`, `25-34`, `35-49`, `50+`)
- **Filter:** `indicator_group = 'HTS'`

To match the PDF age bands (`<15`, `15-24`, `25-34`, `35-49`, `50+`), use a virtual dataset with a CASE on `age_group`:
```sql
CASE
    WHEN age_group IN ('<1','1-4','5-9','10-14') THEN '<15'
    WHEN age_group IN ('15-19','20-24')          THEN '15-24'
    WHEN age_group IN ('25-34')                  THEN '25-34'
    WHEN age_group IN ('35-49')                  THEN '35-49'
    WHEN age_group = '25+'                        THEN '50+'
    ELSE age_group
END AS age_band
```

---

### PMTCT & MTCT Block

#### PMTCT Coverage (%)
- **Chart type:** Gauge
- **Dataset:** HIV Data Values
- **Metric:**
```sql
SUM(CASE WHEN indicator_group = 'PMTCT' AND metric_type = 'numerator'
    THEN value_numeric END)
/ NULLIF(SUM(CASE WHEN indicator_group = 'PMTCT' AND metric_type = 'denominator'
    THEN value_numeric END), 0)
```

#### MTCT Rate (%)
- **Chart type:** Gauge
- **Dataset:** HIV Data Values
- **Metric:** Filter to the specific MTCT indicator in `fct_hiv_data_values` (check `indicator_name` matching "MTCT" in the HIV seed), then numerator/denominator.

#### Viral Load Suppression Gap Alert
- **Chart type:** Big Number (red if gap > 5%)
- **Metric:** `1 - VL_suppression_rate` (i.e. 100% minus suppression %)

#### Rising New Infections (trend indicator)
- **Chart type:** Big Number with trend line or period-over-period comparison
- **Metric:** `SUM(CASE WHEN indicator_group = 'HTS' THEN value_numeric END)`
- Enable **Time Comparison** in Superset chart settings (compare to previous period)

---

## Dashboard 3: Communicable Diseases

**Source tables:** `fct_tb_data_values`, `fct_malaria_data_values`

---

### TB Section

#### # TB Patients Notified
- **Chart type:** Big Number
- **Metric:** `SUM(CASE WHEN indicator_name = '# TB notified' THEN value_numeric END)`

#### % TB Treatment Completed
- **Chart type:** Gauge
- **Metric:**
```sql
SUM(CASE WHEN indicator_name = '% TB treatment completed'
    AND role = 'Numerator' THEN value_numeric END)
/ NULLIF(SUM(CASE WHEN indicator_name = '% TB treatment completed'
    AND role = 'Denominator' THEN value_numeric END), 0)
```

#### # TB Deaths
- **Chart type:** Big Number
- **Metric:** `SUM(CASE WHEN indicator_name = '# TB Deaths' THEN value_numeric END)`

#### TB Notifications — 12-Month Trend
- **Chart type:** Line Chart
- **X-axis:** `period_date`
- **Metric:** `SUM(CASE WHEN indicator_name = '# TB notified' THEN value_numeric END)`

#### TB by County
- **Chart type:** Horizontal Bar or Choropleth
- **Dimension:** `county_name`
- **Metric:** `SUM(CASE WHEN indicator_name = '# TB notified' THEN value_numeric END)`

---

### Malaria Section

#### % Confirmed Cases Receiving First-Line Treatment
- **Chart type:** Gauge + Big Number
- (See Overall Snapshot malaria metric SQL above)

#### Total Confirmed Cases
- **Chart type:** Big Number with trend
- **Metric:** `SUM(CASE WHEN role = 'Numerator' THEN value_numeric END)` filtered to malaria treatment indicator

#### # ITNs Distributed
- **Chart type:** Big Number
- **Metric:** `SUM(CASE WHEN indicator_name = '# ITNs distributed' THEN value_numeric END)`

#### # Malaria Deaths in Children Under 5
- **Chart type:** Big Number
- **Metric:** `SUM(CASE WHEN indicator_name = '# Malaria Deaths in Children Under 5' THEN value_numeric END)`

#### Malaria by County (Map)
- **Chart type:** Choropleth
- **Metric:** Confirmed case count by `county_name`

---

## Dashboard 4: Maternal Care

**Source table:** `fct_hcf_data_values`

---

### ANC Block

#### % Pregnant Women with 4+ ANC Visits
- **Chart type:** Gauge
- **Metric:**
```sql
AVG(CASE WHEN indicator_name = 'ANC4 Coverage' THEN value_numeric END)
```

#### ANC 4+ Visits — Trend
- **Chart type:** Line Chart
- **X-axis:** `period_date`
- **Metric:** `SUM(CASE WHEN indicator_name = 'ANC 4+ Visits' THEN value_numeric END)`

---

### Maternal Mortality Block

#### Facility Maternal Mortality Ratio (MMR)
- **Chart type:** Big Number
- **Metric:** `AVG(CASE WHEN indicator_name = 'Facility Maternal Mortality Ratio' THEN value_numeric END)`

#### Maternal Deaths — Total
- **Chart type:** Big Number
- **Metric:**
```sql
SUM(CASE WHEN indicator_group = 'MATERNAL'
    AND indicator_name LIKE 'Maternal Deaths%'
    THEN value_numeric END)
```

#### Maternal Deaths by Age Group
- **Chart type:** Stacked Bar or Horizontal Bar
- **Dimension:** `indicator_name` (each age-group death row)
- **Metric:** `SUM(value_numeric)`
- **Filter:**
```sql
indicator_name IN (
  'Maternal Deaths 10-14 Years',
  'Maternal Deaths 15-19 Years',
  'Maternal Deaths 20-24 Years',
  'Maternal Deaths 25+ Years'
)
```

#### Live Births
- **Chart type:** Big Number
- **Metric:** `SUM(CASE WHEN indicator_name = 'Live Births' THEN value_numeric END)`

---

### Neonatal Block

#### Neonatal Death Rate (per 1,000 live births)
- **Chart type:** Big Number
- **Metric:** `AVG(CASE WHEN indicator_name = 'Neonatal Death Rate' THEN value_numeric END)`

#### Neonatal Deaths (0–28 days)
- **Chart type:** Big Number
- **Metric:** `SUM(CASE WHEN indicator_name = 'Neonatal Deaths 0-28 Days' THEN value_numeric END)`

---

### Immunization Block (within Maternal Care)

#### IPV1 & MCV1 Coverage — Trend
- **Chart type:** Multi-line Chart
- **X-axis:** `period_date`
- **Series:**
  - `AVG(CASE WHEN indicator_name = 'IPV Coverage' THEN value_numeric END)` — IPV1
  - `AVG(CASE WHEN indicator_name = 'MR1 Coverage' THEN value_numeric END)` — MCV1

#### Coverage by County (Map)
- **Chart type:** Choropleth
- **Metric:** `AVG(CASE WHEN indicator_name = 'IPV Coverage' THEN value_numeric END)`
- **Dimension:** `county_name`
- Toggle between IPV and MCV1 via a dashboard filter or separate charts

---

## Verification Queries

Run these against the analytics schema to confirm data is present before building charts:

```sql
-- HIV: ART count
SELECT period, SUM(value_numeric) AS people_on_art
FROM analytics.fct_hiv_data_values
WHERE indicator_name = 'People on ART' AND metric_type = 'count'
GROUP BY period ORDER BY period DESC LIMIT 6;

-- HIV: VL suppression rate
SELECT period,
    SUM(CASE WHEN metric_type = 'numerator' THEN value_numeric END) AS num,
    SUM(CASE WHEN metric_type = 'denominator' THEN value_numeric END) AS den,
    ROUND(
        SUM(CASE WHEN metric_type = 'numerator' THEN value_numeric END)
        / NULLIF(SUM(CASE WHEN metric_type = 'denominator' THEN value_numeric END), 0) * 100, 2
    ) AS vl_suppression_pct
FROM analytics.fct_hiv_data_values
WHERE indicator_group = 'VL'
GROUP BY period ORDER BY period DESC LIMIT 6;

-- HCF: ANC4 coverage
SELECT period, AVG(value_numeric) AS anc4_coverage_pct
FROM analytics.fct_hcf_data_values
WHERE indicator_name = 'ANC4 Coverage'
GROUP BY period ORDER BY period DESC LIMIT 6;

-- TB: notifications by county
SELECT county_name, SUM(value_numeric) AS tb_notified
FROM analytics.fct_tb_data_values
WHERE indicator_name = '# TB notified'
GROUP BY county_name ORDER BY tb_notified DESC;

-- Malaria: treatment rate
SELECT period,
    ROUND(
        SUM(CASE WHEN role = 'Numerator' THEN value_numeric END)
        / NULLIF(SUM(CASE WHEN role = 'Denominator' THEN value_numeric END), 0) * 100, 2
    ) AS treatment_rate_pct
FROM analytics.fct_malaria_data_values
WHERE indicator_name = '% confirmed malaria cases treated with AL'
GROUP BY period ORDER BY period DESC LIMIT 6;

-- Check org unit levels present in data
SELECT org_unit_level, COUNT(*) AS rows
FROM analytics.fct_hiv_data_values
GROUP BY org_unit_level ORDER BY org_unit_level;
```
