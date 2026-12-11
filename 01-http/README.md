# 01 · HTTP

> Methods, headers, status codes, cookies. _Started — the example of what a finished note looks like._

## ❓ Questions this note must answer

- [x] GET vs POST vs PUT vs PATCH vs DELETE — which are safe and idempotent?
- [x] What do 2xx / 3xx / 4xx / 5xx mean? When 400 vs 422, 401 vs 403?
- [ ] What happens between typing a URL and seeing a response?
- [ ] What are headers like Content-Type, Authorization, Cache-Control for?
- [ ] How do cookies work, and what do HttpOnly, Secure and SameSite do?

## 📝 Notes

### Methods

| Method | Used for | Safe | Idempotent |
| --- | --- | --- | --- |
| GET | Read a resource | ✅ | ✅ |
| POST | Create / run an action | ❌ | ❌ |
| PUT | Replace a whole resource | ❌ | ✅ |
| PATCH | Change part of a resource | ❌ | ❌ (usually) |
| DELETE | Remove a resource | ❌ | ✅ |

- **Safe** = does not change data on the server.
- **Idempotent** = sending it 1 time or 10 times leaves the same result. That is why retrying a PUT is fine and retrying a POST can create duplicates.

### Status codes I use most

| Code | Meaning | When |
| --- | --- | --- |
| 200 OK | Success with a body | GET, PUT, PATCH |
| 201 Created | New resource | POST; add a `Location` header |
| 204 No Content | Success, no body | DELETE |
| 400 Bad Request | Malformed request | Broken JSON, wrong type |
| 401 Unauthorized | **Who are you?** | No token or invalid token |
| 403 Forbidden | **I know you, but no** | Logged in, missing permission |
| 404 Not Found | No such resource | `/users/999` |
| 409 Conflict | State conflict | Email already taken |
| 422 Unprocessable Content | Valid JSON, invalid data | `age: -5` |
| 429 Too Many Requests | Rate limited | Add `Retry-After` |
| 500 Internal Server Error | Bug on the server | Never on purpose |

## 💻 Example

```http
POST /api/tasks HTTP/1.1
Content-Type: application/json

{"title": "Learn HTTP"}
```

```http
HTTP/1.1 201 Created
Location: /api/tasks/42
Content-Type: application/json

{"id": 42, "title": "Learn HTTP", "done": false}
```

## ⚠️ Mistakes I made

- Returned `200` with `{"error": "..."}` instead of a proper 4xx — clients could not detect errors by status.
- Mixed up 401 and 403.

## 🔗 Applied in

- [spring-boot-learning/01-hello-rest](https://github.com/adilzhandev/spring-boot-learning/tree/main/01-hello-rest)

## 📚 Sources

- [MDN — HTTP request methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods)
- [MDN — HTTP response status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)
