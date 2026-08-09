# Global Energy Consumption & Emission Analysis

## Overview
This project analyzes worldwide energy production, consumption, emissions, GDP, and population data using SQL to uncover inter-relationships between these metrics across countries and years. The goal is to understand how economic growth and energy usage drive global emissions, and to surface data-driven insights that could support sustainable energy planning.

## Objective
To analyze worldwide energy production, consumption, emissions, GDP, and population using SQL and identify their inter-relationships across countries and years.

## Purpose
- Understand how economic growth and energy usage impact global emissions.
- Discover countries contributing most to total emissions.
- Measure energy efficiency and per-capita consumption trends.
- Support sustainable energy planning through data-driven insights.

## Database Design
A relational schema was built linking five core tables — **consumption**, **production**, **emission**, **gdp**, and **population** — connected through a central **country** reference table (Country, CID).

## Key Analysis Questions

**General & Comparative Analysis**
- Top 5 countries by GDP in the most recent year
- Total emissions per country for the most recent year
- Which energy types contribute most to emissions across all countries
- Energy production vs. consumption by country and year

**Trend Analysis Over Time**
- Year-over-year change in global emissions
- GDP trend for each country over the given years
- Impact of population growth on total emissions per country

**Ratio & Per Capita Analysis**
- Emission-to-GDP ratio for each country by year
- Energy consumption per capita for each country
- Countries with the highest energy consumption relative to GDP

**Global Comparison**
- Global share (%) of emissions by country

## Expected Outcomes
- Comparative view of energy vs. GDP for each country
- Detection of patterns and correlations in global datasets
- Foundational insights for policy-level energy recommendations

## Tech Stack
SQL, MySQL
