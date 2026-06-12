# TEMPLATES.md — Frameworks, Checklists, and Templates

All reusable templates for the Pricing, Paywalls, and Monetization Strategy Skill Pack.

---

## TABLE OF CONTENTS

| # | Template | Purpose |
|---|----------|---------|
| 1 | [Monetization Intake Prompt Set](#template-1-monetization-intake-prompt-set) | Standardized intake questions |
| 2 | [Competitor Research Protocol](#template-2-competitor-research-protocol) | Step-by-step research framework |
| 3 | [Pricing Comparison Framework](#template-3-pricing-comparison-framework) | Side-by-side competitor analysis |
| 4 | [Pricing Model Decision Tree](#template-4-pricing-model-decision-tree) | Choose the right model |
| 5 | [Price Benchmarking Rubric](#template-5-price-benchmarking-rubric) | Value-to-price ratio analysis |
| 6 | [Tier Design Framework](#template-6-tier-design-framework) | Architecture for tier creation |
| 7 | [Paywall Design Framework](#template-7-paywall-design-framework) | Timing, screens, copy templates |
| 8 | [Retention/Churn Pricing Diagnostic](#template-8-retentionchurn-pricing-diagnostic) | 55-point scoring system |
| 9 | [Experimentation Plan Templates](#template-9-experimentation-plan-templates) | A/B test and rollout frameworks |
| 10 | [Approval-Gated Pricing Plan](#template-10-approval-gated-pricing-plan) | Structured plan presentation |
| 11 | [Implementation Artifact Templates](#template-11-implementation-artifact-templates) | Build-ready artifacts |
| 12 | [Billing Handoff Template](#template-12-billing-handoff-template) | Provider setup handoff |
| 13 | [Skill-Bank Dependency Guide](#template-13-skill-bank-dependency-invocation-guide) | Cross-skill orchestration |
| 14 | [Safety/Limitations Notes](#template-14-safetylimitations-notes) | Uncertainty labeling rules |
| 15 | [Insufficient Market Data Protocol](#template-15-agent-instructions-for-insufficient-market-data) | Fallback when data is missing |

---

## TEMPLATE 1: Monetization Intake Prompt Set

### Core Questions (Always Ask — Max 5)

```
Q1: What kind of monetization are you aiming for: one-time payment, subscription, 
    usage-based, freemium, hybrid, or would you like me to recommend the best fit?

Q2: Do you already have a target price range in mind, or should I propose one 
    from market research?

Q3: How many tiers do you want: one, two, three, more, or would you like me to 
    recommend the best structure?

Q4: Who is your target customer, and what is the app's core outcome or value?

Q5: Would you like me to research competitors and propose a full pricing/paywall 
    plan for your review before implementation?
```

### Fast-Path Offer
> "If you'd like, I can propose a full recommended monetization structure now and you can adjust it after review."

### Follow-Up Questions (Only If Needed)

```
FQ1: Is this B2C, B2B, prosumer, creator-focused, internal business tool, 
     consumer utility, SaaS, AI product, marketplace, or something else?

FQ2: Are there known competitors you want included?

FQ3: Should the app optimize more for fast growth, revenue per user, retention, 
     or premium positioning?

FQ4: Do you want a free trial, free plan, one-time unlock, annual billing, 
     or do you have no preference?
```

### Intake Summary Output

```
INTAKE SUMMARY
==============

App Name: ____________
App Type: ____________
Target Audience: ____________
Core Value Proposition: ____________

Monetization Preference: ____________
Target Price Range: ____________
Tier Preference: ____________
Research Requested: ____________
Fast-Path Chosen: ____________
Business Model: ____________
Optimization Goal: ____________
Known Competitors: ____________
Billing Preference: ____________

Assumptions Made (if any):
- ____________
- ____________
- ____________

Next Step: [Research | Plan Generation | Fast-Path Plan]
```

---

## TEMPLATE 2: Competitor Research Protocol

### Step 1: Define Research Scope

```
RESEARCH SCOPE DEFINITION
=========================

Product Category: ____________
Target Audience: ____________
Geographic Market: ____________ (default: US/Global)
Currency: ____________ (default: USD)

Competitor Categories to Cover:
- [ ] Budget / low-cost alternatives
- [ ] Mid-market / standard pricing
- [ ] Premium / high-end offerings
- [ ] Adjacent substitutes (different approach, same problem)

Target Number of Competitors: 3-7 (minimum 3, maximum 10)
```

### Step 2: Identify Competitors

```
COMPETITOR IDENTIFICATION CHECKLIST
====================================

Search Queries:
- "[category] pricing"
- "[category] alternatives"
- "best [category] tools"
- "[category] vs [known competitor]"
- "[category] free vs paid"

Sources to Check:
- [ ] Direct search results
- [ ] Comparison sites (G2, Capterra, Product Hunt, AlternativeTo)
- [ ] App stores (if mobile app)
- [ ] User reviews and forums (Reddit, Twitter, niche communities)
- [ ] Industry reports and newsletters
```

### Step 3: Extract Pricing Data (Per Competitor)

```
PRICING DATA EXTRACTION SHEET
==============================

Competitor Name: ____________
URL: ____________
Research Date: ____________
Data Source: [direct pricing page | review site | user report | inferred]

Free Tier: [Yes / No]
- Scope: ____________
- Usage limits: ____________
- Feature restrictions: ____________

Trial: [None / Free Trial]
- Length (days): ____________
- Requires credit card: [Yes / No]
- Full access during trial: [Yes / No / Partial]

Tier 1:
- Name: ____________
- Monthly: $____ | Annual: $____ | Discount: ____%
- Key Features: ____________
- Usage/Seat Limits: ____________

Tier 2:
- Name: ____________
- Monthly: $____ | Annual: $____ | Discount: ____%
- Key Features: ____________
- Usage/Seat Limits: ____________

Tier 3 (if applicable):
- Name: ____________
- Monthly: $____ | Annual: $____ | Discount: ____%
- Key Features: ____________
- Usage/Seat Limits: ____________

Enterprise/Business:
- Pricing: [listed | contact-sales | N/A]
- If listed: Starting at $____
- Key differentiators: ____________

Additional:
- Lifetime option: [Yes / No / N/A]
- Add-ons available: [Yes / No] If yes: ____________
- Team pricing model: [per-seat | flat | tiered]
- Overage pricing: [Yes / No] If yes: ____________
- Discounts (student, nonprofit, annual): ____________
- Refund policy: ____________

Paywall Observations:
- Paywall type: [hard | soft | hybrid | progressive]
- When does paywall appear: ____________
- How many screens: ____________
- Key messaging: ____________
- Upsell frequency: [aggressive | moderate | gentle]
```

### Step 4: Analyze Pricing Differences

```
PRICING DIFFERENCE ANALYSIS
============================

Competitor: ____________
Pricing Position: [below market | at market | above market]

Reasons for Higher Pricing (if applicable):
- [ ] Stronger brand recognition
- [ ] Better or more reliable outcomes
- [ ] Broader feature set
- [ ] Team/business/enterprise utility
- [ ] Network effects
- [ ] Deeper automation
- [ ] More trust/compliance certifications
- [ ] Stronger niche positioning
- [ ] Higher switching costs
- [ ] Better UX/onboarding
- [ ] More obvious ROI
- [ ] Other: ____________

Reasons for Lower Pricing (if applicable):
- [ ] Growth-focused funnel strategy
- [ ] Fewer features
- [ ] Narrower audience
- [ ] More self-serve approach
- [ ] Lower differentiation
- [ ] Lower brand power
- [ ] Commoditized category
- [ ] Intentional low-price disruption
- [ ] Weaker product maturity
- [ ] Other: ____________

Confidence: [high | medium | low]
Notes: ____________
```

### Step 5: Synthesize Market Patterns

```
MARKET PATTERN SYNTHESIS
=========================

Price Range Summary:
- Budget tier: $____ to $____ per month
- Mid-market tier: $____ to $____ per month
- Premium tier: $____ to $____ per month

Common Tier Count: ____ tiers

Free Tier Prevalence: [Most have | Some have | Few/none have]
Trial Prevalence: [Most offer | Some offer | Few/none offer] (avg ____ days)
Annual Discount Standard: Avg ____% (range: ____% to ____%)
Feature Gating Norms:
- What's typically free: ____________
- What's typically paid: ____________
- What's typically premium: ____________
Usage-Based Pricing: [Common | Some use | Rare]
Paywall Patterns:
- Most common type: ____________
- Typical timing: ____________
- Common upsell moments: ____________
```

### Step 6: Quality Check

```
RESEARCH QUALITY CHECKLIST
============================

- [ ] At least 3 competitors analyzed
- [ ] Competitors span budget → premium range
- [ ] Adjacent substitutes included (if relevant)
- [ ] All pricing data sourced and documented
- [ ] Inferred data clearly labeled as such
- [ ] Strategic hypotheses labeled as hypotheses
- [ ] Research date recorded
- [ ] Market patterns synthesized
- [ ] Confidence level assessed

Overall Confidence: [high | medium | low]
If confidence is low, note why:
- [ ] Category is too new/niche
- [ ] Pricing not publicly available
- [ ] Conflicting information from sources
- [ ] Insufficient competitor data
```

---

## TEMPLATE 3: Pricing Comparison Framework

### Comparison Matrix

```
PRICING COMPARISON MATRIX
==========================

                       | Your App  | Comp A    | Comp B    | Comp C
-----------------------|-----------|-----------|-----------|--------
Positioning            | [b/m/p]   |           |           |
Tier Count             |           |           |           |
Free Tier              | Y/N       |           |           |
Free Scope             |           |           |           |
Trial                  | Y/N       |           |           |
Trial Length (days)    |           |           |           |
Trial CC Required      | Y/N       |           |           |
Tier 1 Name            |           |           |           |
Tier 1 Monthly         |           |           |           |
Tier 1 Annual          |           |           |           |
Tier 2 Name            |           |           |           |
Tier 2 Monthly         |           |           |           |
Tier 2 Annual          |           |           |           |
Tier 3 Name            |           |           |           |
Tier 3 Monthly         |           |           |           |
Tier 3 Annual          |           |           |           |
Enterprise Pricing     | Y/N       |           |           |
Lifetime Option        | Y/N       |           |           |
Key Differentiators    |           |           |           |
Paywall Type           |           |           |           |
Paywall Timing         |           |           |           |
Strengths              |           |           |           |
Weaknesses             |           |           |           |
Why Higher Price?      |           |           |           |
Why Lower Price?       |           |           |           |
```

### Value-to-Price Ratio

```
VALUE-TO-PRICE ASSESSMENT
==========================

Product: ____________
Price Point: $____/mo
Core Value Delivered: ____________

Scoring (1-5):
- Value Clarity: ____ (How obvious is the value to users?)
- Feature Breadth: ____ (How many features included?)
- Quality Perception: ____ (How well-made does it seem?)
- Brand Strength: ____ (How recognized/trusted is the brand?)

Value-to-Price Ratio = (Clarity + Features + Quality + Brand) / 4 / (Price / $10)

Interpretation:
- Ratio > 1.0: Strong value relative to price
- Ratio 0.7-1.0: Fair value
- Ratio < 0.7: Price may feel high relative to perceived value
```

### Positioning Map

```
POSITIONING MAP
================

                    HIGH PRICE
                        |
           Premium      |      Overpriced
                        |
                        |
LOW FEATURES -----------|----------- HIGH FEATURES
                        |
                        |
           Budget       |      Underpriced
                        |
                        |
                   LOW PRICE

Plot each competitor on this map.
Plot the user's app based on proposed pricing and feature set.

Where does the user's app fit?
- Which quadrant: ____________
- Is the position defensible: ____________
- Are there gaps in the market to exploit: ____________
```

### Competitive Advantage Checklist

```
COMPETITIVE ADVANTAGE CHECKLIST
================================

vs. Competitor A:
- [ ] Price advantage (we're cheaper for same value)
- [ ] Feature advantage (we do something they don't)
- [ ] UX advantage (we're easier to use)
- [ ] Speed advantage (we're faster)
- [ ] Niche advantage (we serve their audience better)
- [ ] Brand advantage (we're more trusted — rare for new apps)
- [ ] No clear advantage

Key Insight:
- If price advantage → Compete on accessibility
- If feature advantage → Compete on capability
- If UX advantage → Compete on ease
- If niche advantage → Compete on specialization
- If no clear advantage → Need to build differentiation before pricing
```

---

## TEMPLATE 4: Pricing Model Decision Tree

```
PRICING MODEL DECISION TREE
============================

START: What does the user's app do?
│
├─ Does the user get ongoing, continuous value from the product?
│  ├─ YES → Is the value usage-based (consumes resources per action)?
│  │  ├─ YES → USAGE-BASED PRICING
│  │  │  ├─ If usage is predictable → FLAT RATE may be simpler
│  │  │  └─ If usage varies widely → CONSUMPTION/CREDIT model
│  │  │
│  │  └─ NO → SUBSCRIPTION PRICING
│  │     ├─ If audience is consumers → FREEMIUM or FREE TRIAL
│  │     ├─ If audience is professionals → FREE TRIAL
│  │     ├─ If audience is businesses → FREE TRIAL + ANNUAL option
│  │     └─ If audience is enterprise → CONTACT SALES for top tier
│  │
│  └─ NO → Does the user get a complete, one-time deliverable?
│     ├─ YES → ONE-TIME PAYMENT
│     │  ├─ If updates are planned → Offer "Pro 2.0" upgrade path
│     │  └─ If ongoing service needed → Consider companion subscription
│     │
│     └─ NO → HYBRID PRICING
│        ├─ Combine subscription + usage-based
│        ├─ Combine one-time + subscription for premium features
│        └─ Combine free tier + paid add-ons
```

### Model Selection Guide

| Model | Best For | Revenue Profile | User Psychology |
|-------|----------|-----------------|-----------------|
| **One-Time** | Utilities, tools, deliverables | Upfront spike, then flat | "Buy once, own forever" |
| **Subscription** | Ongoing services, platforms | Predictable, recurring | "Rent access to value" |
| **Freemium** | Network effects, viral growth | Low conversion %, high volume | "Try free, upgrade for more" |
| **Usage-Based** | Variable consumption, APIs | Scales with usage | "Pay for what you use" |
| **Hybrid** | Complex products, multiple audiences | Diversified | "Choose your own path" |
| **Free Trial** | Products needing demonstration | Delayed but higher intent | "Try before you buy" |

---

## TEMPLATE 5: Price Benchmarking Rubric

### Benchmarking Scorecard

```
PRICE BENCHMARKING RUBRIC
==========================

For each dimension, score 1-5 (1=weak, 5=strong):

DIMENSION                  | Score (1-5) | Weight | Weighted Score
---------------------------|-------------|--------|---------------
Feature Completeness       |             | ×1.5   |
Brand Recognition          |             | ×1.2   |
User Trust Signals         |             | ×1.3   |
Time-to-Value              |             | ×1.4   |
UX Quality                 |             | ×1.1   |
Customer Support           |             | ×1.0   |
Integration Ecosystem      |             | ×0.8   |
Scalability                |             | ×0.9   |
Security/Compliance        |             | ×1.0   |
Community/Social Proof     |             | ×0.7   |
---------------------------|-------------|--------|---------------
TOTAL WEIGHTED SCORE       |             |        |
```

### Price Positioning Calculator

```
PRICE POSITIONING CALCULATOR
==============================

Step 1: Calculate your total weighted score (above) = ____

Step 2: Calculate market average score = ____

Step 3: Determine price multiplier:
- If your score > market avg by 20%+ → Price at 1.2×-1.5× market mid
- If your score ≈ market avg → Price at 1.0× market mid
- If your score < market avg by 20%+ → Price at 0.7×-0.9× market mid
- If your score < market avg by 40%+ → Consider freemium or very low entry

Step 4: Apply maturity adjustment:
- Product age 0-6 months: -20% to -30%
- Product age 6-12 months: -10% to -15%
- Product age 12-24 months: -5% to 0%
- Product age 24+ months: 0%

Step 5: Apply audience multiplier:
- B2C consumer: ×1.0
- Prosumer: ×1.2-1.5
- B2B small business: ×1.5-1.8
- B2B enterprise: ×2.0-3.0

Final Estimated Price Range: $____/mo to $____/mo
```

---

## TEMPLATE 6: Tier Design Framework

### Tier Architecture Blueprint

```
TIER ARCHITECTURE BLUEPRINT
============================

Recommended Tier Count: ____

Tier 1: ____________
- Price: $____/mo | $____/yr (save ____%)
- Target User: ____________
- Core Features: ____________
- Usage Limits: ____________
- Support Level: ____________
- Upgrade Trigger: ____________

Tier 2: ____________
- Price: $____/mo | $____/yr (save ____%)
- Target User: ____________
- Core Features: ____________
- Usage Limits: ____________
- Support Level: ____________
- Upgrade Trigger: ____________

Tier 3: ____________
- Price: $____/mo | $____/yr (save ____%)
- Target User: ____________
- Core Features: ____________
- Usage Limits: ____________
- Support Level: ____________
- Upgrade Trigger: ____________

[Optional] Tier 4: ____________ (Enterprise/Contact Sales)
- Target User: ____________
- Custom Features: ____________
- Custom Limits: ____________
- Dedicated Support: ____________
```

### Tier Differentiation Checklist

For each tier transition, verify:
- [ ] Feature gap is obvious and meaningful
- [ ] Usage limit is hit before frustration, not before value
- [ ] Upgrade prompt ties to a user milestone or need
- [ ] Higher tier solves a real pain point, not just removes artificial limits
- [ ] Pricing difference feels proportional to value added
- [ ] The "Most Popular" tier is strategically positioned (usually middle)
- [ ] Annual savings are prominently displayed (14-25% off monthly)

### Price Anchoring Patterns

| Pattern | Structure | Effect |
|---------|-----------|--------|
| **Decoy** | $9 → $19 → $39 | Makes $19 look like best value |
| **Premium Anchor** | $49 → $99 → $199 | Makes $99 seem reasonable |
| **Budget Entry** | Free → $9 → $19 | Low barrier, clear upgrade path |
| **Value Stack** | $19/mo or $144/yr "Save 37%" | Annual looks like a steal |

---

## TEMPLATE 7: Paywall Design Framework

### Paywall Screen Blueprint

```
PAYWALL SCREEN BLUEPRINT
==========================

Screen 1: Pricing Page (Before Signup)
- Display all tiers side-by-side
- Highlight recommended tier ("Most Popular")
- Show monthly/annual toggle with savings
- Include trust signals (logos, testimonials, guarantee)
- CTA: "Start Free Trial" or "Get Started"
- Link to full feature comparison

Screen 2: In-App Paywall (After Value Demonstration)
- Contextual headline: "You've written X words this week. Go unlimited."
- Show current tier vs. next tier comparison
- Highlight what user is missing
- CTA: "Upgrade to Pro"
- Secondary CTA: "Maybe later" (soft dismiss)

Screen 3: Usage Limit Gate (At Cap)
- Clear message: "You've used X of Y words this month."
- Progress bar showing usage
- CTA: "Upgrade for more" + "See plans"
- Alternative: "Watch a short ad for 500 bonus words" (optional)

Screen 4: Trial Expiration
- Warning: "Your trial ends in X days."
- Show what user will lose
- CTA: "Subscribe now to keep access"
- Secondary: "Download my work" (graceful exit)

Screen 5: Feature Gate (Premium Feature Request)
- Inline prompt: "This feature requires [Tier Name]."
- Show tier benefits briefly
- CTA: "Unlock with [Tier Name]"
- Dismissible: "Not now"
```

### Paywall Timing Matrix

```
PAYWALL TIMING MATRIX
======================

Moment              | Timing            | Gate Type     | Message Tone
--------------------|-------------------|---------------|-------------
Before Signup       | Landing page      | No gate       | Inviting, transparent
After Signup        | Welcome screen    | No gate       | Celebratory, value-focused
During Onboarding   | After 1st action  | Soft nudge    | Encouraging
At Usage Limit      | When cap reached  | Hard gate     | Clear, actionable
At Feature Request  | When accessing    | Feature gate  | Informative, tempting
Post-Trial          | When trial ends   | Hard paywall  | Direct, urgency
At Cancellation     | When canceling    | Save offer    | Understanding, helpful
```

---

## TEMPLATE 8: Retention/Churn Pricing Diagnostic

### 55-Point Scoring System

Rate each item from 1 (weak) to 5 (strong):

```
RETENTION/CHURN PRICING DIAGNOSTIC
===================================

SECTION A: Free Tier & Trial (Max 15 points)
- [ ] Free tier allows users to experience real value (1-5): ____
- [ ] Paywall appears after value demonstration, not before (1-5): ____
- [ ] Trial length is sufficient to form a habit (7–14 days) (1-5): ____

SECTION B: Conversion Friction (Max 20 points)
- [ ] Trial does not require credit card (or offers compelling reason) (1-5): ____
- [ ] Upgrade prompts are tied to user milestones, not arbitrary (1-5): ____
- [ ] Pricing page is clear and comparison-friendly (1-5): ____
- [ ] Annual option is presented with clear savings (1-5): ____

SECTION C: Retention & Churn (Max 15 points)
- [ ] Cancellation is easy and includes a save offer (1-5): ____
- [ ] Downgrade path exists between paid tiers (1-5): ____
- [ ] Usage alerts are proactive, not reactive (1-5): ____

SECTION D: Long-Term Health (Max 10 points)
- [ ] Price increases are communicated transparently (1-5): ____
- [ ] Value is reinforced regularly (usage reports, outcomes) (1-5): ____

TOTAL SCORE: ____ / 65

Score Interpretation:
- 52-65: Excellent retention foundation
- 39-51: Strong; minor improvements needed
- 26-38: Moderate; address weak areas before launch
- 13-25: High churn risk; significant pricing UX issues
- Below 13: Critical; pricing design is actively driving churn
```

---

## TEMPLATE 9: Experimentation Plan Templates

### A/B Test Plan

```
EXPERIMENT PLAN: [Name]
========================

Category: [pricing | trial | paywall | packaging | conversion]
Hypothesis: [What you expect to happen and why]
Variable: [What you're changing]
Control: [What stays the same]

Metrics:
- Primary Metric: [What determines success]
- Secondary Metrics: [Additional signals to watch]
- Guardrail Metrics: [What must not get worse]

Execution:
- Duration: [X days/weeks]
- Sample Size: [Minimum users per variant]
- Traffic Split: [50/50 | 70/30 | other]
- Randomization: [User-level | Session-level | Account-level]

Success Criteria:
- Statistical Significance: [p < 0.05]
- Minimum Effect Size: [X% improvement]
- Business Impact: [$X additional revenue, X% more conversions]

Rollback Plan:
- If primary metric drops >10%: [Pause and investigate]
- If guardrail metric degrades: [Stop experiment, revert]
- If no significant difference: [Run longer or test different variable]

Notes:
- Confounding factors to watch: [Seasonality, marketing campaigns, etc.]
- Dependencies: [What else needs to be ready]
- Communication plan: [Who needs to know when]
```

### Staged Rollout Plan

```
STAGED ROLLOUT PLAN: [Name]
=============================

Phase 1: Alpha (1-5%)
- Audience: Internal team + trusted users
- Duration: [X days/weeks]
- Success Criteria: No critical bugs; UX feedback is positive
- Exit Criteria: Move to Phase 2 if criteria met

Phase 2: Beta (5-20%)
- Audience: Early adopters
- Duration: [X days/weeks]
- Success Criteria: Conversion impact is neutral or positive; no churn spike
- Exit Criteria: Move to Phase 3 if criteria met

Phase 3: Limited Rollout (20-50%)
- Audience: Subset of traffic
- Duration: [X days/weeks]
- Success Criteria: Statistically significant improvement in target metric
- Exit Criteria: Move to Phase 4 if criteria met

Phase 4: Full Rollout (100%)
- Audience: All users
- Duration: Ongoing
- Monitoring: Track metrics for 30 days post-rollout
```

---

## TEMPLATE 10: Approval-Gated Pricing Plan

### Structured Plan Presentation

```
MONETIZATION PLAN FOR REVIEW
==============================

Presented on: [Date]
App: [App Name]
Prepared by: [Agent Name]

1. RECOMMENDED PRICING MODEL
   Model: [one-time | subscription | usage-based | freemium | hybrid]
   Rationale: [Why this model fits the app and audience]
   Confidence Level: [high | medium | low]

2. TIER ARCHITECTURE
   Number of Tiers: [X]
   Tier Names: [Free, Pro, Business]
   Monthly Prices: [$0, $14, $29]
   Annual Prices: [$0, $120/yr, $276/yr]
   Annual Discount: [14%]

3. TRIAL / FREE STRATEGY
   Approach: [Free tier + optional trial]
   Free Tier Scope: [Core features, limited usage]
   Trial Length: [14 days]
   Credit Card Required: [No]

4. PAYWALL APPROACH
   Type: [Hybrid — soft with usage caps]
   Timing: [Value-first, then gate at limits]
   Screens: [2-screen approach]

5. UPGRADE PATHS
   Free → Pro: [When user hits 75% usage limit]
   Pro → Business: [When user invites team members]

6. DOWNGRADE RULES
   Business → Pro: [Immediate effect, data preserved]
   Pro → Free: [End of billing cycle, data preserved for 30 days]

7. RETENTION / CHURN NOTES
   Primary Risk: [Monthly subscription churn]
   Mitigation: [Annual discount, save offers, pause option]

8. COMPETITOR COMPARISON SUMMARY
   vs. Budget: [We're priced higher but offer more value]
   vs. Mid-Market: [We're competitive with better differentiation]
   vs. Premium: [We're significantly lower, targeting broader audience]

9. ASSUMPTIONS
   - [Assumption 1]
   - [Assumption 2]
   - [Assumption 3]

10. OPEN QUESTIONS
    - [Question 1]
    - [Question 2]

ALTERNATIVE PLANS AVAILABLE:
- Conservative / Low-Friction: [Lower prices, easier conversion]
- Premium / Value-Maximizing: [Higher prices, stronger positioning]

APPROVAL OPTIONS:
[1] Approve as-is
[2] Revise tiers
[3] Revise pricing
[4] Revise paywall strategy
[5] Revise business goal assumptions
[6] Switch to more aggressive monetization
[7] Switch to more retention-friendly monetization
[8] Generate alternative structures

Please select an option or provide specific feedback.
```

---

## TEMPLATE 11: Implementation Artifact Templates

### Feature Gating Map

```
FEATURE GATING MAP
===================

Feature              | Free | Pro | Business | Enterprise
---------------------|------|-----|----------|-----------
Core Functionality   | ✅   | ✅  | ✅       | ✅
Basic Templates      | 5    | All | All      | All + Custom
History/Saved Work   | ❌   | ✅  | ✅       | ✅
Export Options       | 1    | All | All      | All + API
Team Collaboration   | ❌   | ❌  | ✅       | ✅
Analytics Dashboard  | ❌   | ❌  | ✅       | ✅
Admin Controls       | ❌   | ❌  | Basic    | Full
API Access           | ❌   | ❌  | ❌       | ✅
Priority Processing  | ❌   | ❌  | ✅       | ✅
Custom Branding      | ❌   | ❌  | ❌       | ✅
Dedicated Support    | ❌   | ❌  | ❌       | ✅
```

### Entitlement Matrix (JSON)

```json
{
  "entitlements": {
    "free": {
      "features": ["core_functionality", "basic_templates:5"],
      "limits": {"usage_per_month": 2000, "history": false, "export": "text_only", "team_seats": 1},
      "support": "community"
    },
    "pro": {
      "features": ["core_functionality", "basic_templates:all", "history", "export:all", "priority_processing"],
      "limits": {"usage_per_month": 50000, "history": true, "export": "all", "team_seats": 1},
      "support": "email"
    },
    "business": {
      "features": ["core_functionality", "basic_templates:all", "history", "export:all", "priority_processing", "team_collaboration", "analytics", "api_access"],
      "limits": {"usage_per_month": 200000, "history": true, "export": "all", "team_seats": 5},
      "support": "priority_email_chat"
    },
    "enterprise": {
      "features": ["core_functionality", "basic_templates:all", "history", "export:all", "priority_processing", "team_collaboration", "analytics", "api_access", "admin_controls", "custom_branding", "dedicated_support"],
      "limits": {"usage_per_month": "unlimited", "history": true, "export": "all", "team_seats": "unlimited"},
      "support": "dedicated_24_7"
    }
  }
}
```

### Upgrade Prompt Logic

```
UPGRADE PROMPT LOGIC
=====================

Trigger: Usage at 75% of limit
Condition: user.tier === "free" AND user.usage >= user.limit * 0.75
Action: Show soft nudge banner
Dismissal: User can dismiss; prompt again in 3 days

Trigger: Usage at 100% of limit
Condition: user.tier === "free" AND user.usage >= user.limit
Action: Show hard gate with upgrade CTA
Dismissal: User cannot dismiss until they upgrade or wait for reset

Trigger: Premium feature access attempt
Condition: user.tier does not include feature
Action: Show feature gate with upgrade CTA
Dismissal: User can dismiss; prompt again on next attempt

Trigger: Trial end approaching (3 days)
Condition: user.trial_ends_in === 3
Action: Show trial expiration warning
Dismissal: User can dismiss; prompt again at 1 day

Trigger: Post-value milestone
Condition: user.completed_tasks >= 10 AND user.tier === "free"
Action: Show celebration upsell
Dismissal: User can dismiss; prompt again at next milestone

Trigger: Inactivity (14 days)
Condition: user.last_active >= 14 days AND user.tier === "free"
Action: Show re-engagement offer
Dismissal: User can dismiss; no further prompts for 30 days
```

### Trial State Rules

```
TRIAL STATE RULES
==================

Trial Start:
- Trigger: User signs up for trial
- Access: Full paid-tier features
- Duration: 14 days (configurable)
- Credit Card: Not required
- Notifications: Day 1 welcome, Day 7 reminder, Day 13 final reminder

Trial During:
- Feature access: Same as paid tier
- Usage limits: Same as paid tier (no artificial caps)
- Upgrade prompt: Soft nudge at Day 7
- Data retention: All trial data saved regardless of outcome

Trial End (User subscribes):
- Transition: Seamless conversion to paid
- Billing: Starts immediately at chosen tier
- Data: All trial data preserved
- Notification: Welcome to paid confirmation

Trial End (User does not subscribe):
- Transition: Downgrade to Free tier
- Access: Limited to Free tier features and limits
- Data: All data preserved (no deletion)
- Notification: "Trial ended. You're on Free. Upgrade anytime."
- Win-back: Offer introductory discount after 7 days
```

### Analytics Events

```
ANALYTICS EVENTS FOR PRICING FUNNEL
====================================

Event: pricing_page_viewed
Properties: { source: "nav | inline_prompt | email", user_tier: "string" }

Event: tier_selected
Properties: { tier: "string", billing: "monthly | annual" }

Event: trial_started
Properties: { tier: "string", referral_source: "string", cc_provided: "boolean" }

Event: trial_usage_milestone
Properties: { milestone: "string", user_tier: "string" }

Event: upgrade_prompt_shown
Properties: { trigger: "string", prompt_type: "string" }

Event: upgrade_prompt_dismissed
Properties: { trigger: "string", user_tier: "string" }

Event: upgrade_clicked
Properties: { tier_from: "string", tier_to: "string", prompt_source: "string" }

Event: subscription_created
Properties: { tier: "string", billing: "monthly | annual", price: "number", trial_converted: "boolean" }

Event: subscription_cancelled
Properties: { tier: "string", reason: "string | null", days_subscribed: "number", save_offer_accepted: "boolean" }

Event: save_offer_shown
Properties: { offer_type: "string", user_tier: "string" }

Event: downgrade_completed
Properties: { tier_from: "string", tier_to: "string", reason: "string | null" }
```

---

## TEMPLATE 12: Billing Handoff Template

```
BILLING HANDOFF PACKAGE
========================

Date: ____________
App: ____________
Recommended Provider: ____________
Alternatives: ____________
Rationale: ____________

PRODUCTS TO CREATE
===================

Product 1: ____________
- Monthly Price: $____
- Annual Price: $____ (save ____%)
- Trial Period: ____ days
- Features: ____________
- Usage Limits: ____________

Product 2: ____________
- Monthly Price: $____
- Annual Price: $____ (save ____%)
- Trial Period: ____ days
- Features: ____________
- Usage Limits: ____________

WEBHOOK EVENTS TO CONFIGURE
=============================
- customer.subscription.created
- customer.subscription.updated
- customer.subscription.deleted
- invoice.payment_succeeded
- invoice.payment_failed
- customer.updated

ENTITLEMENT SYNC STRATEGY
==========================
Billing Event → App State Transition
─────────────────────────────────────
subscription.created → user.tier = [tier], user.status = "active"
subscription.updated → user.tier = [new tier], user.status = "active"
subscription.deleted → user.tier = "free", user.status = "cancelled"
invoice.payment_failed → user.status = "past_due", trigger dunning flow
trial.started → user.tier = [trial tier], user.status = "trialing"
trial.ended → user.status = "free" OR "active" (based on conversion)

INTEGRATION CHECKLIST
======================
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

RELATED SKILL TO INVOKE: ____________
```

---

## TEMPLATE 13: Skill-Bank Dependency & Invocation Guide

### Skill Invocation Protocol

```
SKILL INVOCATION PROTOCOL
==========================

STEP 1: Identify Needed Skills
Based on current workflow stage, determine which skills would add value:

IF in Phase 2 (Research) AND web research not yet done:
  → Search for "web-research" or "market-research" skill
  → If found, invoke for competitor pricing data
  → If not found, proceed with inferred patterns and label as such

IF in Phase 4 (Planning) AND pricing copy needed:
  → Search for "pricing-copywriting" skill
  → If found, invoke for paywall copy, pricing page text, email sequences
  → If not found, generate copy using frameworks from Module E

IF in Phase 6 (Implementation) AND billing setup needed:
  → Search for "stripe-setup" / "paddle-integration" / "revenuecat-config"
  → If found, invoke with handoff package from Module I
  → If not found, generate manual setup instructions

STEP 2: Search and Invoke
SEARCH_QUERY: "[skill name]"
CONTEXT: Share relevant modules and outputs with the invoked skill
EXPECTATION: Receive structured output that feeds back into the workflow

STEP 3: Handle Missing Skills
If a skill is not found:
1. Proceed with the best-effort strategy from this pack
2. Note the missing skill and what it would have added
3. Suggest manual alternatives or external tools
4. Flag the gap for the user to consider addressing later

STEP 4: Integrate Results
Incorporate the invoked skill's output into the appropriate workflow phase.
```

### Related Skills Matrix

| Skill Category | Example Skills | When to Invoke | What It Adds |
|----------------|----------------|----------------|--------------|
| **Analytics** | Analytics instrumentation, subscription event taxonomy | Phase 6 | Event tracking for pricing funnel |
| **Onboarding** | Onboarding optimization, time-to-value acceleration | Phase 4-6 | Reduce friction between signup and value |
| **Retention** | Retention analysis, churn diagnostics, win-back campaigns | Phase 4-6 | Cohort analysis, churn prediction |
| **Copywriting** | Pricing copywriting, paywall UX writing, conversion copy | Phase 5-6 | Conversion-optimized messaging |
| **UX Design** | Paywall UX, pricing page design, plan comparison layout | Phase 5-6 | Visual design for pricing surfaces |
| **Billing** | Stripe setup, Paddle integration, RevenueCat configuration | Phase 6 | Payment processing configuration |
| **Experimentation** | A/B testing, staged rollouts, pricing experiments | Phase 4-6 | Statistical rigor for testing |
| **Segmentation** | Customer segmentation, persona-based pricing | Phase 3-4 | Target audience analysis |
| **Localization** | Regional pricing, geo-pricing, currency adaptation | Phase 4-6 | Market-specific pricing |
| **Compliance** | Legal/compliance review for pricing display | Phase 5-6 | Regulatory adherence |

---

## TEMPLATE 14: Safety/Limitations Notes

### Uncertainty Labeling Rules

```
SAFETY & UNCERTAINTY LABELING RULES
=====================================

RULE 1: Never present inferred data as verified research
- Always state: "The following competitor pricing data is [verified from live research on DATE / inferred from known market patterns / provided by user]"

RULE 2: Label strategic hypotheses explicitly
- Prefix with: "Strategic hypothesis — not verified" when analyzing why competitors price at certain levels

RULE 3: State confidence levels clearly
- HIGH: Verified from live research with multiple sources
- MEDIUM: Inferred from known patterns, user-provided data, or limited research
- LOW: Speculative, category is new/niche, or data is conflicting

RULE 4: Flag missing critical data
- If confidence is low, state: "Additional research needed on [specific area] before committing to this pricing"

RULE 5: Avoid dark patterns
- Do not recommend fake urgency (false countdown timers)
- Do not recommend hidden fees
- Do not recommend difficult cancellation flows
- Do not recommend pricing disconnected from user value

RULE 6: Respect user autonomy
- Always present alternatives
- Always require explicit approval before implementation
- Always explain the rationale behind recommendations

RULE 7: Acknowledge limitations
- This pack does not configure payment processors
- This pack does not replace legal/compliance review
- This pack does not guarantee revenue outcomes
- Pricing strategy should be validated with real user data over time
```

---

## TEMPLATE 15: Agent Instructions for Insufficient Market Data

```
INSUFFICIENT MARKET DATA PROTOCOL
===================================

IF NO COMPETITORS CAN BE IDENTIFIED:
1. Look at adjacent categories (different products solving similar problems)
2. State explicitly: "No direct competitors found. Analyzing adjacent categories instead."
3. Use broad category averages as baseline
4. Flag high uncertainty in confidence level

IF PRICING IS NOT PUBLICLY AVAILABLE:
1. Check review sites (G2, Capterra, Product Hunt) for user-reported pricing
2. Check app stores for listed prices
3. Check third-party comparison sites
4. If still unavailable, state: "Pricing not publicly disclosed. Estimated based on [method]."

IF CATEGORY IS TOO NEW OR NICHE:
1. Use analogous categories from more mature markets
2. Explain the analogy: "Using [analogous category] as proxy because [reason]"
3. Apply a wider price range (more uncertainty)
4. Recommend faster experimentation cycle to validate pricing

IF DATA IS CONFLICTING:
1. Present the range of data points
2. Explain the conflict: "Source A reports $X, Source B reports $Y"
3. Use the midpoint as the working estimate
4. Flag for user review: "Pricing data is conflicting. Please verify with your own research."

FALLBACK HIERARCHY:
1. Live web research (preferred)
2. Known market patterns from training data
3. User-provided competitor information
4. Adjacent category analogies
5. Broad industry averages
6. Strategic hypothesis (labeled as such)

AT EACH STEP, STATE:
- The source of the data
- The confidence level
- What additional data would improve accuracy
```
