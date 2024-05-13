![Use case diagram](https://github.com/Nantawat6510545543/sleep-well/assets/114897362/915da956-9361-4f08-b4b2-e55116c49e99)


# Fully Use Case: Retrieve Sleep Information and Analytics

## Actors:
- **User**: A client application or an individual user accessing the sleep information and analytics system.

## Description:
The use case involves the user interacting with a Django-based API to retrieve sleep-related information and analytics. This includes fetching sleep entries, environmental data, and analytics insights.

## Preconditions:
- The API server is running and accessible.
- The user has valid credentials or permissions to access the API endpoints.

## Basic Flow:
1. **User Requests Sleep Information List**
   - User sends a GET request to the endpoint for listing sleep information (`/info/sleep/`).
   - The API returns a list of sleep entries with details such as sleep time, person ID, and additional data about the closest weather and noise stations for each entry.
   - User can optionally filter the sleep entries by specifying query parameters for the day, month, or year.

2. **User Requests Detailed Sleep Information**
   - User sends a GET request to the endpoint for retrieving detailed sleep information (`/info/sleep/<sleep_id>/`).
   - The API returns detailed information about the specific sleep entry identified by `sleep_id`, including data about the closest weather and noise stations for that entry.

3. **User Requests Sleep Information by Person**
   - User sends a GET request to the endpoint for listing sleep information by person (`/info/sleep/person/<person_id>/`).
   - The API returns sleep entries associated with the specified person ID, along with data about the closest weather and noise stations for each entry.

4. **User Requests Sleep Information by Location**
   - User sends a GET request to the endpoint for listing sleep information by location (`/info/sleep/location/<lat>-<lon>/`).
   - Optionally, the user can specify a range in kilometers (`/info/sleep/location/<lat>-<lon>/rang/<km>/`) to filter sleep entries within that range of the given location.
   - The API returns sleep entries within the specified range of the provided latitude and longitude coordinates, along with data about the closest weather and noise stations for each entry.

5. **User Requests Sleep Analytics**
   - User sends a GET request to the endpoint for retrieving sleep analytics (`/info/sleep-analytics/`).
   - The API returns analytics data for sleep information, including average sleep scores, opinion analytics based on sleep comments, and environmental data for each person.

6. **User Requests Sleep Analytics by Person**
   - User sends a GET request to the endpoint for retrieving sleep analytics by person (`/info/sleep-analytics/person/<person_id>/`).
   - The API returns analytics data related to sleep information for the specified person ID, including average sleep scores, opinion analytics based on sleep comments, and environmental data.

## Postconditions:
- User receives the requested sleep information, analytics, and environmental data as per the API responses.
- The user can use the retrieved data for analysis, reporting, or further processing within their application or system.
