 Task 1 – Black-Box Reconnaissance & URL Parameter Testing

 1. Objective
To examine whether an application API exposes student application information without an authenticated session.

 2. Testing Environment
- Tool: Postman
- Method: GET
- Endpoint: `auth-app` (sensitive URL parameters redacted)
- Authorization: No Auth
- Cookie: Disabled

 3. Steps Performed
1. Opened the application dashboard.
2. Inspected API requests using Chrome Developer Tools.
3. Identified the `auth-app` request.
4. Imported the request into Postman.
5. Disabled the Cookie header and selected No Auth.
6. Sent the request and inspected the response.

 4. Observation
- HTTP response: 200 OK.
- The response contained application information associated with my own account.
- The returned data included application identifiers, student details, and application status.

 5. Security Concern
The endpoint returned personal application information in a request where the Cookie header was disabled and Authorization was set to No Auth.

This raises a potential concern about unauthenticated access to sensitive information. Further verification is needed to determine whether the endpoint is intentionally public or has an authorization weakness.

 6. Recommended Remediation
- Enforce server-side authentication where required.
- Verify that users can access only their own records.
- Avoid exposing unnecessary personal information.
- Apply rate limiting and monitoring to sensitive lookup endpoints.

 7. Evidence
- Screenshot 1: Postman request configuration.
- Screenshot 2: HTTP 200 response.
- Screenshot 3: Redacted JSON response.

 8. Testing Limitation
Only my own application information was tested. No other students' records were accessed.

 9. Conclusion
A potential exposure of personal application information was observed. The issue requires confirmation by the application owner before it can be classified as a confirmed vulnerability.
