# Module L: Dynamic Pricing Iteration Protocol

## Purpose
Enable agents to continuously monitor and adjust pricing based on real user signals, market changes, and product evolution. Pricing is never set once — it requires systematic iteration based on actual data.

## When to Invoke
- After initial pricing launch (first review at 30 days)
- On a regular cadence thereafter (monthly for first quarter, quarterly after)
- When significant product changes occur
- When market conditions shift (new competitors, economic changes)
- When user signals indicate pricing issues (high churn, low conversion)

## Required Inputs
- Current pricing structure (all tiers, prices, billing cadences)
- Minimum 30 days of user behavior data
- Current conversion and churn metrics
- Any recent product changes or competitor moves

## Signal Monitoring Dashboard

The agent should track these signals continuously and trigger adjustments when thresholds are crossed:

### Conversion Signals

| Signal | Healthy Range | Warning Zone | Danger Zone | Action |
|--------|--------------|--------------|-------------|--------|
| **Visitor → Signup Rate** | 8–15% | 4–8% | <4% | Improve landing page, reduce friction |
| **Signup → Activation Rate** | 60–80% | 40–60% | <40% | Fix onboarding; improve time-to-value |
| **Activation → Trial Start** | 20–40% | 10–20% | <10% | Add trial prompts; improve value demonstration |
| **Trial → Paid Conversion** | 15–35% | 8–15% | <8% | Extend trial; improve trial experience; adjust pricing |
| **Free → Paid Conversion** | 2–8% | 1–2% | <1% | Restructure free tier; enhance paid value; improve upgrade prompts |

### Retention Signals

| Signal | Healthy Range | Warning Zone | Danger Zone | Action |
|--------|--------------|--------------|-------------|--------|
| **Monthly Churn Rate** | <5% | 5–8% | >8% | Investigate cancellation reasons; improve value |
| **Annual Churn Rate** | <15% | 15–25% | >25% | Review annual value proposition; add retention features |
| **Revenue Churn (Net)** | Negative (growth) | 0–5% | >5% | Urgent: losing more revenue than gaining |
| **Upgrade Rate (monthly)** | 3–8% | 1–3% | <1% | Improve tier differentiation; add upgrade prompts |
| **Downgrade Rate (monthly)** | <2% | 2–5% | >5% | Investigate; consider pricing adjustment |

### Revenue Signals

| Signal | Healthy Range | Warning Zone | Danger Zone | Action |
|--------|--------------|--------------|-------------|--------|
| **ARPU (Average Revenue Per User)** | Growing or stable | Declining <5%/mo | Declining >5%/mo | Review pricing; add upsell opportunities |
| **LTV:CAC Ratio** | 3:1 or higher | 2:1 to 3:1 | <2:1 | Reduce acquisition cost or increase LTV |
| **Payback Period** | <12 months | 12–18 months | >18 months | Reduce CAC; improve early conversion |
| **Annual Plan Adoption** | 30–60% of paid | 15–30% | <15% | Increase annual discount; improve annual value prop |

## Iteration Cadence

| Phase | Duration | Review Frequency | Focus |
|-------|----------|------------------|-------|
| **Launch** | Month 1–3 | Weekly monitoring, monthly adjustments | Find baseline; fix obvious issues |
| **Growth** | Month 4–6 | Monthly monitoring, quarterly adjustments | Optimize tier structure; test price elasticity |
| **Maturity** | Month 7–12 | Quarterly monitoring, bi-annual adjustments | Fine-tune pricing; test annual discounts |
| **Established** | Month 12+ | Bi-annual reviews | Market positioning; competitive response |

## Price Adjustment Decision Tree

```
START: Review pricing signals (minimum 30 days of data)
│
├─ Are conversion rates within healthy range?
│  │
│  ├─ YES (all metrics healthy)
│  │  ├─ Check: Is ARPU growing?
│  │  │  ├─ YES → Consider gradual price increase (5-10%)
│  │  │  └─ NO → Maintain current pricing; optimize elsewhere
│  │  │
│  │  └─ Check: Is churn increasing?
│  │     ├─ YES → Investigate root cause before any changes
│  │     └─ NO → Continue monitoring
│  │
│  └─ NO (one or more metrics in warning or danger zone)
│     │
│     ├─ Which metric is off?
│     │  │
│     │  ├─ Visitor → Signup < 4%
│     │  │  → Problem: Top-of-funnel friction, not pricing
│     │  │  → Fix: Improve landing page, reduce signup friction
│     │  │  → Do NOT change pricing yet
│     │  │
│     │  ├─ Signup → Activation < 40%
│     │  │  → Problem: Onboarding failure, not pricing
│     │  │  → Fix: Improve onboarding flow, reduce time-to-value
│     │  │  → Do NOT change pricing yet
│     │  │
│     │  ├─ Trial → Paid < 8%
│     │  │  → Problem: Trial experience or price too high
│     │  │  → Step 1: Check trial engagement (are users using it?)
│     │  │  → Step 2: If engagement is high but conversion low → Price too high
│     │  │  → Step 3: If engagement is low → Trial experience issue
│     │  │  → Action: Adjust based on root cause
│     │  │
│     │  ├─ Free → Paid < 1%
│     │  │  → Problem: Free tier too generous or paid not compelling
│     │  │  → Step 1: Check what free users are doing (usage patterns)
│     │  │  → Step 2: If free users hit limits often → Free tier may be too restrictive
│     │  │  → Step 3: If free users never hit limits → Free tier too generous
│     │  │  → Action: Restructure free tier limits and paid value proposition
│     │  │
│     │  ├─ Monthly Churn > 8%
│     │  │  → Problem: Retention issue, possibly pricing-related
│     │  │  → Step 1: Analyze cancellation reasons (survey departing users)
│     │  │  → Step 2: If "too expensive" is top reason → Price may be too high
│     │  │  → Step 3: If "not using enough" → Usage issue, not pricing
│     │  │  → Step 4: If "found better alternative" → Competitive issue
│     │  │  → Action: Address root cause; consider save offers
│     │  │
│     │  ├─ Upgrade Rate < 1%
│     │  │  → Problem: Tier differentiation unclear
│     │  │  → Step 1: Check if users are requesting premium features
│     │  │  → Step 2: If yes but not upgrading → Price gap too large
│     │  │  → Step 3: If no → Premium features not compelling
│     │  │  → Action: Restructure tiers or improve premium value
│     │  │
│     │  └─ Downgrade Rate > 5%
│     │     → Problem: Current tier not delivering expected value
│     │     → Step 1: Analyze which tier users are downgrading from/to
│     │     → Step 2: Check if downgraded users stay or churn
│     │     → Step 3: If they stay → Price may have been too high for value
│     │     → Step 4: If they churn → Downgrade was a step toward leaving
│     │     → Action: Adjust tier pricing or features
│     │
│     └─ After fixing root cause: Re-test in 30 days
│
└─ Are external factors changing?
   ├─ Major competitor changed pricing
   │  → Analyze impact on your positioning
   │  → Consider matching, differentiating, or ignoring
   │
   ├─ New entrant disrupting with lower price
   │  → Assess if their product quality justifies comparison
   │  → If yes: Consider price adjustment or value improvement
   │  → If no: Maintain pricing; emphasize quality difference
   │
   ├─ Economic conditions changing
   │  → Recession: Consider more flexible pricing, payment plans
   │  → Growth: Opportunity to test higher prices
   │
   └─ Product achieving major milestone
      → New feature launch: Can justify price increase
      → 10k+ users: Consider tiered pricing adjustments
      → Brand recognition growing: Gradual price increases possible
```

## A/B Testing Protocol for Price Changes

```
PRICE CHANGE EXPERIMENT TEMPLATE
=================================

Experiment Name: [Descriptive name]
Date Range: [Start date] to [End date] (minimum 30 days)

Hypothesis:
"Changing [specific element] from [current] to [proposed] will
[expected outcome] because [reasoning]."

Variables:
- Control: [Current pricing structure]
- Variant A: [Proposed change #1]
- Variant B: [Proposed change #2] (optional)

Test Population:
- Who: [New users only / Existing users / All users]
- Size: [Minimum 100 conversions per variant for statistical significance]
- Split: [50/50 / 70/30 / other]
- Randomization: [User-level / Session-level]

Metrics to Track:
- Primary: [Conversion rate / Revenue per user / Trial-to-paid rate]
- Secondary: [Churn rate / Upgrade rate / Downgrade rate]
- Guardrail: [Support tickets / Negative feedback / Cancellation rate]

Success Criteria:
- Statistical significance: p < 0.05
- Minimum effect size: [X% improvement in primary metric]
- No negative impact on guardrail metrics

Decision Rules:
- If Variant A beats Control on primary metric with p < 0.05 → Adopt
- If no significant difference → Inconclusive; run longer or test different change
- If Variant A is worse → Reject; investigate why

Rollout Plan (if successful):
1. 5% of traffic for 1 week (monitor for issues)
2. 20% of traffic for 2 weeks (confirm results)
3. 50% of traffic for 2 weeks (scale safely)
4. 100% of traffic (full rollout)

Rollback Plan (if issues detected):
- Immediate rollback if: Primary metric drops >10% OR guardrail metric degrades
- Gradual rollback: 100% → 50% → 20% → 5% → 0%
- Communication: Notify affected users if pricing changes impact them
```

## Market Shift Response Protocol

Trigger immediate pricing review when:

| Event | Response Time | Action |
|-------|---------------|--------|
| Major competitor changes pricing | Within 7 days | Analyze impact; decide: match, differentiate, or ignore |
| New entrant with significantly lower price | Within 14 days | Assess quality difference; adjust positioning if needed |
| Economic downturn or recession signals | Within 30 days | Consider more flexible pricing; add payment plan options |
| Product achieves 10k+ active users | Within 30 days | Test gradual price increases; add premium tier if not present |
| User feedback consistently mentions pricing | Within 14 days | Investigate specific complaints; adjust accordingly |
| Regulatory changes affecting pricing | Immediately | Ensure compliance; communicate changes to users |

## Output Schema

```json
{
  "pricing_iteration": {
    "review_date": "YYYY-MM-DD",
    "days_since_last_review": "number",
    "current_metrics": {
      "visitor_to_signup_rate": "percentage",
      "signup_to_activation_rate": "percentage",
      "activation_to_trial_rate": "percentage",
      "trial_to_paid_rate": "percentage",
      "free_to_paid_rate": "percentage",
      "monthly_churn_rate": "percentage",
      "annual_churn_rate": "percentage",
      "revenue_churn_net": "percentage",
      "upgrade_rate_monthly": "percentage",
      "downgrade_rate_monthly": "percentage",
      "arpu": "number",
      "ltv_cac_ratio": "number",
      "payback_period_months": "number",
      "annual_plan_adoption": "percentage"
    },
    "signals_triggered": [
      {
        "signal": "string",
        "current_value": "number",
        "healthy_range": "string",
        "status": "healthy | warning | danger",
        "recommended_action": "string"
      }
    ],
    "external_factors": ["string"],
    "recommended_changes": [
      {
        "change": "string",
        "reason": "string",
        "expected_impact": "string",
        "risk_level": "low | medium | high",
        "implementation_timeline": "string",
        "requires_ab_test": "boolean"
      }
    ],
    "next_review_date": "YYYY-MM-DD",
    "confidence_in_recommendations": "high | medium | low"
  }
}
```

## Dependencies / Related Skills
- Module G: Experimentation & Optimization (for A/B testing framework)
- Module F: Churn, Retention, and Conversion Strategy (for churn analysis)
- Module B: Competitor Pricing Research (for market shift analysis)

## Failure / Fallback Behavior

| Scenario | Fallback |
|----------|----------|
| Less than 30 days of data | Use industry benchmarks; flag low confidence; recommend waiting |
| Conflicting signals (e.g., high conversion but high churn) | Investigate root cause; prioritize retention over acquisition |
| External market disruption | Pause planned increases; reassess positioning before acting |
| Cannot determine root cause of metric issue | Run targeted user surveys; analyze user behavior data |
| User requests pricing change without data | Explain why data is needed; provide industry benchmarks as starting point |

## Example Usage

### Scenario: 60 Days After Launch — Pricing Review

**Current Metrics**:
- Visitor → Signup: 6.2% (Warning zone)
- Signup → Activation: 45% (Warning zone)
- Trial → Paid: 8.5% (Warning zone)
- Free → Paid: 1.2% (Danger zone)
- Monthly Churn: 6.8% (Warning zone)
- ARPU: $7.50
- LTV:CAC: 1.8:1 (Warning zone)

**Signals Triggered**:
1. Signup → Activation < 60% → Onboarding issue, not pricing
2. Free → Paid < 2% → Free tier may be too generous or paid not compelling
3. LTV:CAC < 2:1 → Need to increase LTV or reduce CAC

**Root Cause Analysis**:
- Onboarding friction: Users signing up but not completing first action
- Free tier generosity: Users getting enough value from free tier to not upgrade
- Trial experience: Users starting trial but not engaging deeply

**Recommended Changes**:
1. **Fix onboarding first** (not a pricing change)
   - Add interactive tutorial
   - Reduce time-to-value to <60 seconds
   - Expected impact: +15-20% activation rate

2. **Restructure free tier limits** (after onboarding fix)
   - Reduce free tier from 5,000 to 3,000 words/month
   - Add 1-2 premium features to free tier as teaser
   - Expected impact: +0.5-1% free-to-paid rate

3. **Improve trial experience** (concurrent with onboarding)
   - Add guided trial tasks
   - Send usage milestone emails during trial
   - Expected impact: +5-10% trial-to-paid rate

**Next Review**: 30 days after implementing changes

**Confidence**: Medium (60 days of data, but onboarding issue may be masking true pricing signals)
