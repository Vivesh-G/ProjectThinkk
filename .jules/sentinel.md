## 2024-05-03 - [Prevent Information Leakage in API Exceptions]
**Vulnerability:** The application was exposing full internal error messages (e.g., stack traces, database exceptions) to the client by passing `str(e)` directly into the detail of the FastAPI 500 `HTTPException` inside `backend/chat.py`.
**Learning:** Returning unhandled exception messages to the client risks exposing sensitive internals about backend technologies (like database queries or paths), facilitating reconnaissance by attackers.
**Prevention:** Always log the full detailed error securely on the server side (using a logger with `exc_info=True`), and return only a safe, generic error message to the client (e.g., "An internal error occurred").
