\# Postman API Test Suite



Manual and automated API test collection built with Postman.



\*\*Author:\*\* Emiliano Santa Cruz

\*\*Tool:\*\* Postman

\*\*API Under Test:\*\* JSONPlaceholder (https://jsonplaceholder.typicode.com)



\---



\## What This Collection Tests



\*\*Posts\*\* — GET all posts, GET single post, GET non-existent post (404), POST create post, DELETE post

\*\*Users\*\* — GET all users, GET single user with nested address validation

\*\*Comments\*\* — GET comments filtered by postId, email format validation

\*\*Auth\*\* — Invalid endpoint returns 404



Total: 9 requests · 23 tests



\---



\## How to Import and Run



1\. Download the file `postman-test-suite.json`

2\. Open Postman

3\. Click Import and select the file

4\. Open the collection and run each request individually or use Collection Runner



\---



\## Concepts Demonstrated



\- REST API testing with Postman

\- Test scripts using pm.test and pm.expect

\- Status code validation: 200, 201, 404

\- Response body validation and field presence checks

\- Negative testing with invalid endpoints and non-existent resources

\- Query parameter filtering

\- Response time assertions

\- Collection organization with folders by resource

