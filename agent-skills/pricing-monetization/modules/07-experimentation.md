# Module G: Experimentation & Optimization Skill

## Purpose
Generate pricing hypotheses, propose A/B tests or staged rollouts, and design experiments for trial length, annual discounting, tier count, paywall placement, and packaging.

## When to Invoke
After the approved monetization plan is in place (Post-Phase 5) or when the user wants to test pricing assumptions before full launch.

## Required Inputs
- Approved monetization plan (from Phase 5)
- Current pricing structure (if modifying existing pricing)
- Key metrics to optimize (conversion, revenue, retention, LTV)

## Optional Inputs
- Existing A/B testing infrastructure
- Traffic volume estimates
- Current conversion rates (if any)

## Experiment Categories

### 1. Pricing & Tier Experiments

| Experiment | What to Test | Hypothesis |
|------------|--------------|------------|
| **Price elasticity** | ±10–20% from base price | Higher price may reduce conversion but increase ARPU |
| **Tier count** | 2 vs. 3 vs. 4 tiers | 3 tiers with decoy optimizes Pro selection |
| **Tier naming** | "Starter/Pro/Business" vs. "Free/Plus/Premium" | Naming affects perceived value and choice |
| **Annual discount** | 10% vs. 15% vs. 20% vs. 25% | 20% annual discount maximizes annual conversion |
| **Free tier scope** | Generous vs. restrictive free tier | Generous free tier increases top-of-funnel; restrictive increases urgency |
| **Decoy tier placement** | Highlight middle vs. highlight highest | Middle tier highlighting increases Pro selection |

### 2. Trial Experiments

| Experiment | What to Test | Hypothesis |
|------------|--------------|------------|
| **Trial length** | 7 vs. 14 vs. 30 days | 14 days maximizes conversion without dragging out commitment |
| **Credit card required** | CC vs. no-CC for trial | No-CC increases trial starts; CC increases trial-to-paid conversion |
| **Trial scope** | Full access vs. limited access | Full access during trial creates stronger habit formation |
| **Trial end reminder** | 1 day before vs. 3 days before vs. none | 3-day reminder reduces post-trial churn and improves conversion |

### 3. Paywall Experiments

| Experiment | What to Test | Hypothesis |
|------------|--------------|------------|
| **Paywall timing** | After 1st use vs. after 3rd use vs. after 7 days | Later paywall improves activation but may delay monetization |
| **Paywall type** | Hard vs. soft vs. progressive | Soft paywall maximizes long-term LTV; hard paywall maximizes short-term revenue |
| **Paywall copy** | Feature-focused vs. benefit-focused vs. social-proof-focused | Benefit-focused copy converts better for most audiences |
| **Upsell prompt frequency** | Every session vs. weekly vs. milestone-triggered | Milestone-triggered prompts feel less intrusive and convert better |

### 4. Packaging Experiments

| Experiment | What to Test | Hypothesis |
|------------|--------------|------------|
| **Feature bundling** | Bundle features differently across tiers | Bundling high-value features in Pro tier increases Pro selection |
| **Add-on pricing** | Sell specific features as add-ons vs. tier upgrades | Add-ons work well for occasional users; tiers work for power users |
| **Usage-based vs. flat rate** | Per-use pricing vs. subscription flat rate | Usage-based is fairer for light users; flat rate is simpler |
| **Team pricing** | Per-seat vs. flat team pricing vs. tiered by team size | Flat team pricing is simpler; per-seat scales with value |

### 5. Conversion Funnel Experiments

| Experiment | What to Test | Hypothesis |
|------------|--------------|------------|
| **Sign-up flow** | Email-only vs. social login vs. full form | Email-only increases sign-ups; full form increases quality |
| **Onboarding length** | 2-step vs. 5-step vs. skip-onboarding | Shorter onboarding increases activation; longer increases feature discovery |
| **Pricing page placement** | Link in nav vs. in-app prompt vs. landing page | In-app prompt converts better; landing page attracts more visitors |
| **Social proof** | Testimonials vs. user count vs. logos vs. none | User count works for consumer; logos work for B2B |

## Experiment Design Template

For each experiment, define:

```
EXPERIMENT: [Name]
HYPOTHESIS: [What you expect to happen]
VARIABLE: [What you're changing]
METRIC: [What you're measuring]
DURATION: [How long to run]
SAMPLE SIZE: [Minimum users needed]
SUCCESS CRITERIA: [What counts as a win]
ROLLBACK PLAN: [What happens if it fails]
```

## Staged Rollout Strategy

### Phase-Based Testing

| Phase | Audience | Purpose |
|-------|----------|---------|
| **Alpha** | Internal team + trusted users (1–5%) | Catch bugs, validate UX |
| **Beta** | Early adopters (5–20%) | Test conversion impact, gather feedback |
| **Limited Rollout** | Subset of traffic (20–50%) | Measure at scale with safety net |
| **Full Rollout** | All users (100%) | Deploy winning variant |

### When to Move Between Phases

| Transition | Criteria |
|------------|----------|
| Alpha → Beta | No critical bugs; UX feedback is positive |
| Beta → Limited | Conversion impact is neutral or positive; no churn spike |
| Limited → Full | Statistically significant improvement in target metric |

### When to Stop or Roll Back

| Trigger | Action |
|---------|--------|
| Conversion drops >10% | Pause, investigate, iterate |
| Churn increases >5% | Roll back to previous pricing |
| Revenue per user drops >15% | Pause, analyze cohort data |
| Negative user feedback > threshold | Investigate, iterate messaging |

## Experiment Prioritization Framework

Use the **PIE Score** to prioritize experiments:

| Factor | Description | Score (1–10) |
|--------|-------------|--------------|
| **Potential Impact** | How much could this move the needle? | 1–10 |
| **Importance** | How critical is the question being tested? | 1–10 |
| **Ease** | How easy is it to implement and measure? | 1–10 |

**PIE Score = (Potential + Importance + Ease) / 3**

Prioritize experiments with scores ≥ 7.

## Output Schema

```json
{
  "experimentation_plan": {
    "experiments": [
      {
        "name": "string",
        "category": "pricing | trial | paywall | packaging | conversion",
        "hypothesis": "string",
        "variable": "string",
        "metric": "string",
        "duration_days": "number",
        "sample_size": "number",
        "success_criteria": "string",
        "rollback_plan": "string",
        "pie_score": "number (1-10)"
      }
    ],
    "staged_rollout_plan": {
      "phases": [
        {
          "phase": "alpha | beta | limited | full",
          "audience_pct": "number",
          "purpose": "string",
          "entry_criteria": "string",
          "exit_criteria": "string"
        }
      ]
    },
    "priority_ranking": [
      {
        "experiment_name": "string",
        "pie_score": "number",
        "recommended_order": "number"
      }
    ]
  }
}
```

## Dependencies / Related Skills
- Module F: Churn, Retention, and Conversion Strategy (inputs for experiment focus)
- Module H: Implementation Mapping (experiments require gating/analytics setup)

## Failure / Fallback Behavior
| Scenario | Fallback |
|----------|----------|
| No A/B testing infrastructure | Run sequential tests (Variant A → wait → Variant B) |
| Low traffic volume | Extend test duration; focus on highest-impact experiments |
| Experiment results inconclusive | Run longer or test a different variable |
| User wants to test too many things at once | Prioritize with PIE score; run one at a time |

## Example Usage
### Scenario: AI Writing Assistant — Experiment Plan

**Top Priority Experiments (PIE Score ≥ 7)**:

1. **Trial Length: 7 vs. 14 Days** (PIE: 8.0)
   - Hypothesis: 14-day trial increases trial-to-paid conversion by 15%
   - Metric: Trial-to-paid conversion rate
   - Duration: 30 days
   - Sample: 500 users per variant

2. **Annual Discount: 15% vs. 20%** (PIE: 7.5)
   - Hypothesis: 20% annual discount increases annual subscription uptake by 10%
   - Metric: Annual plan selection rate
   - Duration: 45 days
   - Sample: 1,000 users per variant

3. **Paywall Timing: After 1st Use vs. After 3 Uses** (PIE: 7.0)
   - Hypothesis: Delaying paywall until after 3 uses increases activation and long-term conversion
   - Metric: 7-day retention and 30-day conversion
   - Duration: 60 days
   - Sample: 2,000 users per variant

**Staged Rollout**:
- Alpha (5%): Internal testing for 1 week
- Beta (20%): Early adopters for 2 weeks
- Limited (50%): Half of new users for 2 weeks
- Full (100%): All users if metrics improve
