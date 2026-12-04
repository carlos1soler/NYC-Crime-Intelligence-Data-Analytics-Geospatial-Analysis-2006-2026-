# NYC Crime Intelligence

## Data Documentation & Data Dictionary

**Project:** NYC Crime Intelligence — NYPD Complaint Data Analysis  
**Dataset period:** 2006–2026  
**Final dataset:** `nypd_complaints_2006_2026_powerbi_borough_final.parquet`  
**Final observations:** 10,454,574  
**Final columns:** 33  
**Status:** Data preparation and quality assurance completed

---

# 1. Project Overview

NYC Crime Intelligence is a data analytics project focused on analyzing historical NYPD complaint records from New York City.

The project consolidates historical complaint data, performs data cleaning and validation, enriches records with geographic information, and prepares a structured dataset for exploratory data analysis and visualization.

The intended analytical objectives include:

- Identifying long-term crime trends.
- Comparing crime distributions across boroughs and neighborhoods.
- Understanding temporal patterns in reported offenses.
- Examining attempted versus completed crimes.
- Identifying geographic concentrations and potential hotspots.
- Exploring patterns across offense categories and available demographic attributes.

The final dataset is designed for analytical workflows using Python, Power BI, and potentially geospatial visualization tools.

# 2. Data Sources

## 2.1 NYPD Complaint Data — Historical (2006–2025)

**Source:** NYC Open Data  
**Dataset ID:** `qgea-i56i`

Historical NYPD complaint records were acquired and consolidated into annual Parquet files.

## 2.2 NYPD Complaint Data — Current (2026)

**Source:** NYC Open Data  
**Dataset ID:** `5uac-w243`

The 2026 dataset was incorporated into the historical dataset to extend the analysis period.

## 2.3 ZIP Code Boundaries

**Source:** NYC Open Data  
**Dataset ID:** `35j5-n34v`

ZIP Code Tabulation Area (ZCTA) polygons were used for spatial assignment of ZIP Codes to complaint coordinates.

## 2.4 Neighborhood Boundaries

**Source:** NYC Department of City Planning / NYC Open Data  
**Dataset ID:** `9nt8-h7nd`

The 2020 Neighborhood Tabulation Areas (NTA) geography was used to assign neighborhood and borough information.

**Important:** NTAs are statistical geographic approximations of neighborhoods. They do not necessarily correspond exactly to every locally recognized neighborhood boundary.

# 3. Data Processing Methodology

## 3.1 Acquisition and Consolidation

The project acquired 21 annual data files covering 2006–2026.

The annual files were validated and consolidated using the common set of 35 columns. A field that existed only in the 2026 source was excluded to maintain a consistent schema.

Initial consolidated dataset:

| Metric         |     Result |
| -------------- | ---------: |
| Observations   | 10,465,760 |
| Annual files   |         21 |
| Common columns |         35 |

The original consolidated CSV was preserved.

## 3.2 Analytical Column Selection

A subset of 23 fields was selected for the analytical dataset.

The selected fields cover:

- Complaint identification and dates.
- Offense classifications.
- Geographic information.
- Suspect attributes.
- Victim attributes.
- Crime completion status.

## 3.3 Duplicate Removal

Duplicate complaint records were identified using `cmplnt_num`.

Processing:

- Original observations: 10,465,760
- Observations after deduplication: 10,464,724
- Duplicate complaint IDs removed: 1,036

The first occurrence was retained.

## 3.4 Missing Value Treatment

Records containing at least one missing value in the selected 23 analytical columns were excluded from the cleaned analytical dataset.

| Metric                       |    Records |
| ---------------------------- | ---------: |
| Before missing-value removal | 10,464,724 |
| Removed                      |      8,615 |
| Remaining                    | 10,456,109 |

This was a strict complete-case filtering decision. It should be considered when interpreting the results, because records with incomplete suspect, victim, or other attributes may have been excluded.

## 3.5 Geographic Coordinate Screening

Coordinates were screened using approximate NYC geographic bounds:

- Latitude: 40.49–40.92
- Longitude: -74.26 to -73.70

Zero coordinates and coordinates outside these bounds were excluded.

The bounds are an approximate screening envelope, not an official municipal boundary.

## 3.6 ZIP Code Assignment

Complaint coordinates were spatially joined to ZIP Code polygons.

The processing used:

- Coordinate reference system: EPSG:4326 for original coordinates.
- Projected coordinate system: EPSG:2263 for spatial distance calculations.
- Direct spatial matching using polygon containment.
- Nearest-polygon matching for unmatched records.

Nearest ZIP Code assignments were retained only when the distance was 10 meters or less.

| ZIP Code processing metric                  |    Records |
| ------------------------------------------- | ---------: |
| Direct polygon matches                      | 10,450,278 |
| Nearest matches initially assigned          |      5,803 |
| Nearest assignments retained (10 m or less) |      4,297 |
| Nearest assignments removed (over 10 m)     |      1,506 |

One additional record with an invalid ZIP Code format was removed.

## 3.7 Neighborhood and Borough Assignment

The 2020 NTA boundary dataset was used to assign neighborhood and borough information.

The process used:

1. Direct spatial matching (`within`).
2. Nearest polygon matching for unmatched points.
3. A maximum nearest distance of 10 meters.
4. Deterministic handling of equally close polygon matches.

The final NTA matching results were:

| Matching method |    Records |
| --------------- | ---------: |
| Within polygon  | 10,453,629 |
| Nearest polygon |        944 |
| Unmatched       |          1 |

The one unmatched record retained its original NYPD borough in the standardized borough field.

## 3.8 Borough Standardization

Three borough-related columns are preserved:

- `boro_nm`: Original NYPD borough.
- `borough`: Spatially assigned borough.
- `borough_final`: Standardized borough for analysis.

The rule for `borough_final` is:

**Use the spatial borough whenever available. If it is missing, use the original NYPD borough as a fallback.**

Both source columns remain in the dataset for traceability.

A comparison of the two source columns identified 21,012 disagreements among records where both values were available. These disagreements were not automatically treated as errors; the spatial assignment was selected as the project's preferred geographic reference.

# 4. Final Data Dictionary

The final dataset contains 33 columns.

## 4.1 Complaint Identification and Time

| Column         | Description                                         | Type    |
| -------------- | --------------------------------------------------- | ------- |
| `cmplnt_num`   | Unique complaint identifier                         | Numeric |
| `cmplnt_fr_dt` | Date associated with the beginning of the complaint | Date    |
| `cmplnt_fr_tm` | Time associated with the beginning of the complaint | Time    |

## 4.2 Offense Classification

| Column             | Description                                                       | Type        |
| ------------------ | ----------------------------------------------------------------- | ----------- |
| `ky_cd`            | NYPD offense classification code                                  | Numeric     |
| `ofns_desc`        | Description of the offense classification                         | Text        |
| `pd_cd`            | NYPD internal offense or classification code                      | Numeric     |
| `pd_desc`          | Description associated with the NYPD classification code          | Text        |
| `crm_atpt_cptd_cd` | Indicates whether the crime was completed or attempted            | Categorical |
| `law_cat_cd`       | Legal offense category, such as felony, misdemeanor, or violation | Categorical |

## 4.3 Original Geographic Information

| Column          | Description                                                   | Type        |
| --------------- | ------------------------------------------------------------- | ----------- |
| `addr_pct_cd`   | NYPD precinct associated with the complaint                   | Numeric     |
| `boro_nm`       | Original NYPD borough designation                             | Text        |
| `prem_typ_desc` | Description of the premises or location type                  | Categorical |
| `juris_desc`    | Description of the jurisdiction associated with the complaint | Categorical |
| `x_coord_cd`    | Original NYPD X-coordinate                                    | Numeric     |
| `y_coord_cd`    | Original NYPD Y-coordinate                                    | Numeric     |
| `latitude`      | Geographic latitude                                           | Numeric     |
| `longitude`     | Geographic longitude                                          | Numeric     |

## 4.4 Suspect Attributes

| Column           | Description                                     | Type        |
| ---------------- | ----------------------------------------------- | ----------- |
| `susp_age_group` | Suspect age-group category                      | Categorical |
| `susp_race`      | Suspect race category as recorded in the source | Categorical |
| `susp_sex`       | Suspect sex category as recorded in the source  | Categorical |

## 4.5 Victim Attributes

| Column          | Description                                    | Type        |
| --------------- | ---------------------------------------------- | ----------- |
| `vic_age_group` | Victim age-group category                      | Categorical |
| `vic_race`      | Victim race category as recorded in the source | Categorical |
| `vic_sex`       | Victim sex category as recorded in the source  | Categorical |

## 4.6 ZIP Code Enrichment

| Column                | Description                                                                      | Type        |
| --------------------- | -------------------------------------------------------------------------------- | ----------- |
| `zip_code`            | ZIP Code assigned through spatial matching                                       | Text        |
| `zip_match_type`      | Method used for ZIP Code assignment                                              | Categorical |
| `zip_distance_m`      | Distance in meters for nearest ZIP polygon assignments                           | Numeric     |
| `zip_match_ambiguous` | Indicates whether a nearest ZIP assignment had multiple equally close candidates | Boolean     |

## 4.7 Neighborhood and Borough Enrichment

| Column                    | Description                                                                                  | Type        |
| ------------------------- | -------------------------------------------------------------------------------------------- | ----------- |
| `neighborhood`            | NTA name assigned through spatial matching                                                   | Text        |
| `borough`                 | Borough associated with the assigned NTA                                                     | Text        |
| `neighborhood_match_type` | Method used for neighborhood assignment: within, nearest, or unmatched                       | Categorical |
| `nta_distance_m`          | Distance in meters for nearest NTA assignments                                               | Numeric     |
| `nta_match_ambiguous`     | Indicates whether a nearest NTA assignment had multiple equally close candidates             | Boolean     |
| `borough_final`           | Standardized borough, prioritizing spatial borough and falling back to original NYPD borough | Text        |

**Data dictionary note:** Descriptions above are based on field names and the project's processing context. For formal publication, verify detailed code definitions and categorical values against the corresponding NYPD data dictionary.

# 5. Final Dataset Quality Assurance

The final Parquet dataset was validated using batch processing.

## 5.1 Structural Validation

| Check                              |     Result |
| ---------------------------------- | ---------: |
| Total observations                 | 10,454,574 |
| Total columns                      |         33 |
| Neighborhood assigned              | 10,454,573 |
| Borough assigned (`borough_final`) | 10,454,574 |
| Missing complaint IDs              |          0 |
| Duplicate complaint IDs            |          0 |

## 5.2 Borough Distribution

| Borough       |        Records |
| ------------- | -------------: |
| Brooklyn      |      3,053,684 |
| Manhattan     |      2,520,674 |
| Bronx         |      2,272,589 |
| Queens        |      2,134,483 |
| Staten Island |        473,144 |
| **Total**     | **10,454,574** |

## 5.3 Borough Consistency

The original NYPD borough and spatial borough were compared:

| Result                  |    Records |
| ----------------------- | ---------: |
| Both values available   | 10,454,573 |
| Same borough            | 10,433,561 |
| Different borough       |     21,012 |
| Spatial borough missing |          1 |

The spatial borough was selected as the authoritative reference for `borough_final`.

## 5.4 Complaint Identifier Validation

A global uniqueness check was performed across the complete Parquet dataset using a disk-backed SQLite database.

| Metric                |     Result |
| --------------------- | ---------: |
| Total records         | 10,454,574 |
| Unique complaint IDs  | 10,454,574 |
| Missing complaint IDs |          0 |
| Duplicate occurrences |          0 |

**Result:** All complaint identifiers are present and globally unique.

# 6. Known Limitations and Analytical Considerations

1. **Complete-case filtering:** Records with any missing value among the selected 23 analytical fields were removed. This may introduce selection bias, particularly in analyses of suspect and victim characteristics.

2. **Approximate geographic screening:** Coordinate bounds were used as an initial geographic filter. They are not equivalent to an official NYC boundary.

3. **ZIP Code geography:** ZIP Code Tabulation Areas are Census statistical approximations and should not be interpreted as exact USPS delivery boundaries.

4. **Neighborhood geography:** NTAs are statistical geographic units. They do not represent every locally recognized neighborhood boundary.

5. **Nearest polygon assignments:** Nearest matches are proximity-based assignments, not direct evidence that a complaint occurred inside a particular polygon.

6. **Borough discrepancies:** There were 21,012 disagreements between the original NYPD borough and spatial borough. The project prioritizes spatial assignments, but these records may warrant further investigation.

7. **One unmatched neighborhood:** One complaint remains without an assigned NTA neighborhood or spatial borough. Its original borough is retained in `borough_final`.

8. **Reporting versus occurrence:** Complaint data should not automatically be interpreted as a complete measure of all crime occurring in New York City. It reflects recorded complaint information and its associated reporting and classification processes.

9. **Demographic interpretation:** Suspect and victim attributes should be interpreted carefully. Missingness, reporting practices, classification conventions, and other factors can affect observed patterns. Descriptive associations do not establish causation.

10. **2026 coverage:** The 2026 dataset may represent an incomplete calendar year. Comparisons with completed years should account for differences in observation periods.

# 7. Recommended Analytical Workflow

The next stage of the project should follow a structured exploratory data analysis process.

| Phase                    | Analytical objective                                      |
| ------------------------ | --------------------------------------------------------- |
| 1. Temporal analysis     | Trends by year, month, weekday, and hour                  |
| 2. Geographic analysis   | Crime distribution by borough, ZIP Code, and neighborhood |
| 3. Offense analysis      | Most common offenses and legal categories                 |
| 4. Completion analysis   | Attempted versus completed offenses                       |
| 5. Demographic analysis  | Victim and suspect attributes, with appropriate caveats   |
| 6. Spatial analysis      | Geographic concentrations and hotspot exploration         |
| 7. Dashboard development | Interactive Power BI reporting                            |

# 8. Final Output and Project Structure

The final enriched analytical dataset is stored in Parquet format:

`data/processed/nypd_complaints_2006_2026_powerbi_borough_final.parquet`

Parquet was selected because it provides columnar storage and compression, making it suitable for analytical workloads.

Suggested documentation files:

- `README.md` — Project overview and instructions.
- `docs/data_dictionary.md` — Field definitions.
- `docs/methodology.md` — Acquisition, cleaning, and spatial enrichment methodology.
- `docs/quality_assurance.md` — Validation results and known limitations.

---

**Project milestone:** Data acquisition, consolidation, cleaning, geospatial enrichment, borough standardization, and major structural quality checks have been completed.

**Next milestone:** Exploratory data analysis and development of the NYC Crime Intelligence analytical dashboard.
