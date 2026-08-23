# Physics Assessment Database & Student Dashboard Tool

An early-stage assessment data tool designed to reduce the amount of manual work teachers spend turning raw assessment results into useful student-level insights.

> **Status:** Work in progress. The current version builds the assessment-data transformation pipeline in Power Query, with automated student dashboards and further analysis features under development.

> **Data Disclaimer:** All student and assessment data included in this repository is synthetic test data generated using ChatGPT. It does not contain real student information, real assessment results, or personally identifiable data. The sample data is included solely to demonstrate and test the functionality of the assessment analysis workflow.

The long-term aim is simple: **teachers should be able to enter assessment data once and automatically generate clear, up-to-date dashboards showing how individual students are performing across topics and assessments.**

## The Problem

Schools collect large amounts of assessment data, but extracting useful information from it can be surprisingly time-consuming.

Teachers may need to:

* combine results from multiple assessments
* calculate percentages and grades
* identify strengths and weaknesses by topic
* compare performance across assessments
* prepare information for parents' evenings
* review progress before reports or intervention meetings
* manually create spreadsheets or charts for individual students

A lot of this work is repetitive and can involve copying, filtering, rearranging and recalculating the same data.

This project is intended to automate as much of that process as possible.

## How It Works

The tool currently uses **Excel and Power Query**.

### 1. Assessment data is entered into a main spreadsheet

Teachers maintain a central assessment dataset containing student results.

This acts as the main source of truth rather than requiring separate spreadsheets for different analyses.

<img width="512" height="352" alt="image" src="https://github.com/user-attachments/assets/5c02a62b-c4e3-40f5-a91c-490c98922555" />

### 2. Power Query transforms the raw data

Power Query imports and restructures the assessment data into a format suitable for analysis.

This creates a clean intermediate table without requiring the teacher to manually copy, rearrange or repeatedly manipulate the original assessment data.

<img width="584" height="317" alt="image" src="https://github.com/user-attachments/assets/862f135f-f962-4138-8960-caae8ecab0ab" />

### 3. Pivot tables can be generated from the transformed data

The transformed dataset can then be used to create PivotTables that summarise student performance.

These can form the basis of individual student dashboards showing performance across assessments and topics.

<img width="512" height="250" alt="image" src="https://github.com/user-attachments/assets/99e49a47-20e9-4403-a257-9f8cfaf445db" />

The intended workflow is therefore:

**Enter assessment data → Power Query transforms data → PivotTables update → student dashboards update**

The goal is for most of the processing to happen automatically after the original assessment data has been entered.

## Example Use Cases

### Student Progress Reviews

A teacher can select an individual student and quickly see how their performance has changed across multiple assessments.

Instead of searching through several spreadsheets, the information can be brought together in one place.

### Identifying Topic Strengths and Weaknesses

Assessment questions can be linked to topics, allowing performance to be analysed by area of the Physics curriculum.

For example, a dashboard could show that a student is performing strongly in:

* Mechanics
* Electricity

but is struggling with:

* Waves
* Particle Physics

This gives teachers much more useful information than simply knowing a student's overall percentage.

### Parents' Evenings

Rather than manually reviewing a student's assessment history before each appointment, teachers could use the dashboard to quickly identify:

* current attainment
* recent progress
* strongest topics
* weakest topics
* assessments where performance was unusually high or low

This could significantly reduce preparation time for parents' evenings.

### Intervention and Support

Departments can use the data to identify students who may need additional support.

For example:

* students whose performance is declining
* students consistently underperforming in a particular topic
* students whose assessment performance differs significantly from their expected level
* students who may benefit from targeted revision or intervention

### Report Writing

The dashboard can provide a quick evidence base when writing student reports.

Instead of relying on memory or manually checking several assessments, teachers can see a student's overall performance and topic-level trends in one place.

### Revision Planning

Topic-level data can be used to identify which areas students should prioritise when revising.

This could eventually allow the system to generate more personalised revision recommendations based on assessment performance.

### Department-Level Analysis

Although the initial focus is individual student dashboards, the same underlying database could also support department-level analysis.

For example:

* average performance by topic
* comparison between classes
* common misconceptions
* questions with unusually low success rates
* performance trends across different cohorts
* identification of curriculum areas that may need reteaching

## Why Power Query?

Power Query allows the original assessment spreadsheet to remain relatively simple while the transformations required for analysis happen automatically in the background.

This has several advantages:

* reduces repetitive spreadsheet work
* keeps the original data separate from the analysis layer
* makes the process repeatable
* allows new assessment data to be incorporated by refreshing the query
* reduces the risk of errors caused by repeated copying and manual manipulation

## Current Status

This project is currently in the **early stages of development**.

The current focus is on building a reliable data structure and transformation pipeline that can take raw assessment data and convert it into a format suitable for PivotTables and student dashboards.

The emphasis at this stage is not on creating a polished application, but on proving that the underlying workflow can substantially reduce the administrative workload associated with assessment analysis.

## Future Development

Potential future improvements include:

* fully automated individual student dashboards
* question-level analysis
* topic-level performance tracking
* automatic grade calculations
* comparison with target or predicted grades
* class and cohort dashboards
* automated identification of areas for intervention
* personalised revision recommendations
* improved visualisations
* easier importing of assessment data
* support for assessments from different year groups
* a more user-friendly interface requiring minimal spreadsheet knowledge

## Project Goal

The ultimate aim is to create a system where teachers spend their time **interpreting assessment information and helping students**, rather than repeatedly manipulating spreadsheets.

A teacher should ideally be able to:

**enter the assessment results, refresh the data, and immediately see the information they need.**

