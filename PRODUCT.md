# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Administrators and agents of the Mwangaza Wetu cooperative. Administrators review cooperative activity and make operating decisions; agents register members and record supported savings, withdrawal, and repayment operations.

## Product Purpose

The application supports member administration and daily cooperative operations, including savings, credits, repayments, cash management, accounting, and activity reports. The reports page should help an administrator assess real activity for a selected period and decide where follow-up is needed.

## Positioning

Not established in the repository; do not make comparative product claims.

## Operating Context

Staff use the web application for day-to-day cooperative administration. Report figures are sourced from the application’s backend and selected date range/currency; the report view must not present fabricated figures as live data.

## Capabilities and Constraints

- The reports area includes a synthesis, accounting journal, cash reconciliation, savings and DAT, credit portfolio, accounting statements, and operational evaluation.
- Date range, granularity, and currency filters affect report data; date range and currency are reflected in the URL.
- Report exports and existing navigation/actions must keep their current behavior.
- Deposits represent member savings and are not cooperative revenue; preserve the reporting/accounting distinction.
- No additional product constraints are established by this record.

## Brand Commitments

The application is named Mwangaza Wetu. The existing visual contract defines a grounded, welcoming cooperative product identity and a forest/pine accent with warm amber on soft neutral surfaces.

## Evidence on Hand

- Real report API and UI: `backend/src/reports/`, `backend/src/comptabilite/`, and `frontend/src/app/(staff)/rapports/page.tsx`.
- No verified customer counts, performance claims, or testimonials are available for use in the interface.

## Product Principles

- Use backend figures as the source of truth.
- Separate member savings from cooperative income.
- Make period, currency, and report source clear when interpreting figures.
- Help staff find operational follow-up without hiding accounting detail.
