# BIS Employment Dashboard

Interactive dashboard mapping Bureau of Industry and Security (BIS) employees to organizational offices, comparing December 2024 and December 2025 staffing levels.

## Methodology

BIS office-level staffing is estimated by mapping OPM occupational series codes to BIS offices using:
- **696 historical USAJobs postings** (2017-present) as calibration data for office assignment
- **Congressional budget submissions** for ground-truth office size constraints
- **Direct assignment** for unambiguous series (e.g., 1811 Criminal Investigators → Office of Export Enforcement)
- **Proportional allocation** for shared series using USAJobs hiring ratios

See the methodology section in the dashboard for full details and limitations.

## Data Sources

- OPM FedScope employment snapshots (December 2024 and December 2025)
- USAJobs Historical Job Opportunity Announcements API
- BIS FY2025 and FY2026 Congressional Budget Submissions

## View the Dashboard

Visit the live dashboard at: https://iaps-ai.github.io/bis-employment-dashboard/
