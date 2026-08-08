# Design Doc: Usage Metering & Billing Engine

## Problem

SaaS products need to answer three questions for every customer: how much have they used, what does it cost, and have they hit their plan limit. This service answers all three, safely under retries and concurrent requests, using Stripe test mode to keep plans in sync with actual subscriptions.

## Data model

**tenants**
- id (uuid, pk)
- name (text)
- stripe_customer_id (text, nullable)
- created_at (timestamp)

**plans**
- id (uuid, pk)
- name (text) ? "free" or "pro"
- api_call_limit (integer)
- ai_token_limit (integer)
- price_cents (integer)

**subscriptions**
- id (uuid, pk)
- tenant_id (fk -> tenants)
- plan_id (fk -> plans)
- stripe_subscription_id (text, nullable)
- status (text) ? active / canceled / past_due
- created_at (timestamp)
- updated_at (timestamp)

**usage_events**
- id (uuid, pk)
- tenant_id (fk -> tenants)
- type (text) ? "api_call" or "ai_tokens"
- quantity (integer)
- idempotency_key (text, unique per tenant)
- created_at (timestamp)

**processed_webhook_events**
- id (uuid, pk)
- stripe_event_id (text, unique)
- processed_at (timestamp)

## API surface

POST   /usage              record a usage event (idempotency key required)
GET    /usage               rollup: used / limit / cost, per tenant
POST   /generate             dummy billable endpoint: records usage, checks quota, returns 200 or 429/402
POST   /billing/checkout     creates a Stripe Checkout session for a plan upgrade
POST   /webhooks/stripe      Stripe webhook receiver, signature-verified, idempotent

## Layer sketch

HTTP layer (FastAPI routes)
   -> Service layer (MeterService, QuotaService, CostService, BillingService)
      -> Repository layer (SQL queries against Postgres, one file per table)
         -> Postgres (Docker)

Stripe touches only BillingService. Swapping Stripe for another provider later would only mean rewriting that one service, not the routes or the metering logic.

## Non-goal

This capstone will not implement invoicing, proration, or overage billing. Those are explicitly listed as stretch goals in the brief and are out of scope for the core build.
