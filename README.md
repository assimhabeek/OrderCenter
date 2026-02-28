🧾 Orders Center

A Shopify App for Advanced Order Pre-Processing

Orders Center is a Shopify app that introduces a programmable logic layer between order creation and fulfillment.

It enables merchants to validate, enrich, route, or block orders before they move further into operational workflows.

Built with Angular (admin interface) and PHP (processing engine).

🎯 Why It Exists

Shopify processes orders instantly.

But growing businesses often require:

Risk validation

B2B approval workflows

Custom tagging logic

ERP / WMS pre-validation

Operational safeguards

Orders Center acts as a controlled interception layer using Shopify webhooks and secure API integrations.

⚙️ Core Features

🔔 Real-time order interception (orders/create, orders/paid)

🧠 Rule-based validation engine

🏷 Automatic tagging & metadata enrichment

🚫 Conditional order blocking / hold logic

🔄 External API integrations

📊 Processing logs & audit history

🛡 HMAC webhook verification

🏗 Architecture
Frontend (Embedded Admin UI)

Angular SPA

Embedded inside Shopify Admin

Rule configuration dashboard

Order monitoring & logs

Settings management

Backend (Processing Engine)

PHP-based service

Webhook verification & authentication

Rule evaluation engine

External API orchestration

Database persistence

Optional queue-based processing

🔌 Shopify Integration

OAuth authentication flow

Webhook subscriptions

Shopify Admin API integration

Orders are intercepted, validated, and optionally modified before operational workflows continue.

🔄 CI/CD with GitHub Actions

This repository uses GitHub Actions for automated workflows:

✅ Frontend build validation

✅ Backend dependency checks

✅ Linting & static analysis

✅ Automated test execution

✅ Deployment pipeline (staging/production)

Example Workflow

On pull request:

Install dependencies

Run Angular build

Run PHP tests

Run linters

On merge to main:

Build production assets

Run full test suite

Deploy to server

CI ensures stability before every release.
