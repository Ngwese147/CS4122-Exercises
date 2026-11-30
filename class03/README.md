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
| E1 | | | | | |
| E2 | | | | | |
| E3 | | | | | |
| E4 | | | | | |
| E5 | | | | | |

**Justification (one sentence each):**

- **E1:**
- **E2:**
- **E3:**
- **E4:**
- **E5:**

## Part B: Justify the two trickiest

**1. E4 and E5 both change the SPF request state. Why do they get different methods?**



**2. E5 is not idempotent (advancing a request that is already COLLECTED gives 409). How can an `Idempotency-Key` let a client retry E5 safely after a network failure, without changing the state twice?**



## Part C: The hardest case

**One endpoint that breaks a classification rule (for example a POST that is idempotent, or a GET with a body): the rule, the endpoint, and a one-sentence justification.**



## Part D: Reflection

**Which classification was hardest to defend, and why? Which HTTP property (safe / idempotent / cacheable) caused the difficulty?**



---

*AI assistance: Claude Code explained the Class 03 slides to me and checked my answers against them. The answers are my own.*
