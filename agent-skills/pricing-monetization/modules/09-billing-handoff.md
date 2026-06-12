# Module I: Billing/Processor Handoff Skill

## Purpose
Identify when Stripe, Paddle, RevenueCat, App Store Connect, Google Play Billing, or other billing/payment systems are needed. Recommend invoking separate billing integration/configuration skills. Generate structured handoff notes for those skills.

> ⚠️ **This module does NOT configure billing systems directly.** It prepares the handoff package.

## When to Invoke
After Module H (Implementation Mapping) is complete, or when the approved plan requires payment processing setup.

## Required Inputs
- Approved monetization plan (from Phase 5)
- Implementation mapping artifacts (from Module H)
- App platform (web, iOS, Android, cross-platform)

## Optional Inputs
- User's preferred billing provider (if any)
- Existing billing account information
- Geographic/regional requirements

## Billing Provider Selection Guide

| Provider | Best For | Key Strengths |
|----------|----------|---------------|
| **Stripe** | Web SaaS, marketplaces, custom billing | Most flexible, great API, global |
| **Paddle** | SaaS, software downloads | Handles tax compliance, global payments |
| **RevenueCat** | Mobile apps (iOS + Android) | Unified subscription management, cross-platform |
| **App Store Connect** | iOS/macOS apps | Required for in-app purchases, built-in |
| **Google Play Billing** | Android apps | Required for in-app purchases, built-in |
| **LemonSqueezy** | Digital products, creators | Simple setup, handles taxes |
| **Chargebee** | Enterprise SaaS | Advanced billing logic, dunning management |
| **Baremetrics** | Analytics on top of billing | Subscription analytics (pairs with Stripe/Paddle) |

### Selection Decision Tree

```
Is the app primarily mobile (iOS/Android)?
├── Yes → Use RevenueCat (cross-platform) or native App Store/Google Play
│   ├── iOS only → App Store Connect
│   ├── Android only → Google Play Billing
│   └── Both → RevenueCat
│
└── No → Is it a web SaaS or digital product?
    ├── SaaS with custom billing logic → Stripe
    ├── SaaS with global tax concerns → Paddle
    ├── Digital products / creator tools → LemonSqueezy
    ├── Enterprise with complex billing → Chargebee
    └── Uncertain → Stripe (most flexible default)
```

## Handoff Package Structure

### 1. Billing Setup Requirements

```
BILLING SETUP REQUIREMENTS
==========================

Provider: [Stripe | Paddle | RevenueCat | etc.]
App Platform: [Web | iOS | Android | Cross-platform]
Integration Type: [Subscription | One-time | Usage-based | Hybrid]

Products to Create:
- Product: [Name]
  - Price: [Monthly] $X.XX
  - Price: [Annual] $X.XX
  - Trial Period: [X days]
  - Features: [List of entitlements]

- Product: [Name]
  - Price: [Monthly] $X.XX
  - Price: [Annual] $X.XX
  - Trial Period: [X days]
  - Features: [List of entitlements]

Webhook Events to Configure:
- customer.subscription.created
- customer.subscription.updated
- customer.subscription.deleted
- invoice.payment_succeeded
- invoice.payment_failed
- customer.updated

Required Configuration:
- Tax settings (auto-calculate by region)
- Currency (USD, EUR, GBP, etc.)
- Dunning management (failed payment retries)
- Proration settings (mid-cycle changes)
- Free trial configuration
- Coupon/discount setup
```

### 2. Entitlement Sync Strategy

```
ENTITLEMENT SYNC STRATEGY
=========================

How billing events map to app user states:

Billing Event → App State Transition
─────────────────────────────────────
subscription.created → user.tier = [tier], user.status = "active"
subscription.updated → user.tier = [new tier], user.status = "active"
subscription.deleted → user.tier = "free", user.status = "cancelled"
invoice.payment_failed → user.status = "past_due", trigger dunning flow
trial.started → user.tier = [trial tier], user.status = "trialing"
trial.ended → user.status = "free" OR "active" (based on conversion)
```

### 3. Integration Checklist

```
BILLING INTEGRATION CHECKLIST
==============================

[ ] Create billing provider account
[ ] Set up products and pricing
[ ] Configure webhooks
[ ] Set up tax calculation
[ ] Configure dunning management
[ ] Set up test mode and test cards
[ ] Implement subscription creation flow
[ ] Implement subscription management (upgrade/downgrade/cancel)
[ ] Implement webhook handlers
[ ] Implement entitlement sync
[ ] Implement billing status display in app
[ ] Test all flows in sandbox mode
[ ] Configure analytics events for billing funnel
[ ] Set up production mode
[ ] Configure legal terms and refund policy
```

## Output Schema

```json
{
  "billing_handoff": {
    "recommended_provider": "string",
    "alternatives": ["string"],
    "rationale": "string",
    "products_to_create": [
      {
        "name": "string",
        "tier": "string",
        "monthly_price": "number or null",
        "annual_price": "number or null",
        "trial_days": "number or null",
        "features": ["string"],
        "usage_limits": "object or null"
      }
    ],
    "webhook_events": ["string"],
    "entitlement_sync_strategy": {
      "mapping": [
        {
          "billing_event": "string",
          "app_state_transition": "string"
        }
      ]
    },
    "integration_checklist": ["string"],
    "related_skill_to_invoke": "string (e.g., 'stripe-setup', 'paddle-integration', 'revenuecat-config')"
  }
}
```

## Dependencies / Related Skills
- Module H: Implementation Mapping (provides entitlements and pricing)
- Module J: Skill Bank Connector (searches for billing integration skills)
- External billing skills (Stripe, Paddle, RevenueCat, etc.)

## Failure / Fallback Behavior
| Scenario | Fallback |
|----------|----------|
| No billing skill available | Generate manual setup instructions with detailed checklist |
| User has existing billing setup | Adapt handoff to integrate with existing configuration |
| Multiple billing providers needed | Generate separate handoff packages for each |
| User wants to defer billing setup | Store handoff package for later; proceed with non-billing artifacts |

## Example Usage
### Scenario: AI Writing Assistant — Billing Handoff

**Recommended Provider**: Stripe (web SaaS)
**Alternatives**: Paddle (if global tax compliance needed)

**Products to Create**:
- Pro Monthly: $14/mo, 7-day trial, entitlements: unlimited words, all templates, history
- Pro Annual: $120/yr (save 14%), 7-day trial, same entitlements
- Business Monthly: $29/mo, 14-day trial, entitlements: everything in Pro + team workspace, analytics, API
- Business Annual: $276/yr (save 21%), 14-day trial, same entitlements

**Webhook Events**: subscription lifecycle, invoice events, customer updates

**Entitlement Sync**: Map Stripe subscription states to app tier assignments via the entitlement matrix from Module H

**Integration Checklist**: Full 15-item checklist provided

**Related Skill**: Invoke "stripe-subscription-setup" skill if available
