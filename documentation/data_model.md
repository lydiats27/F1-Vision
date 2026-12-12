# Data Model – Formula 1 Performance Analytics

## Overview

The project uses a structured data model to analyse Formula 1 driver, constructor, race, and qualifying performance across the 2014–2024 seasons.

The model consists of dimension tables and fact tables.

## Dimension Tables

### 1. Dim Season
Contains information about Formula 1 seasons.

### 2. Dim Driver
Stores driver-related information and identifiers.

### 3. Dim Constructor
Contains constructor information and identifiers.

### 4. Dim Circuit
Stores information about Formula 1 circuits.

### 5. Dim Race
Contains race-level information, including season and round identifiers.

## Fact Tables

### 6. Fact Results
Contains race-level driver and constructor performance data.

Key attributes include:
- Season
- Round
- Driver
- Constructor
- Position
- Points
- Grid position
- Laps
- Race status
- Fastest lap information

### 7. Fact Qualifying
Contains qualifying performance information.

Key attributes include:
- Season
- Round
- Driver
- Constructor
- Qualifying position
- Q1 time
- Q2 time
- Q3 time

## Data Model Design

The model separates descriptive information into dimension tables and performance records into fact tables.

This structure supports analytical comparisons across seasons, drivers, constructors, circuits, and races.

## Analytical Scope

The data model supports:
- Driver performance analysis
- Constructor performance analysis
- Race result comparisons
- Qualifying performance analysis
- Season-wise performance trends

