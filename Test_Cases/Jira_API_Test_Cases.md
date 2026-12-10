# Jira API Testing — Issue Lifecycle

## Test Cases

This document contains test cases for the Jira API issue lifecycle, covering positive, negative, and edge-case scenarios.


## 1. Create Issue

| **ID:** TC-01 | **Title:** Create issue with minimum valid fields |
| --- | --- |
| **Preconditions:** | - A valid project exists in Jira (e.g., project id 99999) <br> - Valid authentication is configured in Postman |
| **Test data:** | - projectId: `{{projectId}}`<br>- issueTypeId: `{{issueTypeId}}`<br>- summary ("Any text you like")<br>- (optional) description ("Some description that suits the issue") |
| **Steps :** | 1. Open postman, open a new request and name it "Create Issue"<br>2. Verify that method is POST<br>3. Verify that the endpoint matches: `{{baseUrl}}/rest/api/3/issue`<br>4. Verify that authentication is set (Basic Auth o Bearer Token)<br>5. In the Body (raw - JSON), use the payload shown below this table<br>6. Click Send |
| **Expected result:** | - Status code: 201 Created<br>- The response body contains `id` and `key` (e.g., TEST-123)<br>- Issue is successfully created on Jira |
| **Actual result:** | As expected |
| **Status:** | Pass |

**Request Body:** <br>
  ```json
{
  "fields": {
    "project": {
      "id": "{{projectId}}"
    },
    "issuetype": {
      "id": "{{issueTypeId}}"
    },
    "summary": "Any text you like"
    }
}
````
<br><br>

|**ID:**| TC-02|  
|---|---|
|**Title:**| Create issue without Summary field (required field)|
|**Preconditions:**| - A valid project exists in Jira (e.g., project id 99999) <br> - Valid authentication is configured in Postman|
|**Test data:**|- projectId: {{projectId}}<br>- issueTypeId: {{issueTypeId}}|
|**Steps :**|1. Open the request "Create Issue"<br>2. Set the method to POST<br>3. Set the endpoint to: `{{baseUrl}}/rest/api/3/issue`<br>4. In the Body (raw - JSON), use the payload shown below this table<br>5. Click Send|
|**Expected result:**|- Status code: 400 Bad Request<br>- Error message indicating some field ('Summary') is required|
|**Actual Result:**|- Status code: 400 Bad Request<br>- Error message: <br>"one of 'fields' or 'update' required"|
|**Status:**|Pass|
**Request Body:**<br>
```` json
   {
    "fields": {
        "project": {
            "id": "{{projectId}}"
        },
        "issuetype": {
            "id": "{{issueTypeId}}"
        }
    }
}
````
<br><br>

|**ID:** |TC-03|  
|---|---|
|**Title:**| Create issue without projectId|
|**Preconditions:**| Valid authentication is configured in Postman|
|**Test data:**| - summary: "Test without a project id"<br>- issueTypeId: {{issueTypeId}}|
|**Steps :**| 1. Open the request "Create Issue"<br>2. Set the method to POST<br>3. Set the endpoint to: `{{baseUrl}}/rest/api/3/issue`<br>4. In the Body (raw - JSON), use the payload shown below this table <br>5. Click Send|
|**Expected result:**| - Status code: 400 Bad Request<br>- Error message indicating a valid project ID or key is required
|**Actual Result:**| - Status code: 400 Bad Request<br>- Error message: <br>"project": "Specify a valid project ID or key"
|**Status:**|Pass
**Request Body:**<br>
````json
{
    "fields": {
        "issuetype": {
            "id": "{{issueTypeId}}"
        }, 
        "summary": "Test without a project id"
    }
}
````
<br><br>

|**ID:**| TC-04|  
|---|---|
|**Title:**| Create issue without valid authentication|
|**Preconditions:**| A valid project exists in Jira (e.g., project id 99999)|
|**Test data:**| - projectId: {{projectId}}<br>- issueTypeId: {{issueTypeId}}<br>- summary: "Test without authentication"|
|**Steps :**| 1. Open the request "Create Issue"<br>2. Remove or deactivate authentication<br>3. Set the method to POST<br>4. Set the endpoint to: `{{baseUrl}}/rest/api/3/issue`<br>5. In the Body (raw - JSON), use the payload shown below this table<br>6. Click Send|
|**Expected result:**| - Status code: 401 Unauthorized or 400 Bad Request<br>-Error message related to authentication or lack of permissions|
|**Actual Result:**| - Status code: 400 Bad Request<br>- Error message: <br>"The target project doesn't exist or you don't have permission to create issues in it."|
|**Status:**|Pass|
**Request Body:**<br>
```` json
{
  "fields": {
    "project": {
      "id": "{{projectId}}"
    },
    "issuetype": {
      "id": "{{issueTypeId}}"
    },
    "summary": "Test without authentication"
    }
}
````
<br><br>

|**ID:**| TC-05 |
|---|---|
|**Title:**| Create issue with an extremely long Summary (edge case)|
|**Preconditions:**| - A valid project exists in Jira (e.g., project id 99999)<br>- Valid authentication is configured in Postman|
|**Test data:**|- projectId: {{projectId}}<br>- issueTypeId: {{issueTypeId}}<br>- summary: text longer than 255 characters|
|**Steps :**| 1. Open the request "Create Issue"<br>2. Set the method to POST<br>3. Set the endpoint to: `{{baseUrl}}/rest/api/3/issue`<br>4. In the Body (raw - JSON), use the payload shown below this table<br>5. Click Send|
|**Expected result:**| - Status code: 400 Bad Request<br>- Error message indicating that the Summary exceeds the maximum length allowed.|
|**Actual result:**| - Status code: 400 Bad Request<br>- Error message: <br>"summary": "Summary can't exceed 255 characters."
|**Status:** | Pass |

**Request Body:** <br>
  ```json
{
  "fields": {
    "project": {
      "id": "{{projectId}}"
    },
    "issuetype": {
      "id": "{{issueTypeId}}"
    },
    "summary": "labore et iste aspernatur praesentium. Non corporis magni, expedita dignissimos nesciunt perferendis reiciendis natus aspernatur dolores magnam asperiores, modi necessitatibus. Rerum animi repellendus asperiores ipsum velit officiis quasi earum libero cum fugit."
    }
}
````
<br><br>

## 2. Get Issue

|**ID:**| TC-06|  
|---|---|
|**Title:**| Get an existing issue by ID|
|**Preconditions:**| - A valid project exists in Jira (e.g., project id 99999)<br>- Valid authentication is configured in Postman|
|**Test data:**| issueId: {{issueCreatedId}}|
|**Steps :**| 1. Open the request "Get Issue"<br>2. Set the method to GET<br>3. Set the endpoint to: `{{baseUrl}}/rest/api/3/issue/{{issueCreatedId}}`<br>4. Click Send|
|**Expected result:**| - Status code: 200 OK<br>- The response body contains the issue's data (id, key, fields.summary, fields.status, etc.)<br>- The `id` field on the response matches the issueId sent|
|**Actual result:**| As expected|
|**Status:**|  Pass|
<br><br>

|**ID:**| TC-07  |
|---|---|
|**Title:**| Get issue with a non-existent issueId|
|**Preconditions:**| Valid authentication is configured in Postman|
|**Test data:**| issueId: 99999
|**Steps :**| 1. Open the request "Get Issue"<br>2. Set the method to GET<br>3. Set the endpoint to: `{{baseUrl}}/rest/api/3/issue/99999`<br>4. Click Send|
|**Expected result:**| - Status code: 404 Not Found<br>- Error message indicating the issue doesn't exist|
**Actual Result:**| - Status code: 404 Not Found<br>- Error message: <br>"Issue does not exist or you do not have permission to see it."|
|**Status:**| Pass|
<br><br>

## 3. Update

|**ID:**| TC-08|
|---|---|
|**Title:**| Update Summary of an existing issue|
|**Preconditions:**| - A valid issue exists in Jira<br>- Valid authentication is configured in Postman|
|**Test data:**| - issueId: {{issueCreatedId}}<br>- New summary: "Summary updated via Postman - Happy Path"|
|**Steps :**| 1. Open the request "Update Issue"<br>2. Set the method to PUT<br>3. Set the endpoint to: `{{baseUrl}}/rest/api/3/issue/{{issueCreatedId}}?returnIssue=true`<br>4. In the Body (raw - JSON), use the payload shown below this table<br>5. Click Send|
|**Expected result:**| - Status code: 200 OK<br>- The response body contains the updated issue data<br>- The field `fields.summary` has the new value that was sent|
|**Actual result:** | As expected|
|**Status:** | Pass|
|**Comments:** | The parameter returnIssue=true is used to get the updated issue in the response. Without the parameter returnIssue=true, Jira usually responds with 204 No Content. When including it, it returns 200 OK + issue's body. Both are correct, the only difference is whether you want to see the response body or not.

<br><br>

|**ID:**| TC-09 |
|---|---|
|**Title:**| Update issue with a non-existent issueId|
|**Preconditions:**| Valid authentication is configured in Postman|
|**Test data:**|- issueId: 99999<br>- New summary: "Trying to update"|
|**Steps :**| 1. Open the request "Update Issue"<br>2. Set the method to PUT<br>3. Set the endpoint to: `{{baseUrl}}/rest/api/3/issue/99999?returnIssue=true`<br>4. In the Body (raw - JSON), use the payload shown below this table<br>5. Click Send|
|**Expected result:**|- Status code: 404 Not Found<br>- Error message indicating that the issue doesn't exist|
|**Actual Result:**|- Status code: 404 Not Found<br>- Error message: <br>"Issue does not exist or you do not have permission to see it."
|**Status:**| Pass|

**Request Body:** <br>
  ```json
{
    "fields": {
        "summary": "Trying to update"
    }
}
````
<br><br>

## 4. Add Comment

|**ID:**| TC-10|
|---|---|
|**Title:**| Add a comment to an existing issue|
|**Preconditions:**|- A valid issue exists in Jira (e.g., issue id 99999)<br>- Valid authentication is configured in Postman|
|**Test data:**| - issueId: {{issueCreatedId}}<br>- comment: "Trying to add a comment - Happy Path"|
|**Steps :**| 1. Open the request "Add Comment"<br>2. Set the method to POST<br>3. Set the endpoint to:<br>`{{baseUrl}}/rest/api/3/issue/{{issueCreatedId}}/comment`<br>4. In the Body (raw - JSON), use the payload shown below this table<br>5. Click Send|
|**Expected result:**|- Status code: 201 Created<br>- The response body contains the created comment (it includes id, author, body, created, etc.)<br>- The comment's text matches the comment sent|
|**Actual result:**| As expected|
|**Status:**| Pass|

**Request Body:** <br>
  ```json
{
  "body": {
    "content": [
      {
        "content": [
          {
            "text": "Trying to add a comment - Happy Path",
            "type": "text"
          }
        ],
        "type": "paragraph"
      }
    ],
    "type": "doc",
    "version": 1
  }
}
````
<br><br>

|**ID:**| TC-11  |
|---|---|
|**Title:**| Add a comment to a non-exisxtent issue|
|**Preconditions:**| Valid authentication is configured in Postman|
|**Test data:**| - issueId: 99999<br>- Comment: "Test comment"|
|**Steps :**|1. Open the request "Add Comment"<br>2. Set the method to POST<br>3. Set the endpoint to:<br>`{{baseUrl}}/rest/api/3/issue/99999/comment`<br>4.In the Body (raw - JSON), use the payload shown below this table<br>5. Click Send|
|**Expected result:**|- Status code: 404 Not Found<br>- Error message indicating that the issue doesn't exist|
|**Actual Result:**|- Status code: 404 Not Found<br>- Error message: <br>"Issue does not exist or you do not have permission to see it."|
|**Status:**|Pass|

**Request Body:** <br>
  ```json
{
  "body": {
    "content": [
      {
        "content": [
          {
            "text": "Trying to add a comment to a non-existent issue",
            "type": "text"
          }
        ],
        "type": "paragraph"
      }
    ],
    "type": "doc",
    "version": 1
  }
}
````
<br><br>

## 5. Search Issues
|**ID:**| TC-12|
|---|---|
|**Title:**| Search for issues using JQL  |
|**Preconditions:**| - At least one issue must exist in the project<br>- Valid authentication is configured in Postman|
|**Test data:**| - projectKey: {{projectKey}}<br>- searchWord: {{searchWord}}|
|**Steps :**| 1. Open the request "Search Issues"<br>2. Set the method to POST<br>3. Set the endpoint to: `{{baseUrl}}/rest/api/3/search/jql`<br>4. In the Body (raw - JSON), use the payload shown below this table<br>5. Click Send|
|**Expected result:**| - Status code: 200 OK<br>- The response body contains the `issues` array<br>- At least one issue matches the JQL (it appears in the results)|
|**Actual result:**| As expected|  
|**Status:**| Pass|

**Request Body:** <br>
  ```json
{
  "jql": "project = {{projectKey}} AND summary ~ \"{{searchWord}}\" ORDER BY created DESC",
  "maxResults": 10
}
````
<br><br>

|**ID:**| TC-13  |
|---|---|
|**Title:**| Search for issues with an invalid JQL|
|**Preconditions:**| Valid authentication is configured in Postman|
|**Test data:**| JQL (provided below this table)|
|**Steps :**| 1. Open the request "Search Issues"<br>2. Set the method to POST<br>3. Set the endpoint to: `{{baseUrl}}/rest/api/3/search/jql`<br>4. In the Body (raw - JSON), use the payload shown below this table<br>5.Click Send|
|**Expected result:**|- Status code: 400 Bad Request<br>- Error message indicating JQL is invalid|
|**Actual Result:**| - Status code: 400 Bad Request<br>- Error message:<br>"Error in the JQL Query: 'Do' is a reserved JQL word. You must surround it in quotation marks to use it in a query. (line 1, character 32)"|
|**Status:**| Pass|

**Request Body:** <br>
  ```json
      {
  "jql": "project = TEST AND status = To Do",
  "maxResults": 10
}
````