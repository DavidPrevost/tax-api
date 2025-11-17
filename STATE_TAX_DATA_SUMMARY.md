# State Income Tax Data Summary (2020-2025)

## Overview

This document provides a comprehensive summary of state income tax rate information compiled for all 50 US states plus Washington DC for tax years 2020 through 2025.

## File Location

**Primary Data File:** `/home/user/tax-api/data/state_tax_rates.json`

- **Size:** 371KB (21,410 lines)
- **Format:** JSON
- **States Covered:** All 50 US states + Washington DC (51 total)
- **Years Covered:** 2020, 2021, 2022, 2023, 2024, 2025

## Data Structure

```json
{
  "STATE_CODE": {
    "YEAR": {
      "note": "Optional descriptive note about tax structure",
      "single": [
        {"bracket": 0, "rate": 0.10},
        {"bracket": 10000, "rate": 0.12}
      ],
      "married_joint": [...],
      "head_of_household": [...],
      "married_separate": [...]
    }
  }
}
```

## Tax Structure Types

### 1. No Income Tax States (9 states in 2025)

**States:** Alaska (AK), Florida (FL), Nevada (NV), New Hampshire (NH), South Dakota (SD), Tennessee (TN), Texas (TX), Washington (WA), Wyoming (WY)

**Key Changes:**
- **New Hampshire:** Repealed interest and dividends tax effective January 1, 2025 (previously taxed only interest/dividends at 5%)
- **Tennessee:** Ended interest and dividends tax ("Hall tax") effective January 1, 2021

**Data Format Example:**
```json
{
  "note": "TX has no state income tax",
  "single": [{"bracket": 0, "rate": 0.0}],
  "married_joint": [{"bracket": 0, "rate": 0.0}],
  "head_of_household": [{"bracket": 0, "rate": 0.0}],
  "married_separate": [{"bracket": 0, "rate": 0.0}]
}
```

### 2. Flat Tax Rate States (varies by year)

**2024 Flat Tax States:**
- Colorado (CO) - 4.4%
- Illinois (IL) - 4.95%
- Indiana (IN) - 3.05% (reduced to 3.0% in 2025)
- Kentucky (KY) - 4.4%
- Massachusetts (MA) - 5.0%
- Michigan (MI) - 4.05%
- Mississippi (MS) - 4.95% (reduced to 4.4% in 2025)
- North Carolina (NC) - 4.5% (reduced to 4.25% in 2025)
- Pennsylvania (PA) - 3.07%
- Utah (UT) - various rates

**New Flat Tax States in 2025:**
- **Iowa (IA):** Consolidated from progressive brackets to flat 3.8%
- **Louisiana (LA):** Reduced to flat 3.0%

**Data Format Example:**
```json
{
  "note": "CO has a flat tax rate of 4.4%",
  "single": [{"bracket": 0, "rate": 0.044}],
  "married_joint": [{"bracket": 0, "rate": 0.044}],
  "head_of_household": [{"bracket": 0, "rate": 0.044}],
  "married_separate": [{"bracket": 0, "rate": 0.044}]
}
```

### 3. Progressive Tax Rate States

**Examples:** California, New York, New Jersey, Hawaii, Oregon, Minnesota, and many others

**Most Complex:** California has 10 tax brackets (1% to 13.3%)

**Data Format Example (California 2024):**
```json
{
  "single": [
    {"bracket": 0, "rate": 0.01},
    {"bracket": 10412, "rate": 0.02},
    {"bracket": 24684, "rate": 0.04},
    {"bracket": 38959, "rate": 0.06},
    {"bracket": 54081, "rate": 0.08},
    {"bracket": 68350, "rate": 0.093},
    {"bracket": 349137, "rate": 0.103},
    {"bracket": 418961, "rate": 0.113},
    {"bracket": 698271, "rate": 0.123},
    {"bracket": 1000000, "rate": 0.133}
  ]
}
```

## 2025 Tax Changes

### Rate Reductions (9 states)

1. **Indiana:** 3.05% → 3.0% (flat rate)
2. **Iowa:** Progressive (top 5.7%) → 3.8% flat rate
3. **Louisiana:** 4.25% → 3.0% flat rate
4. **Mississippi:** 4.95% → 4.4% flat rate
5. **Missouri:** 4.8% top rate → 4.7% top rate
6. **Nebraska:** 6.84% top rate → 5.2% top rate
7. **New Mexico:** Multiple bracket restructuring (lowest rate 1.7% → 1.5%)
8. **North Carolina:** 4.5% → 4.25% flat rate
9. **West Virginia:** 5.12% top rate → 4.82% top rate

### Tax Eliminations

- **New Hampshire:** Completely repealed interest and dividends tax (now 0% on all income)

### Inflation Adjustments

Most states with progressive tax brackets apply inflation adjustments annually. For 2025, brackets were adjusted approximately 2.8% based on inflation where applicable.

## Data Sources

### Primary Source
**hermantran/taxgraphs GitHub Repository**
- URL: https://github.com/hermantran/taxgraphs
- Years: 2020-2024
- Coverage: All 50 states + DC
- Format: JSON files per state per year

### Verification Sources
1. **Tax Foundation**
   - State Individual Income Tax Rates and Brackets (annual publications)
   - State Tax Changes reports

2. **Federation of Tax Administrators**
   - State tax rate tables and charts

3. **State Revenue Departments**
   - Official state tax forms and rate schedules

### 2025 Data Sources
- Tax Foundation "2025 State Tax Changes Taking Effect January 1st"
- Accounting Today "2025 State Income Tax Rate Changes"
- Kiplinger "State Tax Changes for 2025"
- Official state revenue department announcements

## Filing Status Notes

### Filing Status Availability

Most states in the dataset provide separate brackets for:
- **Single**
- **Married Filing Jointly**

Some states have identical brackets for all filing statuses (flat tax states, no tax states).

For states where head_of_household and married_separate specific data was not available, the data defaults to single filer brackets.

### State-Specific Variations

- Some states (like California, New York) provide separate brackets for married filing jointly (typically double the single filer thresholds)
- Some states (like Delaware, Ohio) use the same brackets regardless of filing status
- A few states have unique structures that don't align with federal filing statuses

## Important Notes

### California
- Has an additional 1% Mental Health Services Tax on income over $1,000,000
- Total top rate: 13.3% (highest in the nation)
- Brackets are indexed for inflation annually

### New York
- Has supplemental tax for AGI over certain thresholds
- Multiple bracket restructuring over the years
- Top rate reaches 10.9% for income over $25 million

### Massachusetts
- Has an additional 4% tax on income over $1 million (effective 2023)
- Base flat rate of 5%

### Special Cases
- **New Hampshire (2020-2024):** Only taxed interest and dividends at 4-5%
- **Tennessee (2020):** Only taxed interest and dividends at 1%
- **Washington:** Has a 7% capital gains tax on gains over $270,000 (not included in this dataset as it's not a traditional income tax)

## Data Quality and Limitations

### Strengths
- Comprehensive coverage of all 51 jurisdictions
- 6 years of historical and current data
- Sourced from authoritative tax research organizations
- Includes all major tax structure changes

### Limitations
- Head of household and married separate brackets may default to single filer brackets for some states
- Does not include local income taxes (e.g., NYC, Philadelphia city taxes)
- Does not include:
  - Standard deductions
  - Personal exemptions
  - Tax credits
  - AMT calculations
  - Special surtaxes (except where noted)
- 2025 data includes estimated inflation adjustments (~2.8%) for states without published final brackets

### Accuracy Notes
- All rate changes for 2025 are based on enacted legislation as of late 2024
- Bracket thresholds for 2025 may be subject to final inflation adjustments by state revenue departments
- Users should verify critical calculations with official state sources

## Usage Recommendations

### For Tax Calculations
- Use this data as a starting point for marginal tax calculations
- Always verify with official state sources for final tax preparation
- Consider state-specific deductions and credits not included in this dataset

### For Research and Analysis
- This dataset is suitable for:
  - Comparative state tax analysis
  - Tax migration studies
  - Historical tax policy research
  - State tax burden comparisons

### API Integration
This data structure is designed to integrate with the Tax Rate API endpoints:
- `/api/state/{state_code}/{year}/{filing_status}`
- `/api/calculate/state?state={code}&income={amount}&year={year}&filing_status={status}`

## Statistics Summary

| Metric | Value |
|--------|-------|
| Total Jurisdictions | 51 (50 states + DC) |
| Years Covered | 6 (2020-2025) |
| Total State-Year Combinations | 306 |
| States with No Income Tax (2025) | 9 |
| States with Flat Tax (2025) | ~13 |
| States with Progressive Tax (2025) | ~29 |
| Most Tax Brackets (Single State) | 10 (California) |
| Highest Top Rate | 13.3% (California) |
| States Reducing Rates in 2025 | 9 |

## Maintenance and Updates

### Update Frequency
- Annual updates recommended (January each year for new tax year)
- Monitor state legislative changes mid-year

### Sources to Monitor
1. Tax Foundation state tax publications
2. State revenue department rate announcements
3. Federation of Tax Administrators updates
4. Major tax policy research organizations

### Future Enhancements
- Add standard deduction amounts
- Add personal exemption amounts
- Include major state tax credits
- Add local income tax rates (where applicable)
- Include AMT rates and exemptions

## Contact and Attribution

**Data Compilation Date:** November 2025

**Primary Data Sources:**
- hermantran/taxgraphs repository (2020-2024)
- Tax Foundation publications (2025 updates)
- State revenue departments (verification)

**Compiled for:** Tax Rate API Project

---

*This data is provided for informational purposes. Always consult official state tax authorities and qualified tax professionals for tax preparation and planning.*
