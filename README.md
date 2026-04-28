# The Rural Care Gap: A Supply-Side Problem

**How Specialist Shortages, Not Socioeconomic Barriers, Drive Longer Follow-Up Times for Rural Patients**

ASA DataFest 2026 – Team 1: Ana Hogiu, Paige Li, Sakshi Suman, Vivek Manoj

## Project Summary

This repository contains the analysis of Stormont Vail Health (SVH) patient journeys and how rurality influences care access. The work shows that rural patients experience significantly longer follow-up gaps despite having shorter overall journey durations, and that this gap is driven by a lack of specialists rather than patient-level socioeconomic differences.

## Data and Rurality Assignment

- Patient ZIP codes were mapped to county-level FIPS codes using Pilafas (2024) ZIP-to-FIPS crosswalk data.
- Patient and provider locations were classified using USDA ERS 2023 Rural-Urban Continuum Codes.
- Rurality categories are defined as Metro, Nonmetro, and Rural.
- The analysis spans ~200,000 encounters, 1,384 providers, 382 office addresses, and 79 cities in Northeast Kansas.

## Analytical Framework

- A **patient journey** is a sequence of encounters linked by a common diagnosis.
- **Follow-up time** is the gap between consecutive encounters within the same journey.
- The key finding is the **Follow-Up Gap**: rural patients wait nearly twice as long between visits compared to metro patients.
- The analysis also compares journey duration, diagnosis mix, provider specialty availability, and patient-provider rurality alignment.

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

## Key Findings

### Follow-Up Gap by Rurality

- Metro: median 15.0 days, mean 28.9 days, sample 12,897
- Nonmetro: median 18.0 days, mean 34.7 days, sample 94
- Rural: median 28.0 days, mean 41.2 days, sample 435

### Journey Duration Paradox

- Rural journeys are shorter overall even though follow-up gaps are longer.
- Rural diagnoses skew toward less-specialized care, while metro centers manage more complex specialty conditions.
- The problem is not journey length; it is that the gaps between visits are stretched for rural patients.

### Demand-Side Evidence

- Transportation barrier: Metro 3.9%, Nonmetro 3.2%, Rural 3.0%
- Financial hardship: Metro 10.7%, Nonmetro 10.0%, Rural 10.9%
- Food insecurity: Metro 8.3%, Nonmetro 7.5%, Rural 7.7%
- Experienced homelessness: Metro 2.2%, Nonmetro 1.5%, Rural 1.6%

Age distribution and MyChart app activation rates are also similar across groups, indicating patient-level factors do not explain the gap.

### Supply-Side Gap: Specialist Availability

- Metro areas offer 10+ specialties, including Orthopedics, Hematology/Oncology, Endocrinology, and Cardiology.
- Rural areas have only 4 specialties: Internal Medicine, Family Medicine, Pediatrics, and OB/GYN.
- Nonmetro areas have just 3 specialties totaling 93 providers.
- Zero cardiologists, oncologists, or endocrinologists practice in rural or nonmetro areas.
- Specialist shortages force patients to travel to metro Topeka, creating structural delays.

### Patient-Provider Flow

- Rural patients: 69.5% of encounters occur with metro providers and only 28.2% with rural providers.
- Nonmetro patients: 29.9% travel to metro providers while 67.7% see rural providers.
- Metro patients: 96.1% receive care locally.

Follow-up gaps are shortest when patient and provider rurality align:

- Metro patient → Metro provider: 30 days
- Metro patient → Rural provider: 49 days
- Nonmetro patient → Metro provider: 37 days
- Nonmetro patient → Rural provider: 28 days
- Rural patient → Metro provider: 43 days
- Rural patient → Rural provider: 34 days

Only 3% of rural-provider encounters involve same-county patients, versus 53% for metro.

## Recommendations

- Expand telehealth and specialist outreach clinics in rural corridors.
- Prioritize recruitment for cardiology, oncology, and endocrinology in rural and nonmetro regions.
- Leverage MyChart for cross-county care coordination and faster patient follow-up.

## Repository Structure

### Included

- Jupyter notebooks with analysis
- `README.md` summary and findings
- Presentation images in `images/`

### Excluded

- Raw dataset CSV files are intentionally excluded to keep the repository lightweight and shareable. See `.gitignore`.

### Image Assets

The following images are included in the `images/` folder:

- `images/1.png` — summary of rural care gap findings and supply-side analysis
- `images/2.png` — visualization of specialist distribution and patient flow
- `images/3.png` — key recommendations and follow-up gap insights

### Visual Preview

![Presentation slide 1](./images/1.png)

![Presentation slide 2](./images/2.png)

![Presentation slide 3](./images/3.png)

## References

- Economic Research Service, U.S. Department of Agriculture. (2024). Rural-urban continuum codes. https://www.ers.usda.gov/data-products/rural-urban-continuum-codes
- Pilafas, J. (2024). ZIP to FIPS [Data set]. Kaggle. https://www.kaggle.com/datasets/jonathanpilafas/zip-to-fips
