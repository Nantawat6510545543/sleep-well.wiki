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
Test the functionality to retrieve sleep entries based on various criteria.

### Preconditions
User is connected to the database.

### Steps
1. Send a GET request to `/info/sleep/` as the starting point URL.

### Expected Results
- User is redirected successfully to `/info/sleep/`.
- Sleep entries are returned in JSON format.

---

## Scenario 2: Retrieve Person Information

### Scenario Description
Test endpoints for retrieving information about persons.

### Preconditions
User is connected to the database.

### Steps
1. Send a GET request to `/info/person/` as the starting point URL.

### Expected Results
- User is redirected successfully to `/info/person/`.
- Person entries are returned in JSON format.

---

## Scenario 3: Retrieve Sleep Analytics Information

### Scenario Description
Test endpoints for performing sleep analytics.

### Preconditions
User is connected to the database.

### Steps
1. Send a GET request to `/info/sleep-analytics/` as the starting point URL.

### Expected Results
- User is redirected successfully to `/info/sleep-analytics/`.
- Sleep analytics entries are returned in JSON format.

---

## Scenario 4: Validate View Functionality and Template Rendering

### Scenario Description
Ensure each view within the API functions as intended, handling specific and general cases appropriately.

### Preconditions
Ensure relevant data exists according to specified preconditions (e.g., a person with ID 1, a sleep record with ID 1).

### Test Steps
1. Access the Index View.
2. Access the Visualize List View.
3. Access the Person Info List View with ID 1.
4. Access the Person Info List View without specifying a Person ID.
5. Access the Sleep Info List View with ID 1.
6. Access the Sleep Info List View without specifying a Sleep ID.
7. Access the Sleep Visualize View with Person ID 1.

### Expected Results
- Verify that accessing the view returns a response with status code 200 (OK).
- Confirm that the correct template is rendered.
- Verify that the correct data is returned in JSON format.

---

## Scenario 5: Validate Environmental Analysis Functions

### Scenario Description
Verify the accuracy and functionality of environmental analysis methods that calculate closest weather stations, average environmental conditions, and environment checks for sleep scenarios.

### Preconditions
Ensure relevant sleep, weather, and noise data is available for testing.
Confirm the existence of methods (`get_closest_station`, `get_environments`, `check_environment`) within the testing framework.

### Test Steps
1. Test Get Closest Station.
2. Test Get Environments.
3. Test Check Environment.

### Expected Results
- Validate that the returned closest station matches the expected result specified in the test cases.
- Confirm that the environment dictionary returned by `get_environments` matches the expected average values (temp_avg, precip_avg, humidity_avg, noise_avg) for each sleep scenario.
- Ensure that the returned dictionary from `get_environments` contains keys (`avg_temp_c`, `avg_precip_mm`, `avg_humidity`, `avg_noise`) with values closely matching the specified average environment values.
- Verify that the environmental calculations and checks align with expected behavior and produce accurate results.

---