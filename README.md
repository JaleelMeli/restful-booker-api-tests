# Restful Booker API Tests

![API Tests](https://github.com/JaleelMeli/restful-booker-api-tests/actions/workflows/api-tests.yml/badge.svg)

An automated API test suite for [Restful Booker](https://restful-booker.herokuapp.com/apidoc/index.html), a public practice API for hotel bookings. Built with **Postman**, run with **Newman**, and automated in **GitHub Actions**.

The suite found **8 defects**, all logged in Jira with evidence.

---

## What's tested

| Area | Requests | What the tests check |
|---|---|---|
| **Health** | `GET /ping` | The API is up (smoke test) |
| **Auth** | `POST /auth` | A token is returned, not empty, and is a string |
| **Bookings (CRUD)** | Create, get, get IDs, update, partial update, delete, get deleted | The full booking lifecycle, using chained requests (the token and booking ID are saved and reused) |
| **Negative tests** | Invalid credentials, missing token, invalid token, missing and wrong-type fields, invalid headers, non-existent bookings | The API rejects bad input with the right status code |
| **Data-driven** | `POST /booking` with a 7-row data file | Valid and invalid prices and dates in one request, using EP and BVA |

## Test design techniques

- **Equivalence partitioning (EP):** grouping inputs that should behave the same (valid price, negative price, text instead of a number, broken JSON) and testing one value from each group
- **Boundary value analysis (BVA):** testing at the edges (price `0` and `-1`; checkout on the same day as check-in and the day before)
- **Error guessing:** wrong headers, missing fields, invalid tokens and IDs that don't exist
- **Data-driven testing:** one request run once per row of `booking-data.json`, with the expected status in each row
- **JSON schema validation:** checking the structure and data types of the booking response
- **Known bugs fail on purpose:** tests expect the **correct** behaviour, so a failing test is evidence of a bug

---

## Bugs found

| ID | Bug | Priority |
|---|---|---|
| RBA-1 | `POST /auth` with invalid credentials returns **200** instead of **401** | Medium |
| RBA-2 | An invalid `Content-Type` header returns **500** instead of **415** | High |
| RBA-3 | An invalid `Accept` header returns **418** instead of **406** | Medium |
| RBA-4 | API docs for DeleteBooking say **200**, but the API returns **201 Created** | Low |
| RBA-5 | Creating a booking with a missing `lastname` returns **500** instead of **400** | High |
| RBA-6 | A text `totalprice` is **accepted (200)** and silently **stored as null** | Highest |
| RBA-7 | A checkout date **before** the check-in date is accepted | High |
| RBA-8 | A **negative** `totalprice` (-1) is accepted, found by BVA | High |

Each bug was logged in Jira with steps to reproduce, the request and response, expected vs actual results, and screenshot evidence. The API docs don't define validation rules for every field, so where they're silent, the expected result is based on standard HTTP behaviour and business rules (for example, a price can't be negative).

**Observations, not logged as bugs:** `GET /ping` returns 201 rather than 200; a price of `0` and a same-day checkout are accepted. The docs don't say these are wrong.

---

## Data-driven test rows

| Case | Input | Expected | Result |
|---|---|---|---|
| Valid booking | price 150 | 200 | ✅ Pass |
| BVA: price 0 | price 0 | 200 | ✅ Pass |
| BVA: price -1 | price -1 | 400 | ❌ Fail (RBA-8) |
| EP: malformed JSON | price `abc` (not valid JSON) | 400 | ✅ Pass |
| EP: price as text | price `"abc"` | 400 | ❌ Fail (RBA-6) |
| BVA: same-day checkout | checkout = check-in | 200 | ✅ Pass |
| BVA: checkout day before | checkout before check-in | 400 | ❌ Fail (RBA-7) |

---

## CI with GitHub Actions

The workflow in [`.github/workflows/api-tests.yml`](.github/workflows/api-tests.yml) runs on **every push to `main`**, and can also be run by hand from the Actions tab.

It has **two jobs**:

| Job | Runs | Result |
|---|---|---|
| **happy-path** | Health, Auth, Bookings (CRUD) | **Must pass.** A failure here means something is broken. |
| **known-bugs** | Negative tests, then the data-driven tests | Failures are the **known bugs** above. `continue-on-error` stops them from failing the run. |

Each run saves **HTML (htmlextra) and JUnit reports** as downloadable artifacts. Open a run in the **Actions** tab and scroll to **Artifacts**.

---

## Results

**Happy path: 29 of 29 tests passed**

![Happy path run](images/happy-path-run.png)

**Negative tests: 8 failures, each one a known bug**

![Negative tests run](images/negative-tests-run.png)

---

## Run it yourself

You need [Node.js](https://nodejs.org/) installed.

```bash
# install Newman and the HTML reporter
npm install -g newman newman-reporter-htmlextra

# happy path
newman run restful-booker.postman_collection.json --folder "Health" --folder "Auth" --folder "Bookings(CRUD)"

# negative tests (8 failures expected)
newman run restful-booker.postman_collection.json --folder "Auth" --folder "Negative tests"

# data-driven tests (4 failed assertions across 3 rows expected)
newman run restful-booker.postman_collection.json --folder "Data-driven" -d booking-data.json

# add an HTML report to any run
newman run restful-booker.postman_collection.json -r cli,htmlextra --reporter-htmlextra-export reports/report.html
```

Or import `restful-booker.postman_collection.json` into Postman and use the Collection Runner. Data files need Newman or a paid Postman plan.

**Notes**

- Each run creates its own test data (for example, the negative tests create a booking first), so the tests don't depend on what's already on the server.
- The login in the collection (`admin` / `password123`) is Restful Booker's **public test account** from its docs. No real credentials or secrets are stored in this repo.
- Restful Booker resets its data regularly, so booking IDs change between runs.

---

## Files

```
├── .github/workflows/api-tests.yml          # GitHub Actions workflow
├── restful-booker.postman_collection.json   # Postman collection (all requests and tests)
├── booking-data.json                        # data file for the data-driven tests
├── images/                                  # screenshots for this README
└── README.md
```

## Tools

Postman · Newman · newman-reporter-htmlextra · GitHub Actions · Jira · JavaScript (Postman test scripts)

---

**Jaleel Meli** · ISTQB Certified Tester (CTFL v4.0) · [GitHub](https://github.com/JaleelMeli)
