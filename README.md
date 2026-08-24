# Legalize CRM

> Portfolio case study for a private, AI-assisted Django CRM. The commercial source code is not published in this repository.

## Overview

Legalize is a CRM for teams that manage client legalisation cases, documents, appointments, payments, and multilingual communication. The project began as an engineering thesis and grew into a production-oriented learning project based on real workflow requirements.

## The problem

Legalisation work involves many connected processes:

- client and employee roles
- case stages and document requirements
- expiring documents and reminders
- appointments and payments
- official letters requiring OCR
- multilingual communication
- sensitive personal data

The goal of Legalize is to keep these processes in one system and make case progress easier to understand and manage.

## Main capabilities

- Client, employee, and role-based workflows
- Case stages and document tracking
- OCR-assisted extraction from official documents
- Expiry reminders and idempotent email notifications
- Appointment and payment management
- Polish, English, and Russian localisation
- Security controls for sensitive fields
- Deployment, backup, and retention workflows

## My role and AI usage

This is an AI-assisted project. I use AI tools extensively for implementation.

My own responsibilities include:

- defining product requirements and business workflows
- deciding how features should behave
- integrating generated changes into the existing system
- running tests and debugging failures
- validating user flows
- writing and reviewing documentation
- configuring and monitoring deployment
- gradually learning the generated architecture and code

I am currently focused on becoming more independent in Python backend development and understanding each major part of the system.

## System overview

```mermaid
flowchart LR
    U[Employees and clients] --> W[Django web application]
    W --> P[(PostgreSQL)]
    W --> R[(Redis)]
    W --> O[OCR processing]
    W --> E[Email and reminders]
    W --> S[Document storage]
    W --> D[Railway deployment]
```

## Technologies present in the codebase

These are technologies used by the project, not a claim of independent proficiency in all of them:

- Python and Django
- PostgreSQL and Redis
- pytest
- Tesseract OCR
- Docker
- Railway
- HTML, CSS, and JavaScript
- S3-compatible storage options

## Quality and safety work

The project includes automated tests, encrypted sensitive fields, role-based permissions, rate limiting, CSRF and HSTS configuration, environment-based settings, deployment checks, backup workflows, and data-retention tools.

## Screenshots and demo

Screenshots and a restricted demo will be added using synthetic data only. No client or company data will be published.

## Source code and commercial status

The main source repository remains private because the project may become a commercial product. This repository contains portfolio documentation only. No source-code licence is granted here.

## Contact

- [GitHub profile](https://github.com/Imper4ik)
- [LinkedIn](https://www.linkedin.com/in/mikitabutouski/)
