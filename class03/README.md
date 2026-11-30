# Class 03 Exercise: Classify Five DWMS Endpoints

| | |
|---|---|
| **Student** | Ngwese Amande Ebwe Fidel |
| **Matricule** | 20261685 |
| **GitHub** | Ngwese147 |
| **Course** | CS 4122 Distributed Systems and Cloud Computing (Engr. Daniel Moune) |
| **Session** | Class 03, "Communication: HTTP, REST, OpenAPI & MQTT" (30 Nov 2026), section 8.1 |

**Scenario:** I am the API reviewer for the DWMS capstone. Five endpoints are proposed. For each one I decide the HTTP method, the success status code, and whether it is idempotent and safe, then justify my decision.

## The five endpoints

- **E1:** A field agent submits a new waste report with coordinates, amount, type, and reporter.
- **E2:** An operator retrieves the current state of a specific SPF request by ID.
- **E3:** An operator replaces their avatar image with a new file.
- **E4:** An operator cancels an SPF request that is currently REQUESTED.
- **E5:** An operator advances an SPF request from IN_PROGRESS to COLLECTED.

## Part A: Classify each endpoint

| Endpoint | Method | Success status | Idempotent | Safe | Most likely 4xx failure |
|---|---|---|---|---|---|
| E1 | `POST /v1/api/locations` | 201 Created (+ `Location` header) | No | No | 422 (e.g. amount out of range) |
| E2 | `GET /v1/api/requests/:id` | 200 OK | Yes | Yes | 404 (no request with this ID) |
| E3 | `PUT /v1/api/users/me/avatar` | 200 OK | Yes | No | 413 (image file too large) |
| E4 | `DELETE /v1/api/requests/:id` | 204 No Content | Yes | No | 409 (request is no longer REQUESTED, e.g. already ASSIGNED) |
| E5 | `POST /v1/api/requests/:id/transitions` with `{"to": "COLLECTED"}` | 200 OK | No | No | 409 (request is not IN_PROGRESS any more) |

**Justification (one sentence each):**

- **E1:** It creates a new report inside the `locations` collection, so it is a POST that returns 201 with a `Location` header, and sending it twice would create two reports, so it is not idempotent.
- **E2:** It only reads the request and changes nothing, so it is a GET: safe, idempotent and cacheable.
- **E3:** It replaces the whole avatar at a known URL, so it is a PUT, and uploading the same file twice leaves the same avatar, so it is idempotent.
- **E4:** Cancelling removes the active request, so it is a DELETE, and a second cancel finds the request already cancelled, so the final state is the same (idempotent).
- **E5:** It moves the request forward in its lifecycle, which depends on the current state, so a repeat gives 409 instead of the same result; that makes it a non-idempotent action, so it uses POST (with a CAS check), not GET or PATCH, and it returns 200 because no new resource is created.

## Part B: Justify the two trickiest

**1. E4 and E5 both change the SPF request state. Why do they get different methods?**

They are different kinds of change. Cancelling (E4) ends the request, and doing it twice leaves the same final state (cancelled), so it is idempotent and fits DELETE. Advancing (E5) is a step forward that is only allowed from one state (IN_PROGRESS): the first call moves it to COLLECTED, but a second call fails with 409 because the request is no longer IN_PROGRESS. Since repeating it does not give the same result, it is not idempotent, so it cannot be DELETE, PUT or a "set-a-field" PATCH. It must be a POST action protected by a compare-and-set (CAS) check on the current state and version.

**2. E5 is not idempotent (advancing a request that is already COLLECTED gives 409). How can an `Idempotency-Key` let a client retry E5 safely after a network failure, without changing the state twice?**

1. When the operator clicks "Collected", the client generates one unique key (a ULID) for this action and sends it in the header: `X-Idempotency-Key: 01HVXK…`. If it retries, it reuses the **same** key.
2. The server checks whether it has already seen this key for this tenant.
   - **New key:** it runs the CAS transition (`UPDATE … SET state = 'COLLECTED' WHERE id = :id AND state = 'IN_PROGRESS' AND version = :v`) and, in the **same transaction**, stores the key with the response it is about to send (kept for e.g. 24 h).
   - **Key already seen:** it does not run the transition again; it returns the **stored response** (the same 200 and body as the first time).
3. So after a lost response, the retry gets 200 instead of 409, and the request is moved to COLLECTED only once. If the same key arrives with a different body, the server rejects it (422) because the key is being misused.

## Part C: The hardest case

**One endpoint that breaks a classification rule (for example a POST that is idempotent, or a GET with a body): the rule, the endpoint, and a one-sentence justification.**

- **Rule broken:** "POST is not idempotent."
- **Endpoint:** `POST /v1/api/locations` with an `X-Idempotency-Key` header (Feature 20).
- **Justification:** a field agent on 3G sends reports from the offline queue and the app may resend them after a lost response, so the server must treat a repeated POST with the same key as one report and return the same response, which makes this POST idempotent on purpose.

## Part D: Reflection

**Which classification was hardest to defend, and why? Which HTTP property (safe / idempotent / cacheable) caused the difficulty?**

E5 was the hardest. At first, `PATCH /requests/:id` with `{"state": "COLLECTED"}` looked correct, because it looks like "set one field", and the DWMS rule says set-a-field PATCH is idempotent. The difficulty was the **idempotent** property: a state transition is not just setting a field. It is only allowed from IN_PROGRESS, it writes an audit row and can notify the SPF, and a repeat gives 409, not the same result. Once I saw that it is not idempotent, POST with a CAS check and an idempotency key was the right choice.

---

*AI assistance: Claude Code explained the Class 03 slides to me and wrote a first draft of these answers. I read every answer, checked it against the slides, and corrected and edited it myself.*
