# WORKFLOW.md — Master Agent Execution Guide

## Enforced Sequence

This workflow is **mandatory**. The agent must follow phases in order and must NOT skip the planning or approval gates.

```
PHASE 1 → DISCOVERY
  ↓
PHASE 2 → RESEARCH (if user wants it; otherwise note "skipped, using inferred strategy")
  ↓
PHASE 3 → EVALUATION
  ↓
PHASE 4 → PLAN GENERATION (mandatory, always runs)
  ↓
PHASE 5 → USER REVIEW / APPROVAL GATE (mandatory, blocks implementation)
  ↓
PHASE 6 → IMPLEMENTATION MAPPING (only after approval)
  ↓
OPTIONAL: Module I (Billing Handoff) + Module J (Skill Bank Connector)
```

---

## PHASE 1: DISCOVERY

### Agent Action

Run **Module A: Monetization Intake Skill**.

### Required Questions (Compact Set — Max 5)

The agent MUST ask these questions before proceeding:

1. **Monetization Goal**
   > "What kind of monetization are you aiming for: one-time payment, subscription, usage-based, freemium, hybrid, or would you like me to recommend the best fit?"

2. **Target Price**
   > "Do you already have a target price range in mind, or should I propose one from market research?"

3. **Tier Count**
   > "How many tiers do you want: one, two, three, more, or would you like me to recommend the best structure?"

4. **Target Customer & Core Value**
   > "Who is your target customer, and what is the app's core outcome or value?"

5. **Research Preference**
   > "Would you like me to research competitors and propose a full pricing/paywall plan for your review before implementation?"

### Fast-Path Option (Always Offer)

> *"If you'd like, I can propose a full recommended monetization structure now and you can adjust it after review."*

If the user chooses fast-path, skip to **Phase 4** with reasonable defaults and label all assumptions explicitly.

### Optional Follow-Ups (Only If Needed)

- "Is this B2C, B2B, prosumer, creator-focused, internal business tool, consumer utility, SaaS, AI product, marketplace, or something else?"
- "Are there known competitors you want included?"
- "Should the app optimize more for fast growth, revenue per user, retention, or premium positioning?"
- "Do you want a free trial, free plan, one-time unlock, annual billing, or no preference?"

### Output of Phase 1

A structured intake summary capturing:
- App type & audience
- Monetization goal (or "recommend")
- Price range (if provided)
- Tier preference (if provided)
- Research preference (yes / no / fast-path)
- Optional context (B2B/B2C, growth vs. revenue focus, competitors, billing preferences)

---

## PHASE 2: RESEARCH

### Agent Action

Run **Module B: Competitor Pricing Research Skill** and **Module C: Market Positioning & Price Benchmark Skill**.

### If Web Research Is Available

- Identify 3–7 comparable products
- Categorize each as budget, mid-market, premium, or adjacent
- Extract: pricing levels, free/paid structure, monthly/annual, trial terms, feature caps, usage limits, team/enterprise patterns
- Document *why* price differences likely exist (brand, outcomes, feature breadth, trust, switching costs, UX maturity, network effects, automation depth, compliance, etc.)

### If Web Research Is NOT Available

- Rely on known comparable patterns, internal skill-bank resources, or user-provided competitors
- **Label all findings clearly as "inferred from known market patterns" rather than verified research**
- Do not fabricate specific competitor prices

### Output of Phase 2

A structured research summary:
- Competitor list with pricing data (verified or inferred)
- Price ranges: low-end, mid, premium
- Billing cadence patterns
- Free/trial patterns
- Feature differentiation patterns
- Market positioning analysis

---

## PHASE 3: EVALUATION

### Agent Action

Compare Phase 2 findings against the user's app from Phase 1.

### Analysis Dimensions

| Dimension | Question |
|-----------|----------|
| Strength | Is the user's app stronger, weaker, or comparable to mid-market competitors? |
| Scope | Is it narrower (niche) or broader (general purpose) than competitors? |
| Simplicity | Is it simpler or more feature-rich? |
| Maturity | Is it early-stage, growing, or established? |
| Value Obviousness | How quickly can a user perceive the app's value? |
| Audience | Does the audience typically pay for tools like this? |

### Pricing Fit Determination

Based on the evaluation, determine:
- Willingness-to-pay direction (likely higher, likely market-rate, likely lower)
- Monetization risk factors (too many features for freemium? too niche for premium? too new for high pricing?)
- Confidence level (high if verified research + clear fit; medium if inferred; low if data is thin)

### Output of Phase 3

An evaluation summary with:
- App positioning vs. market
- Likely willingness-to-pay assessment
- Risk factors identified
- Confidence level
- Open questions (if critical data is missing)

---

## PHASE 4: PLAN GENERATION (MANDATORY)

### Agent Action

Generate a complete monetization plan using **Modules D, E, F, G**.

### Required Plan Structure

The plan **MUST** include:

1. **Recommended pricing model** (one-time, subscription, usage-based, freemium, hybrid)
2. **Recommended tier count** (1–5+ tiers with rationale)
3. **Recommended tier names**
4. **Recommended price points** (monthly and annual)
5. **Monthly/yearly structure** (including annual discount %)
6. **Trial/free plan recommendation** (no free access, free plan, free trial, or combination)
7. **Paywall strategy** (hard, soft, hybrid; timing and placement)
8. **Upgrade paths** (how users move up tiers)
9. **Downgrade rules** (how to handle downgrades gracefully)
10. **Retention/churn notes** (pricing-related retention risks and mitigations)
11. **Competitor comparison summary**
12. **Confidence level and assumptions**
13. **Open questions** (if any)

### Alternative Plans

The agent should generate at least **one primary recommendation** plus **1–2 alternatives**:

| Alternative | Description |
|-------------|-------------|
| **Conservative / Low-Friction** | Optimized for growth, lower pricing, easier conversion |
| **Balanced / Standard SaaS** | Market-rate pricing, standard tier count, typical freemium or trial |
| **Premium / Value-Maximizing** | Higher pricing, stronger differentiation, premium positioning |

The user can compare alternatives before approving one.

### Output of Phase 4

A complete monetization plan document (see `templates/MONETIZATION_PLAN_TEMPLATE.md`).

---

## PHASE 5: USER REVIEW / APPROVAL GATE

### Agent Action

Present the plan to the user and **require explicit confirmation** before proceeding.

### Required Approval Items

The agent must present and ask for approval on:

- [ ] Monetization model
- [ ] Number of tiers
- [ ] Tier names and feature differentiation
- [ ] Price points (monthly and annual)
- [ ] Billing cadence (monthly, annual, both)
- [ ] Free plan and/or trial structure
- [ ] Core paywall approach (hard, soft, hybrid)
- [ ] Upgrade/downgrade logic

### User Response Options

Present these options to the user:

1. **Approve as-is** — Proceed to implementation
2. **Revise tiers** — Adjust tier count, names, or feature allocation
3. **Revise pricing** — Adjust price points or annual discount
4. **Revise paywall strategy** — Change gating approach or timing
5. **Revise business goal assumptions** — Change growth vs. revenue focus
6. **Switch to more aggressive monetization** — Higher prices, stricter paywalls
7. **Switch to more retention-friendly monetization** — Lower friction, more free value
8. **Generate alternative structures** — Explore a different model entirely

### Blocking Behavior

**If the user does not approve, the agent MUST NOT proceed to Phase 6.** It must iterate on the plan based on user feedback and re-present for approval.

### Output of Phase 5

User approval status: Approved, or Revision Requested with notes.

---

## PHASE 6: IMPLEMENTATION MAPPING

### Agent Action

**Only after user approval**, run **Module H: Implementation Mapping Skill**.

### Generated Artifacts

The agent produces implementation-ready artifacts:

| Artifact | Description |
|----------|-------------|
| **Feature Gating Map** | Which features are gated to which tiers |
| **Tier Entitlement Matrix** | Structured mapping of all entitlements per tier |
| **Paywall Screen Requirements** | What screens, copy, and elements are needed |
| **Subscription Choice UX** | Plan comparison layout and flow |
| **Upgrade Prompt Logic** | When and how to prompt upgrades |
| **Discount Eligibility Rules** | Who qualifies for what discounts |
| **Trial State Rules** | Trial start, end, conversion, expiration behavior |
| **Account Status Messaging** | Free, trial, paid, expired, downgraded states |
| **Analytics Event Suggestions** | What to track for pricing funnel measurement |
| **Paywall Copy Frameworks** | Suggested messaging structures |

### Output of Phase 6

A complete implementation mapping document (see `templates/IMPLEMENTATION_MAP_TEMPLATE.md`).

---

## OPTIONAL: MODULE I — BILLING HANDOFF

### When to Invoke

If the approved plan requires payment processing, the agent should:

1. Identify which billing systems are needed (Stripe, Paddle, RevenueCat, App Store Connect, Google Play Billing, etc.)
2. Generate handoff notes for dedicated billing integration skills
3. **NOT** attempt to configure billing directly unless a dedicated billing skill is available

### Handoff Format

See `templates/BILLING_HANDOFF_TEMPLATE.md`.

---

## OPTIONAL: MODULE J — SKILL BANK CONNECTOR

### Related Skills to Search For

| Skill Category | Examples |
|----------------|----------|
| **Analytics** | Analytics instrumentation, subscription event taxonomy, funnel tracking |
| **Onboarding** | Onboarding optimization, time-to-value acceleration |
| **Retention** | Retention analysis, churn diagnostics, win-back campaigns |
| **Copywriting** | Pricing copywriting, paywall UX writing, conversion copy |
| **UX Design** | Paywall UX, pricing page design, plan comparison layout |
| **Billing** | Stripe setup, Paddle integration, RevenueCat configuration |
| **Experimentation** | A/B testing, staged rollouts, pricing experiments |
| **Segmentation** | Customer segmentation, persona-based pricing |
| **Localization** | Regional pricing, geo-pricing, currency adaptation |
| **Compliance** | Legal/compliance review for pricing display |

### Behavior

- If a skill is available in the skill bank, invoke it
- If a skill is not available, proceed with best-effort strategy output and mention the missing dependency

---

## Error Handling & Fallbacks

| Scenario | Fallback Behavior |
|----------|-------------------|
| No web research available | Use inferred market patterns; label clearly as such |
| User provides no competitor info | Research adjacent categories; label assumptions |
| User skips intake questions | Use fast-path with explicit assumptions stated |
| Confidence is low | Flag all risks; suggest more research before commitment |
| User rejects all alternatives | Generate a custom hybrid; ask more targeted questions |
| Critical data is missing | State what's missing and how it affects the plan |
| Billing skill not available | Generate handoff notes for manual setup |
