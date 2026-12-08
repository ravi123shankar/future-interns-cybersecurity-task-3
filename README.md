# Task 3 – API Security Risk Analysis

**Intern:** Ravi Shankar  
**Program:** Future Interns – Cyber Security Internship  
**Task:** Task 3 – API Security Risk Analysis  
**Tool Used:** Postman  
**API Tested:** JSONPlaceholder  
**API Base URL:** https://jsonplaceholder.typicode.com

## 1. Project Overview

This project focuses on analyzing API responses and reviewing potential security risks using Postman. The testing was performed against the publicly available JSONPlaceholder demo API.

The objective was to inspect API responses, review authentication settings, examine data exposure, and test how the API handles invalid user requests.

## 2. Tools and Technologies

- Postman – API request testing and response analysis
- JSONPlaceholder – Public demo REST API
- HTTP methods – GET
- JSON – Response data format

## 3. API Endpoints Tested

| No. | Endpoint | Purpose |
|---|---|---|
| 1 | `GET /users/1` | Retrieve a single user's information |
| 2 | `GET /posts/1` | Retrieve a single post |
| 3 | `GET /users` | Retrieve all users |
| 4 | `GET /users/9999` | Test an invalid user ID |
| 5 | Authentication settings | Review the request's authentication configuration |

## 4. Key Observations

- Successful requests returned HTTP `200 OK`.
- The invalid user ID request returned HTTP `404 Not Found`.
- The user response included fields such as name, email, phone number, address, and geolocation.
- The request configuration showed **No Auth**, meaning no authentication was configured in Postman for these requests.
- The API returned structured JSON responses.

These observations were used to identify areas that should be reviewed when designing or securing APIs in production environments.

## 5. Security Recommendations

1. Implement appropriate authentication and authorization.
2. Apply object-level access controls to prevent unauthorized access to user records.
3. Return only the data required by the client.
4. Validate user-supplied IDs and request parameters.
5. Use appropriate HTTP status codes and consistent error handling.
6. Avoid exposing sensitive information unnecessarily.

## 6. Evidence

The `Evidence` section contains five screenshots captured during testing:

1. Authentication configuration – No Auth
2. GET User 1 response
3. GET Post 1 response
4. GET All Users response
5. Invalid User ID response

## 7. Disclaimer

This assessment was conducted using JSONPlaceholder, a public demonstration API intended for testing and learning. The observations relate to this demo environment and should not be interpreted as confirmed vulnerabilities in a production system.

No destructive testing or unauthorized access was performed.

## 8. Conclusion

The project provided practical experience in sending API requests, inspecting HTTP responses, reviewing authentication configuration, identifying potential data exposure concerns, and documenting security recommendations using Postman.

**Prepared by:** Ravi Shankar  
**Future Interns – Cyber Security Internship**
