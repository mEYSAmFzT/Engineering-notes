# Web Security

- Hash passwords with a dedicated algorithm such as Argon2 or bcrypt.
- Validate and encode output to prevent XSS; never trust input.
- Use parameterized queries to prevent SQL injection.
- Set `HttpOnly`, `Secure` and `SameSite` on session cookies.
- Keep dependencies updated and audit them regularly.
