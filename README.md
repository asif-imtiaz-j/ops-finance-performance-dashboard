# Ops/Finance Performance Dashboard

## Problem
Leaders need a single view of budget vs actuals, variance drivers, and operational KPIs with daily refresh and governed definitions.

## Data
Source: sample finance/ops CSVs (budget, actuals, GL, cost centers), optional HR headcount; stored in /data.
Storage/Model: star schema (FactFinancials, DimDate, DimDept) with a Power BI semantic model and RLS by department.

## Method
ETL in Python/SQL; model in Power BI (DAX: YTD, variance, rolling-12). Data-quality checks (schema/null/dup).

## Results (draft)
Baseline dashboard with exec summary, variance drill, and KPI tiles.
Targets: cut month-end prep 40% and reduce clarifications 30%.

## Run Steps (stub)
1) Create virtual env; install requirements.txt
2) Run /etl/prepare_data.py to build /data/processed
3) Open PBIX and refresh
