# Bug reports

Found while testing the official Petstore container (API version 1.0.29) against its own OpenAPI document. Each one has a test in `collections/known-issues.postman_collection.json`.

The Petstore is a public demo server, so some of these may be deliberate simplifications. They are reported here as differences between what the documentation promises and what the API does.

| ID | Summary | Severity |
|---|---|---|
| BUG-01 | Login accepts any username and password | High |
| BUG-02 | Creating a pet without an id returns 500 | High |
| BUG-03 | A pet can be created without its required name | Medium |
| BUG-04 | A pet can be saved with a status that is not allowed | Medium |
| BUG-05 | Deleting an order that does not exist returns 200 | Low |
| BUG-06 | Deleting a user that does not exist returns 200 | Low |

Base URL for all steps: `http://localhost:8080/api/v3`

## BUG-01: Login accepts any username and password

- **Request:** `GET /user/login?username=user1&password=wrong-password`
- **Expected:** `400`, documented as "Invalid username/password supplied"
- **Actual:** `200` with "Logged in user session: ..."
- **Note:** a username that does not exist, or no credentials at all, also returns `200`.

## BUG-02: Creating a pet without an id returns 500

- **Request:** `POST /pet` with body `{"name": "Rex", "photoUrls": []}`
- **Expected:** the pet is created, because `id` is not a required field, or a `4xx` error that explains the problem
- **Actual:** `500` with "There was an error processing your request"

## BUG-03: A pet can be created without its required name

- **Request:** `POST /pet` with body `{"id": 999000003, "photoUrls": []}`
- **Expected:** `400` or `422`, because `name` is a required field
- **Actual:** `200`, and the pet is saved without a name

## BUG-04: A pet can be saved with a status that is not allowed

- **Request:** `POST /pet` with body `{"id": 999000004, "name": "Rex", "photoUrls": [], "status": "flying"}`
- **Expected:** `400` or `422`, because the allowed values are `available`, `pending` and `sold`
- **Actual:** `200`, and the pet is saved with the status "flying"
- **Note:** `GET /pet/findByStatus?status=flying` does reject the same value with `400`, so the two endpoints disagree.

## BUG-05: Deleting an order that does not exist returns 200

- **Request:** `DELETE /store/order/999999999`
- **Expected:** `404`, documented as "Order not found"
- **Actual:** `200`

## BUG-06: Deleting a user that does not exist returns 200

- **Request:** `DELETE /user/no_such_user`
- **Expected:** `404`, documented as "User not found"
- **Actual:** `200`
