# Module J: Skill Bank Connector

## Purpose
Search for and invoke related skills that may improve pricing, monetization, and conversion outcomes. Identify dependencies, gaps, and opportunities to enhance the monetization strategy through complementary skills.

## When to Invoke
At any point during the workflow when the agent determines that additional expertise would improve outcomes:
- During Phase 2 (Research) — to enhance competitor analysis
- During Phase 4 (Planning) — to refine pricing copy or UX
- During Phase 6 (Implementation) — to set up analytics, A/B testing, or billing

## Required Inputs
- Current stage in workflow
- List of needed capabilities (see below)
- Skill bank or catalog reference (environment-dependent)

## Optional Inputs
- Specific skill names if known
- Skill priority ranking

## Related Skills Catalog

### Tier 1: Core Dependencies (Strongly Recommended)

| Skill | When Needed | What It Adds |
|-------|-------------|--------------|
| **Web Research / Market Research** | Phase 2 (Research) | Live competitor pricing, market trends, category analysis |
| **Competitor Analysis** | Phase 2 (Research) | Structured competitor comparison, SWOT analysis |
| **Billing Provider Integration** | Phase 6 (Implementation) | Actual Stripe/Paddle/RevenueCat setup |
| **Analytics Instrumentation** | Phase 6 (Implementation) | Event tracking setup for pricing funnel measurement |
| **Pricing Copywriting** | Phase 5-6 | Conversion-optimized copy for pricing pages, paywalls, emails |

### Tier 2: Enhancement Skills (Recommended)

| Skill | When Needed | What It Adds |
|-------|-------------|--------------|
| **Onboarding Optimization** | Phase 4-6 | Reduce friction between signup and first value |
| **Retention Analysis** | Phase 4-6 | Cohort analysis, churn prediction, retention modeling |
| **Paywall UX Design** | Phase 5-6 | Visual and interaction design for paywall screens |
| **A/B Testing / Experiment Design** | Phase 4-6 | Statistical rigor for pricing experiments |
| **Customer Segmentation** | Phase 3-4 | Persona-based pricing optimization |
| **Value Proposition Analysis** | Phase 1-3 | Articulate and quantify user-perceived value |
| **Subscription Lifecycle Handling** | Phase 5-6 | Trial management, renewal flows, dunning |
| **Feature Gating / Entitlement Design** | Phase 6 | Technical implementation of tier-based access |

### Tier 3: Specialized Skills (Useful in Context)

| Skill | When Needed | What It Adds |
|-------|-------------|--------------|
| **Discount / Promotions Management** | Phase 4-6 | Campaign design, offer timing, discount strategy |
| **Localization / Geo-Pricing** | Phase 4-6 | Regional pricing, currency adaptation, market-specific tiers |
| **Legal / Compliance Pricing Review** | Phase 5-6 | Pricing display compliance, refund policies, auto-renewal laws |
| **App Store Monetization** | Phase 4-6 | App Store Connect, Google Play billing, review guidelines |
| **Marketplace Monetization** | Phase 3-4 | Commission structures, two-sided pricing, network effects |
| **Usage-Based Metering** | Phase 4-6 | Consumption tracking, billing integration for usage models |

## Skill Invocation Protocol

### Step 1: Identify Needed Skills

Based on the current workflow stage, determine which skills would add value:

```
IF in Phase 2 (Research) AND web research not yet done:
  → Search for "web-research" or "market-research" skill
  → If found, invoke for competitor pricing data
  → If not found, proceed with inferred patterns and label as such

IF in Phase 4 (Planning) AND pricing copy needed:
  → Search for "pricing-copywriting" skill
  → If found, invoke for paywall copy, pricing page text, email sequences
  → If not found, generate copy using frameworks from Module E

IF in Phase 6 (Implementation) AND billing setup needed:
  → Search for "stripe-setup" / "paddle-integration" / "revenuecat-config" skill
  → If found, invoke with handoff package from Module I
  → If not found, generate manual setup instructions
```

### Step 2: Search and Invoke

```
SEARCH_QUERY: "[skill name]"
CONTEXT: Share relevant modules and outputs with the invoked skill
EXPECTATION: Receive structured output that feeds back into the workflow
```

### Step 3: Handle Missing Skills

If a skill is not found:

1. Proceed with the best-effort strategy from this pack
2. Note the missing skill and what it would have added
3. Suggest manual alternatives or external tools
4. Flag the gap for the user to consider addressing later

### Step 4: Integrate Results

Incorporate the invoked skill's output into the appropriate workflow phase. For example:

- Competitor analysis results → Phase 3 (Evaluation)
- Copywriting results → Phase 6 (Implementation Mapping)
- Analytics setup → Phase 6 (Implementation Mapping)
- Billing integration → Phase 6 (Implementation Mapping) + Module I

## Output Schema

```json
{
  "skill_connector": {
    "invoked_skills": [
      {
        "skill_name": "string",
        "invocation_stage": "discovery | research | evaluation | planning | implementation",
        "input_provided": "string",
        "output_received": "string or object",
        "status": "invoked | not_found | deferred"
      }
    ],
    "missing_skills": [
      {
        "skill_name": "string",
        "would_add": "string",
        "manual_alternative": "string",
        "priority": "high | medium | low"
      }
    ],
    "integration_notes": "string"
  }
}
```

## Dependencies

- No hard dependencies (this module connects to other skills)
- Relies on a skill bank or catalog being available in the agent environment
- Falls back to manual generation if skills are not available

## Failure / Fallback Behavior

| Scenario | Fallback |
|----------|----------|
| Skill not found in catalog | Generate best-effort content from this pack's frameworks |
| Skill invocation fails | Note the failure; proceed without it |
| Skill output is insufficient | Supplement with additional analysis from other modules |
| No skill bank available | Use all modules as self-contained; generate everything inline |

## Example Usage

### Scenario: Full Skill Integration for AI Writing Assistant

1. **Phase 2**: Invoke "web-research" → Gets competitor pricing for Jasper, Copy.ai, Writesonic
2. **Phase 3**: Invoke "value-proposition-analysis" → Identifies "speed + quality" as core differentiator
3. **Phase 4**: Invoke "customer-segmentation" → Splits audience into "solo freelancers" and "agencies"
4. **Phase 5**: Invoke "pricing-copywriting" → Generates paywall copy, pricing page text, email sequences
5. **Phase 6**: Invoke "analytics-instrumentation" → Sets up pricing funnel event tracking
6. **Phase 6**: Invoke "stripe-setup" → Configures subscription products and webhooks

If "stripe-setup" is not found:
- Agent generates the Module I handoff package
- User manually sets up Stripe using the checklist
- Agent can still implement all app-side pricing logic and paywalls
