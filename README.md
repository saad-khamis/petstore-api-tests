# Petstore API Tests

[![API tests](https://github.com/saad-khamis/petstore-api-tests/actions/workflows/api-tests.yml/badge.svg)](https://github.com/saad-khamis/petstore-api-tests/actions/workflows/api-tests.yml)

Automated API tests for the [Swagger Petstore](https://github.com/swagger-api/swagger-petstore), a demo API for a pet shop. The tests are written in Postman, run from the command line with Newman, and run on GitHub Actions on every push.

## What is tested

| Suite | Requests | Checks | Expected result |
|---|---|---|---|
| Regression | 37 | 56 | All pass |
| Known issues | 6 | 6 | All fail, one per documented bug |

**Regression** covers three areas:

- **Pets:** create, read, update, search and delete, plus ten requests with invalid input
- **Store orders:** inventory, place, read and delete an order, plus invalid input
- **Users:** create, read, update and delete a user, log in and log out

The tests check status codes, response data, the Pet schema, and that a change was really saved by reading the data again.

**Known issues** holds six cases where the API does not do what its documentation says. For example, login accepts any password. See the [bug reports](docs/bug-reports.md).

## How to run it

You need Docker and Node.js 22.

```bash
npm ci
npm run server:start
npm test
npm run test:known-issues
npm run server:stop
```

HTML reports are saved in `reports/`. You can also import the files from `collections/` and `environments/` into Postman.

## Design choices

- **Own server:** the tests run against the official Petstore image in Docker, not the public demo site, where anyone can change the data.
- **Pinned version:** the image is fixed to one version, so a failing test points to a real change.
- **Fresh data:** every run creates its own ids and username, so runs do not affect each other.
- **Separate known issues:** documented bugs do not hide a new failure in the regression suite.

## Author

Saad Khamis: [portfolio](https://saad-khamis.github.io), [LinkedIn](https://www.linkedin.com/in/saad-khamis)
