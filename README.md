# The Rural Care Gap: A Supply-Side Problem

**How Specialist Shortages, Not Socioeconomic Barriers, Drive Longer Follow-Up Times for Rural Patients**

ASA DataFest 2026 – Team 1: Ana Hogiu, Paige Li, Sakshi Suman, Vivek Manoj

## Overview

This analysis examines patient journeys through the Stormont Vail Health (SVH) system, focusing on how geographic rurality shapes care experiences. External ZIP-to-FIPS crosswalk data was joined to USDA 2023 Rural-Urban Continuum Codes to classify patient and provider locations into Metro, Nonmetro, and Rural categories.

SVH’s service area covers 19 counties in Northeast Kansas, mostly rural, while care is centralized around Topeka. The dataset spans ~200,000 encounters, 1,384 providers, 382 office addresses, and 79 cities.

## Data Sources and Rurality Assignment

- Patient ZIP codes were mapped to county-level FIPS codes using Pilafas (2024) ZIP-to-FIPS data.
- Rurality ratings were assigned using USDA ERS 2023 Rural-Urban Continuum Codes.
- Every patient and provider location was classified as Metro, Nonmetro, or Rural.

## Key Analytical Focus

- A patient journey is defined as a sequence of encounters linked by a common diagnosis.
- Follow-up time is the gap between consecutive encounters within that journey.
- The core finding is the **Follow-Up Gap**: rural patients face nearly double the median follow-up wait compared to metro patients.

## Main Findings

### Follow-Up Gap by Rurality

- Metro: median 15.0 days, mean 28.9 days, sample 12,897
- Nonmetro: median 18.0 days, mean 34.7 days, sample 94
- Rural: median 28.0 days, mean 41.2 days, sample 435

### Journey Duration Paradox

- Overall journey duration is shorter for rural patients despite longer follow-up gaps.
- Rural diagnoses are heavily weighted toward less-specialized care handled by family medicine and internal medicine.
- Metro centers see more complex specialty conditions (malignant neoplasms, cardiovascular disease, endocrine disorders), which require longer, multi-visit journeys.
- The critical insight: the problem is not journey length, but that each gap between visits is much longer for rural patients.

### Socioeconomic and Demand-Side Factors

SVH’s Social Determinants of Health survey shows comparable conditions across all rurality groups:

- Transportation barrier: Metro 3.9%, Nonmetro 3.2%, Rural 3.0%
- Financial hardship: Metro 10.7%, Nonmetro 10.0%, Rural 10.9%
- Food insecurity: Metro 8.3%, Nonmetro 7.5%, Rural 7.7%
- Experienced homelessness: Metro 2.2%, Nonmetro 1.5%, Rural 1.6%

Age distribution and MyChart activation rates are also similar across groups, indicating the gap is not driven by demand-side patient differences.

### Specialist Shortage and Supply Gap

- Metro areas offer 10+ specialties, including Orthopedics, Hematology/Oncology, Endocrinology, and Cardiology.
- Rural areas have only 4 specialties: Internal Medicine, Family Medicine, Pediatrics, and OB/GYN.
- Nonmetro areas have just 3 specialties totaling 93 providers.
- There are zero cardiologists, oncologists, or endocrinologists practicing in rural or nonmetro areas.
- Patients requiring specialist care are forced to travel to metro Topeka, creating structural delays.

### Patient-Provider Flow

- Rural patients: 69.5% of encounters are with metro providers, only 28.2% with rural providers.
- Nonmetro patients: 29.9% see metro providers, 67.7% see rural providers.
- Metro patients: 96.1% stay local with metro providers.

Follow-up gaps are shortest when patients see providers matching their rurality:

- Metro patient → Metro provider: 30 days
- Metro patient → Rural provider: 49 days
- Nonmetro patient → Metro provider: 37 days
- Nonmetro patient → Rural provider: 28 days
- Rural patient → Metro provider: 43 days
- Rural patient → Rural provider: 34 days

Only 3% of rural-provider encounters involve same-county patients versus 53% for metro, confirming the system is centralized in metro Topeka.

## Conclusions & Recommendations

- The rural care gap is primarily supply-side: specialist shortages in rural and nonmetro regions cause care delays.
- Socioeconomic conditions, age distribution, and app usage are similar across rurality groups.
- Rural journeys are shorter overall, but follow-up gaps are disproportionately longer.

Recommended actions:

- Expand telehealth and specialist outreach clinics in rural corridors.
- Prioritize recruitment for cardiology, oncology, and endocrinology in rural/nonmetro regions.
- Use MyChart for improved cross-county care coordination.

## Repo Contents

Included in this repository:

- Jupyter notebooks containing the analysis
- Summary documentation and findings

Not included in this repository:

- Raw dataset CSV files are excluded to keep the repo lightweight and shareable. See `.gitignore`.

## Images

Add presentation images to an `images/` folder and reference them in this README if available.

## References

- Economic Research Service, U.S. Department of Agriculture. (2024). Rural-urban continuum codes. https://www.ers.usda.gov/data-products/rural-urban-continuum-codes
- Pilafas, J. (2024). ZIP to FIPS [Data set]. Kaggle. https://www.kaggle.com/datasets/jonathanpilafas/zip-to-fips
