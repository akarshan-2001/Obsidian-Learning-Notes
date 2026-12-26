

## CORS (Cross-Origin Resource Sharing)

CORS is a browser security mechanism that controls whether a frontend application can access a backend API from a different origin (domain, port, or protocol).

### Example

- Frontend: `http://localhost:3000` (React)
- Backend: `http://localhost:8080` (Spring Boot)

Since the ports are different, the browser checks whether the backend allows the frontend to access it.

If the backend doesn't allow it, the browser blocks access to the response.

**In short:** CORS controls which frontend applications are allowed to communicate with a backend API through a browser.