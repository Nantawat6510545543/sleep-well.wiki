# Overview

## Objective
The objective of this testing phase was to validate the functionality of critical features of the application and its API based on project requirements.

## Scope
Functional Testing of the following modules:
- API-related classes: `api_view.py`, `utils.py`
- Application classes: `app_view.py`

**Items not tested:**
- Visualization-related classes: `chart_utils.py`, `chart_cmp_utils.py`, `visualize_view.py`
- Analytics-related classes: `analytics.py`, `predict.py`
- Database-related classes: `database_settings.py`, `serializer.py`
- Setup Scripts

## Constraints
Due to inconsistent results from Analytics AI, sentiment scores were not tested for `SleepInfoAnalyticsView` and `SleepInfoAnalyticsByPersonView` in `api_view.py`; only response codes were tested.

## Test Environment
- Browser Type: Microsoft Edge
- OS Type: Windows 10
- Framework Type: Django version 5.0.4
- Tools used:
  - `unittest`
  - Django `TestCase`

## Metrics
- Number of Test Cases: 23
- Number of Test Cases Passed/Failed: Passed 23, Failed 0
- Number of defects identified: 1

---

# Test Scenarios

## Scenario 1: Retrieve Sleep Information
### Scenario Description
Test retrieving sleep entries based on various criteria.
### Preconditions
User is connected to the database.
### Steps
1. Send a GET request to `/info/sleep/` as the starting point URL.
### Expected Results
User is redirected successfully to `/info/sleep/` with sleep entries in JSON format.

## Scenario 2: Retrieve Person Information
### Scenario Description
Test endpoints for retrieving person information.
### Preconditions
User is connected to the database.
### Steps
1. Send a GET request to `/info/person/` as the starting point URL.
### Expected Results
User is redirected successfully to `/info/person/` with person entries in JSON format.

## Scenario 3: Retrieve Sleep Analytics Information
### Scenario Description
Test endpoints for performing sleep analytics.
### Preconditions
User is connected to the database.
### Steps
1. Send a GET request to `/info/sleep-analytics/` as the starting point URL.
### Expected Results
User is redirected successfully to `/info/sleep-analytics/` with sleep analytics entries in JSON format.

## Scenario 4: Validate View Functionality and Template Rendering
### Scenario Description
Ensure each view within the API functions correctly.
### Preconditions
Ensure relevant data exists according to specified preconditions.
### Test Steps
1. Access the Index View.
2. Access the Visualize List View.
3. Access the Person Info List View with ID 1.
4. Access the Person Info List View without specifying a Person ID.
5. Access the Sleep Info List View with ID 1.
6. Access the Sleep Info List View without specifying a Sleep ID.
7. Access the Sleep Visualize View with Person ID 1.
### Expected Result
- Verify responses return a status code 200 (OK).
- Confirm the correct template is rendered.
- Verify data is returned in JSON format.

## Scenario 5: Validate Environmental Analysis Functions
### Scenario Description
Verify accuracy and functionality of environmental analysis methods.
### Preconditions
Ensure relevant data is available for testing.
### Test Steps
1. Test Get Closest Station.
2. Test Get Environments.
3. Test Check Environment.
### Expected Result
- Validate returned closest station matches expected result.
- Confirm environment dictionary matches specified average values.
- Ensure environmental calculations and checks produce accurate results.

---
