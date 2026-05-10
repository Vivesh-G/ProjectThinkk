## YYYY-MM-DD - [Title]
**Vulnerability:** [description]
**Learning:** [description]
**Prevention:** [description]
## 2026-05-10 - Information Exposure in Error Handling
**Vulnerability:** The backend `chat.py` catches general exceptions and returns `str(e)` in HTTP 500 error responses to the client.
**Learning:** This can expose internal implementation details, such as database connection strings, stack traces, or other sensitive information, which an attacker could use to learn about the system architecture or launch further attacks.
**Prevention:** Always catch exceptions and log the detailed error internally. Return generic, safe error messages to the client (e.g., "Internal Server Error").
