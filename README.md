# Recruitment Funnel Dashboard (Excel)

An Excel-based recruitment analytics dashboard — built on the same 40-candidate dataset as the companion [SQL project](https://github.com/srishtimehrotra12-crypto/recruitment-sql-analytics) — demonstrating lookup formulas, conditional aggregation, and a live chart-driven dashboard.

## What's inside

- **Raw Data** — 40 candidates with role, source, status, and days to fill. Department and Hiring Manager columns are populated live via `IFERROR(VLOOKUP(...))`, pulling from the Role Lookup table and gracefully handling any unmapped roles.
- **Role Lookup** — role → department → hiring manager mapping table.
- **Summary Metrics** — key recruitment metrics computed with `COUNTIF`, `COUNTIFS`, `SUMIFS`, and `AVERAGEIF`: total hires, overall conversion rate, average time-to-fill, source-specific performance, and department-level totals.
- **Dashboard** — a live bar chart of hires by sourcing channel, built directly off formula-driven summary data (not static numbers), so it updates automatically if the raw data changes.

## Skills demonstrated

`VLOOKUP` · `IFERROR` · `COUNTIF` / `COUNTIFS` · `SUMIFS` · `AVERAGEIF` · Pivot-style summary tables · Chart-building from live formulas

## Why this project

This mirrors the same recruitment funnel analysis as the SQL project, deliberately — the goal is to show the same analytical thinking (source performance, time-to-fill, conversion) executed in the tool most TA/HR teams actually use day to day, not just in a database.

## About

Built by Srishti Mehrotra — Talent Acquisition Specialist exploring AI-augmented recruiting and people analytics. [LinkedIn](https://linkedin.com/in/srishtimehrotra)
