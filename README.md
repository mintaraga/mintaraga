# Hi, I'm Bediyan Mintaraga

**Hands-on Engineering Lead | PHP & Laravel | Fintech Lending & Payments**

Based in Yogyakarta, Indonesia (UTC+7). I have 20+ years of software engineering experience, including 6+ years working in fintech lending. I currently lead a distributed engineering team at GajiCermat while staying hands-on with backend architecture, code reviews, and production troubleshooting.

## What I work on

- Reliable payment and lending systems: disbursement routing, repayment allocation, virtual account integrations, and reconciliation.
- Financial correctness: idempotency, duplicate prevention, safe retries, and auditable transaction flows.
- Distributed and event-driven systems: asynchronous job processing, queue monitoring, and failure recovery.
- Engineering leadership: technical design, mentoring, code review, QA collaboration, and release coordination.

## Technology stack

| Area | Technologies |
| --- | --- |
| Backend | PHP, Laravel, REST APIs |
| Cloud and infrastructure | AWS Lambda, SQS, RDS, S3, Laravel Vapor |
| Data and caching | MySQL, Redis |
| Quality and delivery | PHPUnit, Pest, Git, CI/CD |

## Engineering principles

I prioritize correctness, simplicity, observability, and maintainability. In financial systems, reliable outcomes matter more than unnecessary architectural complexity.

## Featured technical project

### [Payment Webhook Service](https://github.com/mintaraga/payment-webhook-service)

[![Tests](https://github.com/mintaraga/payment-webhook-service/actions/workflows/tests.yml/badge.svg)](https://github.com/mintaraga/payment-webhook-service/actions/workflows/tests.yml)

An independent Laravel 12 reference implementation of authenticated, idempotent payment webhook ingestion. It demonstrates:

- Raw-body HMAC verification, timestamp validation, and fail-closed request handling.
- Database-enforced event and payment uniqueness, transactional rollback, and replay/conflict handling.
- Integer minor-unit amounts and automated feature tests across SQLite and PostgreSQL.

[Architecture, API examples, and design trade-offs](https://github.com/mintaraga/payment-webhook-service#readme) · [CI runs](https://github.com/mintaraga/payment-webhook-service/actions)

Most of my professional work is in private repositories. This independent demo uses a fictional webhook contract and synthetic data; it is not a production integration and contains no employer source code or real provider credentials.

## Connect

[LinkedIn](https://www.linkedin.com/in/mintaraga)

