# Taral Sharma Claims Automation

## Project Overview

Automation of the medical claims submission workflow for Taral Sharma's practice.

The application aims to automate the process from report extraction and Excel processing to superbill data extraction and claim creation in Office Ally.

## Technology Stack

- Python
- Playwright
- Pandas
- OpenPyXL
- PostgreSQL (planned)
- Claude Code for development assistance

## Application Workflow

1. Retrieve appointment and chart notes reports.
2. Process Excel reports and compare against master data.
3. Identify encounters that have not yet been processed.
4. Retrieve corresponding superbills from Practice Fusion.
5. Extract and validate billing information.
6. Populate claim information in Office Ally.
7. Review and approve claims.
8. Submit claims and verify submission status.

## Development Principles

- Modular architecture
- Secure handling of Protected Health Information (PHI)
- Duplicate claim prevention
- Human approval before submission
- Audit logging
- Reliable error handling

## Project Status

Initial repository setup.