# Fastfit-gym-data-cleanup
Excel-based project to clean, standardize, and validate FastFit Gym customer signup data for email campaigns.

# FastFit Gym - Data Cleanup Project

## Project Overview
This project demonstrates cleaning and standardizing messy customer signup data exported from a chaotic event at FastFit Gym. The goal is to make the dataset ready for email campaigns and reporting.

## Dataset
The dataset `Day4_Capstone.xlsx` contains typical data issues:
- Names in inconsistent format (e.g., `doe, john` instead of `John Doe`)
- Phone numbers with mixed formats `(555)-123-4567` and `555.123.4567`
- Invalid age entries (e.g., `999`, `twenty`, `200`)
- Membership types with inconsistent capitalization and extra spaces (`Gold`, `gold`, `GOLD `)
- Duplicate entries

## Cleaning Steps
1. **Remove Duplicates**: Based on `Email` or `Phone`.
2. **Fix Name Format**: Using Flash Fill or text functions to standardize to `First Last`.
3. **Standardize Phone Numbers**: Use Find & Replace to remove parentheses, dashes, and dots.
4. **Validate Ages**: Use Data Validation to flag invalid ages (`Circle Invalid Data`).
5. **Fix Membership Names**: Use `TRIM` and `PROPER` functions to ensure consistent formatting.

## Tools Used
- Microsoft Excel
- Flash Fill & Text Functions
- Data Validation
- Find & Replace
- TRIM & PROPER functions

## Outcome
- Dataset ready for email campaigns
- Standardized phone, name, and membership columns
- Invalid ages flagged for manual review
- Duplicate signups removed

## Author
**Aishwarya Kahar**

