# Module F: Churn, Retention, and Conversion Strategy Skill

## Purpose
Assess how the pricing structure may impact activation, conversion, retention, downgrades, and churn. Propose tactics to reduce pricing-related churn. Recommend structures that help move users from browse → sign-in → active user → trial → paid.

## When to Invoke
After Module E (Paywall Design Strategy) during Phase 4 (Plan Generation). Also useful when reviewing retention metrics or planning win-back campaigns.

## Required Inputs
- Pricing model and tier design (from Modules A, C, D)
- Paywall strategy (from Module E)
- User's optimization goal (growth vs. revenue vs. retention)

## Optional Inputs
- Existing churn or conversion data
- Known friction points in the current funnel
- Cancellation reasons (if available)

## Churn Risk Assessment by Pricing Model

| Model | Churn Risk Level | Primary Risk Factors | Mitigation Strategies |
|-------|------------------|----------------------|----------------------|
| **Free tier only (no paid)** | N/A (no churn, no revenue) | No monetization | Add paid tier with meaningful differentiation |
| **Freemium** | 🟡 Medium | Free tier too generous; no reason to upgrade | Cap free tier at "experience value" level, not "complete workflow" |
| **Free trial** | 🟡 Medium | Trial too short; no credit card → low conversion urgency | 7–14 day trial; send usage milestone emails during trial |
| **Monthly subscription** | 🔴 High | Easy to cancel; no commitment; price shocks at renewal | Annual discount; show value before renewal; win-back offers |
| **Annual subscription** | 🟢 Low | Upfront commitment; higher bar to buy | Offer annual with monthly option; 30-day money-back guarantee |
| **Usage-based** | 🟡 Medium | Unpredictable bills → sticker shock | Usage alerts at 50%, 80%, 100%; budget caps; predictability tools |
| **One-time purchase** | 🟢 Low (but no recurring) | No ongoing revenue; users expect lifetime support | Offer "Pro 2.0" upgrade path; companion subscription for updates |
| **Hybrid** | Variable | Complexity → confusion → churn | Simplify messaging; clear upgrade paths |

## Conversion Funnel: Visitor → Paid

### Stage-by-Stage Strategy

| Stage | Goal | Key Tactics |
|-------|------|-------------|
| **Visitor** | Awareness of value | Landing page with clear value prop; pricing page visible; social proof |
| **Sign-up** | Low-friction entry | Email-only signup; no credit card; immediate access to core value |
| **Activation** | First meaningful action | Onboarding that leads to "aha moment" within 60 seconds |
| **Engagement** | Repeated usage | Usage milestones; progress indicators; feature discovery prompts |
| **Trial** | Experience premium value | Free trial of paid features; no artificial limits during trial |
| **Conversion** | Upgrade to paid | Timed prompts; value reminders; limited-time trial discount |
| **Retention** | Ongoing value realization | Regular value reports; usage summaries; proactive support |

### Conversion Friction Points

| Friction | Impact | Fix |
|----------|--------|-----|
| Credit card required for trial | -30–50% trial starts | Remove card requirement; use email-only trial |
| Too many pricing options | -15–25% conversion | Limit to 3 tiers; highlight recommended option |
| Unclear feature differentiation | -20–30% conversion | Clear comparison table; "What you get" bullet points |
| No annual discount shown | -10–15% annual conversion | Show annual savings prominently with badge |
| Hidden fees at checkout | -40–60% conversion | Transparent pricing; no surprise charges |
| Complex cancellation | Short-term retention boost, long-term trust damage | Easy cancellation + save offer = better long-term retention |

## Retention-Sensitive Pricing Tactics

### 1. Graceful Downgrade Paths

Instead of forcing users to cancel, offer:
- Downgrade to a lower tier (keep some features)
- Pause subscription (reactivate later)
- Reduced-rate annual plan (commit to 6 months at lower rate)

### 2. Save Offers at Cancellation

When a user initiates cancellation:
- Ask why (feedback collection)
- Offer a targeted save (discount, extended trial, feature unlock)
- Make cancellation easy (don't force calls or long forms)
- Offer a "pause" alternative to full cancellation

### 3. Pricing Psychology That Improves Retention

| Tactic | Effect | Risk |
|--------|--------|------|
| **Annual discount** | Locks in revenue; reduces monthly churn decisions | Higher upfront commitment may reduce signups |
| **Grandfathering** | Existing users keep old price after increases | Revenue impact; complexity in billing |
| **Loyalty pricing** | Discount after X months of continuous subscription | May delay upgrade if users wait for loyalty price |
| **Usage-based alerts** | Warn before overage charges | Can cause anxiety if not done gently |
| **Price increase transparency** | Notify 30+ days in advance with justification | Some users will leave; better than surprises |

### 4. Feature Gating Mistakes to Avoid

| Mistake | Consequence | Fix |
|---------|-------------|-----|
| Gating core value behind paywall | Users never experience reason to pay | Give enough free value to prove worth |
| Gating too many features | Free tier feels useless | Cap usage, not core functionality |
| Inconsistent gating across tiers | Confusion and frustration | Clear entitlement matrix; test thoroughly |
| Gating features users don't want | No upgrade incentive | Research which features users actually value |

### 5. Onboarding-to-Paid Transition

| Best Practice | Description |
|---------------|-------------|
| **Time-to-value < 60 seconds** | Users should experience core value quickly |
| **Progressive disclosure** | Show free features first, premium features later |
| **Milestone-based prompts** | Trigger upgrade prompts at meaningful moments |
| **Usage-driven urgency** | Show remaining free usage, not just time |
| **Social proof at conversion moment** | "X writers upgraded this week" |
| **No surprise billing** | Be transparent about what happens after trial |

## Retention/Churn Diagnostic Checklist

Rate each item from 1 (weak) to 5 (strong):

- [ ] Free tier allows users to experience real value
- [ ] Paywall appears after value demonstration, not before
- [ ] Trial length is sufficient to form a habit (7–14 days)
- [ ] Trial does not require credit card (or offers compelling reason to provide one)
- [ ] Upgrade prompts are tied to user milestones, not arbitrary timing
- [ ] Pricing page is clear and comparison-friendly
- [ ] Annual option is presented with clear savings
- [ ] Cancellation is easy and includes a save offer
- [ ] Downgrade path exists between paid tiers
- [ ] Usage alerts are proactive, not reactive
- [ ] Price increases are communicated transparently
- [ ] Value is reinforced regularly (usage reports, outcomes)

**Score Interpretation**:
- 45–55: Strong retention foundation
- 33–44: Moderate; address weak areas
- 22–32: High churn risk; significant pricing UX issues
- Below 22: Critical; pricing design is actively driving churn

## Output Schema

```json
{
  "churn_retention_strategy": {
    "churn_risk_by_model": {
      "primary_model": "string",
      "risk_level": "low | medium | high",
      "risk_factors": ["string"],
      "mitigation_strategies": ["string"]
    },
    "conversion_funnel_assessment": {
      "visitor_to_signup": "strong | adequate | weak",
      "signup_to_activation": "strong | adequate | weak",
      "activation_to_trial": "strong | adequate | weak",
      "trial_to_paid": "strong | adequate | weak",
      "paid_to_retained": "strong | adequate | weak",
      "friction_points": [
        {
          "stage": "string",
          "issue": "string",
          "impact": "string",
          "fix": "string"
        }
      ]
    },
    "retention_tactics": {
      "downgrade_paths": ["string"],
      "save_offers": ["string"],
      "pricing_psychology": ["string"],
      "feature_gating_warnings": ["string"],
      "onboarding_to_paid": ["string"]
    },
    "diagnostic_score": "number (out of 55)",
    "diagnostic_details": ["string"]
  }
}
```

## Dependencies / Related Skills
- Module E: Paywall Design Strategy (input)
- Module D: Tier Design (input)
- Module G: Experimentation & Optimization (uses churn insights)

## Failure / Fallback Behavior
| Scenario | Fallback |
|----------|----------|
| No churn data available | Use industry benchmarks; flag as estimated |
| User wants aggressive monetization | Warn about churn risk; provide mitigated aggressive plan |
| Free tier is too generous | Recommend usage caps or feature reduction with rationale |
| Trial conversion is poor | Suggest trial length adjustment; credit card vs. no-CC test |

## Example Usage
### Scenario: AI Writing Assistant — Churn/Retention Strategy

**Churn Risk**: Medium (monthly subscription, competitive category)

**Conversion Funnel Assessment**:
- Visitor → Signup: Strong (free tier available)
- Signup → Activation: Adequate (onboarding leads to first generation)
- Activation → Trial: Strong (Pro features demonstrated during use)
- Trial → Paid: Needs improvement (7-day trial may be too short)
- Paid → Retained: Adequate (monthly subscription → easy cancel)

**Friction Points**:
- Trial length: 7 days may not allow enough usage to form habit → Recommend 14 days
- No annual option prominently shown → Add annual discount on pricing page
- No save offer at cancellation → Add pause option and 20% discount for 3 months

**Retention Tactics**:
- Downgrade: Business → Pro → Free (graceful path)
- Save offer: "Pause your subscription for 30 days" + "Stay annual at 30% off"
- Usage alerts: "You've used 80% of your monthly words. Upgrade for 50,000 more."
- Value reinforcement: Weekly "You wrote X words this week" email

**Diagnostic Score**: 38/55 (Moderate — address trial length and save offers)
