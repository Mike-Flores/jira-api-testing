# Jira API Testing — Issue Lifecycle

## 📌 Overview

This project demonstrates API testing using **Postman** and the **Jira Cloud REST API v3**.

The collection covers a basic issue lifecycle, from retrieving project information and creating an issue to updating it, adding a comment, and verifying it through a search request.

The project includes the exported Postman collection and a separate document containing test cases for positive, negative, and edge-case scenarios. You can also explore the collection through its public Postman documentation, which lets you review the requests and workflow without logging in.

## 🛠️ Tools

- Postman
- JavaScript
- Jira Cloud REST API v3
- Markdown

## 🔄 Scope

The collection covers the following workflow:

1. Retrieve project information.
2. Retrieve available issue types.
3. Create a Bug issue.
4. Retrieve the created issue.
5. Update the issue summary.
6. Add a comment.
7. Search for the issue using JQL.

## 🧪 Testing and Validation

The collection includes scripts to validate API responses and support the request workflow.

The validations cover:

- HTTP status codes.
- Expected response data.
- Issue creation and retrieval.
- Issue updates and comments.
- Search results.
- Collection variables used to pass data between requests.

The separate test case document includes additional positive, negative, and edge-case scenarios.

## 📂 Repository Contents

- **Postman Collection**: The exported collection file, containing the API requests, scripts, and saved response examples. It can be imported into Postman to inspect or execute the requests.

- **Public Postman Documentation**: An online, browsable version of the collection that allows you to review the requests, endpoints, and workflow without importing the JSON file.

- **Test Cases:** Manual test cases covering the API workflow and additional positive, negative, and edge-case scenarios.

## 🚀 How to Review

The public Postman documentation allows you to explore the collection, review its requests, endpoints, and workflow online. However, requests cannot be executed directly from the public documentation in this workspace.
You will need your own Jira Cloud account and API credentials. Use your own private environment or collection variables to configure your credentials.

To execute the requests:

1. Download the Postman collection JSON file from this repository.
2. Import the collection into your own Postman workspace.
3. Configure the required variables using your own Jira Cloud URL, email, and API token.
4. Send the requests and review the responses.

For detailed setup instructions, including the required variables and authentication configuration, refer to the **How to use** section in the collection's Postman Overview.

No personal credentials or private environment files are included in this repository.

## 🔗 Project Links

- [Download / View Postman Collection (JSON)](./Postman/Jira_API_Collection.json) — Download and import the collection into Postman to execute the requests using your own Jira credentials.
- [View Public Postman Documentation](https://www.postman.com/nadiefm-9343351/qa-portfolio-jira-api-testing/collection/57354539-c6e714e7-8cc4-43b7-ac43-b0c52fc0dce0?action=share&source=copy-link&creator=57354539) - Explore the collection online and review its requests and workflow without importing the JSON file.
- [View Test Cases](./Test_Cases/Jira_API_Test_Cases.md) - Review the documented manual test cases.