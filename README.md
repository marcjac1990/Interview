Welcome! This assignment has two independent tasks that assess different skills:
debugging a flaky test, and implementing a full-stack integration test suite
from scratch. Both use *Java 17, Maven, JUnit 5, and Playwright for Java*.

This assignment is provided as a zip file. Extract it and open the resulting
folder — the two tasks are the subfolders described below.


## Tasks

### [`01-debugging-challenge`](./01-debugging-challenge) — Fix a flaky test

A CI/CD pipeline test fails intermittently (~40% of the time). The dev team
claims "the code is fine, it's probably a test problem." Your job: investigate
using the provided logs and screenshot, find the root cause(s), and fix the
test. See [`01-debugging-challenge/README.md`](./01-debugging-challenge/README.md).

### [`02-full-stack-integration`](./02-full-stack-integration) — Build an integration test suite

An e-commerce promo-code flow spans an API, a UI, and a PostgreSQL database.
The project ships with a Node.js API, a static UI, a Postgres schema, and Java
test skeletons where every method throws UnsupportedOperationException. Your
job: implement the unimplemented methods.

## Submission

Push your solution to your own public repository and share the link.
