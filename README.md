# Username-Enumeration-via-Different-Responses-lab-from-PortSwigger
This lab focused on authentication security testing and demonstrated how inconsistent application responses can expose valid usernames during the login process.
Skills Practiced
Authentication security testing
Username enumeration
HTTP response analysis
Burp Suite Intruder configuration
Credential attack methodology
Session and redirect analysis
Web application reconnaissance
Tools Used
Burp Suite Community Edition
Burp Intruder
Burp Repeater
Firefox Developer Browser
PortSwigger Web Security Academy
Methodology
1. Request Interception

Captured the login request using Burp Suite Proxy and sent it to Intruder for analysis.

2. Username Enumeration

Performed controlled username testing by keeping the password static and analyzing:

Response length differences
HTTP status codes
Application error messages
Redirect behavior
3. Valid Username Identification

Identified valid usernames based on behavioral inconsistencies in authentication responses.

4. Password Testing

Performed password brute-force testing against the valid username using Burp Intruder.

5. Successful Authentication

Confirmed successful login through:

HTTP 302 redirect response
Session cookie generation
Redirect to authenticated account page
Key Learning

Applications should implement consistent authentication responses to prevent username enumeration vulnerabilities and reduce the risk of credential-based attacks.

Outcome

Lab successfully solved and authentication bypass methodology fully understood through practical testing.

Platform

PortSwigger Web Security Academy
