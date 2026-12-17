# QA API Automation — E-commerce Test Suite

A checkout can return **200 OK** and still charge the wrong amount. This Postman suite uses JavaScript to check customer access, product data and shopping cart totals across **8 requests and 21 assertions** on [DummyJSON](https://dummyjson.com/).

![E-commerce API testing with Postman and JavaScript](docs/portfolio/API-Tests.png)

[View the 9-second demo (MP4)](docs/portfolio/API-Tests-Demo.mp4?raw=true) · [Read the case study (PDF)](docs/portfolio/API-Tests.pdf) · [Open the collection](collections/ecommerce.postman_collection.json)

## Catching a €12 overcharge

A €49 daypack and two €12 bottles add up to **€73**. The simulated response below returns **€85**. A status check passes, but the total fails the cross-check.

![Simulated response showing a €12 difference between the item total and the API total](docs/portfolio/API-Tests-Details.png)

The demo uses a deliberately incorrect local response. In the actual DummyJSON collection, **TC08** adds up the product subtotals for every cart and compares the sum with the reported total. It also checks the customer ID, product count and item quantities.

[Run the suite](#how-to-run) · [See the original Postman results](#test-execution-evidence)

## Test coverage

| ID | Scenario | Method | Endpoint | Assertions |
| --- | --- | --- | --- | ---: |
| TC01 | Successful login | POST | `/auth/login` | 2 |
| TC02 | Invalid credentials | POST | `/auth/login` | 2 |
| TC03 | Authenticated customer | GET | `/auth/me` | 2 |
| TC04 | Missing authentication | GET | `/auth/me` | 1 |
| TC05 | Product catalogue (first page) | GET | `/products` | 4 |
| TC06 | Specific product | GET | `/products/{productId}` | 3 |
| TC07 | Nonexistent product | GET | `/products/{invalidProductId}` | 2 |
| TC08 | Customer carts | GET | `/carts/user/{userId}` | 5 |
| | **Total** | | | **21** |

## Testing techniques

- Positive and negative API testing, including HTTP status and JSON error validation.
- Bearer token authentication with automatic access token extraction.
- Collection variables and request chaining: login → customer profile → customer carts.
- Response structure, data type and data integrity checks.
- Cart ownership, distinct product count, total quantity and subtotal aggregation.
- Floating-point tolerance for decimal comparisons.

The product catalogue request validates the first page of results; it is not an exhaustive pagination test. Cart tests use a demo customer expected to have non-empty carts. Public product and cart endpoints are not treated as authorization checks.

## Project structure

```text
qa-api-automation/
├── .github/workflows/api-tests.yml
├── collections/
│   └── ecommerce.postman_collection.json
├── docs/portfolio/
├── screenshots/
│   └── test-results.png
├── .gitignore
└── README.md
```

## How to run

### Postman

1. Install [Postman](https://www.postman.com/downloads/).
2. Import `collections/ecommerce.postman_collection.json`.
3. Open the collection's Variables tab and confirm the defaults below.
4. Open the Collection Runner, select all eight requests in their existing order and run one iteration. No environment or external data file is required.
5. Check the results. The expected outcome is 21 passing tests and zero failures or execution errors, assuming the public API and its demo data are available.

| Variable | Default |
| --- | --- |
| `baseUrl` | `https://dummyjson.com` |
| `username` | `emilys` |
| `password` | `emilyspass` |
| `productId` | `1` |
| `invalidProductId` | `99999` |
| `accessToken` | Empty; populated at runtime |
| `userId` | Empty; populated at runtime |

The login credentials are public demonstration fixtures from the [DummyJSON authentication documentation](https://dummyjson.com/docs/auth), not personal credentials. Generated tokens and user IDs should be cleared before re-exporting the collection. Never commit real credentials or session data.

### Newman and GitHub Actions

With Node.js and npm installed, run the same collection from the repository root.

```sh
npx --yes newman@6.2.3 run collections/ecommerce.postman_collection.json
```

The [GitHub Actions workflow](.github/workflows/api-tests.yml) runs Newman on Node.js 24 for pushes, pull requests and manual runs. Both the local and automated tests require access to the public demo API.

## Test execution evidence

The original development collection was run in Postman on 30 November 2026 with these observed results:

| Metric | Result |
| --- | ---: |
| Requests | 8 |
| Passing tests | 21 |
| Failing tests | 0 |
| Execution errors | 0 |
| Average response time | 137 ms |
| Total run duration | 1.981 s |

![Original Postman Collection Runner results](screenshots/test-results.png)

The screenshot records the original run, before the export was cleaned up for portability and the cart checks were extended to every returned cart. Run the published collection again to verify the revised scripts. The timing values are observations, not performance benchmarks.

## Next steps

- Extend coverage to pagination and additional authentication scenarios.

## API documentation

- [Authentication](https://dummyjson.com/docs/auth)
- [Products](https://dummyjson.com/docs/products)
- [Carts](https://dummyjson.com/docs/carts)
