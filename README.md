# JSONPlaceholder — API Testing Portfolio

End-to-end **API test automation** for the free, public REST API at [jsonplaceholder.typicode.com](https://jsonplaceholder.typicode.com).
Demonstrates Postman test scripting, environment management, CRUD coverage, negative-path testing, filtering and nested-resource testing, and non-functional checks.

> **Author:** Sarawut Kongsuchart
> **Stack:** Postman · Newman · JavaScript (`pm.test`) · Chai assertions
> **Status:** v1.0 — Ready to run, **no API key required**

## Latest run

![Postman Collection Runner — 60/60 tests passed, 0 errors, ~208ms avg response time](screenshots/postman-runner-results.png)

*Postman Collection Runner — **60 / 60 tests passed**, 0 errors, average response time 208 ms.*

---

## Why JSONPlaceholder?

A portfolio project should "just work" the moment a recruiter or hiring manager clones it. JSONPlaceholder is used by millions of developers for API testing practice because it:

- Requires **no signup, no API key, no rate-limit configuration**
- Has been **stable for years** (used in tutorials by Google, Microsoft, Meta)
- Returns **realistic, structured JSON** with relationships (posts → comments → users)
- Supports **all standard verbs** (GET, POST, PUT, PATCH, DELETE) with predictable mock responses
- Is **identical to what you'd see in a real production API contract**

## What's covered

| Folder | # Requests | Highlight |
|---|---|---|
| 1. Posts — CRUD | 7 | `GET list`, `GET one`, `GET 404`, `POST`, `PUT`, `PATCH`, `DELETE` |
| 2. Filtering & Relationships | 3 | `?postId=`, nested `/posts/1/comments`, `?userId=` |
| 3. Users | 2 | Schema + deeply-nested fields (`address.geo`, `company`) |
| 4. Non-Functional | 2 | Large payload (5000 items), strict boolean type validation |
| **Total** | **14 requests** | **46 assertions** |

Every request includes Postman test scripts (`pm.test(...)`) that verify:
- HTTP status code
- Response time (with explicit thresholds)
- Response headers (`Content-Type`)
- Schema (required keys, field types, regex on emails)
- Business rules (count contracts, id uniqueness, field preservation on PATCH)
- Cross-request chaining (`pm.collectionVariables.set(...)`)

## Repository structure

```
jsonplaceholder-api-testing/
├── README.md                                            ← this file
├── jsonplaceholder_collection.postman_collection.json   ← Postman v2.1 collection (importable)
├── jsonplaceholder_environment.postman_environment.json ← Environment (base_url etc.)
└── build/
    ├── build_collection.py                              ← regenerates the collection
    └── build_environment.py                             ← regenerates the environment
```

## API under test

| Item | Value |
|---|---|
| Base URL | `https://jsonplaceholder.typicode.com` |
| Auth | None |
| Resources | `/posts` (100), `/comments` (500), `/users` (10), `/todos` (200), `/photos` (5000), `/albums` (100) |
| Behaviour | `POST` returns 201 + new id (101). `PUT/PATCH/DELETE` are mocked — they return success without persisting. |

## How to run — Option A: Postman GUI

1. Install **Postman Desktop** → https://www.postman.com/downloads/
2. Click **Import** → drag both JSON files (collection + environment).
3. In the top-right environment selector, choose **"JSONPlaceholder — Sandbox"**.
4. Open the collection → click **▶ Run** → **Run JSONPlaceholder — API Testing Portfolio**.
5. Every assertion should pass on first run.

## How to run — Option B: CLI with Newman

```bash
# Install Newman (Node.js required)
npm install -g newman newman-reporter-htmlextra

# Run with CLI + HTML report
newman run jsonplaceholder_collection.postman_collection.json \
       -e jsonplaceholder_environment.postman_environment.json \
       -r cli,htmlextra \
       --reporter-htmlextra-export ./newman-report.html
```

## Sample assertion (excerpt)

```javascript
pm.test('Returns exactly 5 comments (1 post = 5 comments contract)', () => {
    pm.expect(comments).to.have.lengthOf(5);
});

pm.test('Every comment belongs to postId 1', () => {
    comments.forEach(c => pm.expect(c.postId).to.eql(1));
});

pm.test('Each comment has required fields with correct types', () => {
    comments.forEach(c => {
        pm.expect(c).to.include.all.keys('postId', 'id', 'name', 'email', 'body');
        pm.expect(c.email).to.match(/^[^@\s]+@[^@\s]+\.[^@\s]+$/);
    });
});
```

## Test design notes

- **Positive vs negative coverage** — every CRUD operation also has a documented negative case (404).
- **Boundary on response time** — explicit thresholds (`<2000ms`, `<5000ms` for the large `/photos` endpoint).
- **Schema & type checks** — `pm.expect(...).to.be.a('boolean')`, `to.have.lengthOf(N)`, regex on emails.
- **Variable chaining** — `POST /posts` saves the new id to `new_post_id` for reuse.
- **Collection-level test** — every request inherits a sanity check that the HTTP code is within `100–599`.

## Build / regenerate the artifacts

```bash
python3 build/build_collection.py
python3 build/build_environment.py
```

Requires Python 3 only (uses standard library).

## What this project demonstrates

For a Junior QA / Manual Tester / Automation QA role, this project shows that the author can:

- Read API documentation and translate it into a structured test plan.
- Write deterministic, readable assertions using Postman's Chai-based syntax.
- Cover both happy-path and negative-path testing.
- Chain requests through collection variables.
- Validate complex JSON shapes (nested objects, arrays, strict types).
- Produce repeatable, CI-friendly artifacts via Newman.
- Document a testing project at the level expected in industry.

---

**Contact:** teamsarawut45@gmail.com · [GitHub](https://github.com/SarawutTT45)
