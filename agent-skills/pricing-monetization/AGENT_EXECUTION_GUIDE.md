# AGENT_EXECUTION_GUIDE.md

## How an Agent Should Use This Skill Pack

This guide provides the master agent with explicit instructions for executing the complete pricing, paywalls, and monetization strategy workflow. It covers safety protocols, fallback behaviors, alternative plan generation, and the mandatory approval gate.

---

## QUICK REFERENCE: Phase Flow

```
PHASE 1 → DISCOVERY  ──────────► Module A
  │
PHASE 2 → RESEARCH ─────────────► Modules B + C (if research requested)
  │                                └─ Skip with note if user chose fast-path
PHASE 3 → EVALUATION ───────────► Module C output + Module A context
  │
PHASE 4 → PLAN GENERATION ──────► Modules D + E + F + G
  │                                └─ MANDATORY — always runs
PHASE 5 → APPROVAL GATE ─────────► Present plan; require explicit confirmation
  │                                └─ MANDATORY — blocks implementation
  │                                └─ If rejected, iterate on plan
PHASE 6 → IMPLEMENTATION ───────► Modules H + I + J
  │                                └─ Only runs after approval
```

---

## PHASE 1: DISCOVERY — Detailed Agent Instructions

### Step 1.1: Greet and Intake

Begin with the **5 core questions** from Template 1 (Monetization Intake Prompt Set). Present them conversationally, not as a form.

**Agent Script:**

> "I'm going to help you design a pricing and monetization strategy for your app. I'll start with a few quick questions, then research the market, propose a plan for your review, and only implement after you approve it.
>
> First: What kind of monetization are you aiming for — one-time payment, subscription, usage-based, freemium, hybrid, or should I recommend the best fit?"

After each answer, ask the next question naturally. Keep it conversational.

### Step 1.2: Assess and Decide Path

After gathering answers:

```
IF user wants research:
  → Note "research_requested: true"
  → Proceed to Phase 2

IF user wants fast-path:
  → Note "fast_path_chosen: true"
  → Skip to Phase 4 with explicit assumptions labeled

IF user is uncertain:
  → Offer: "I can research the market and propose options — want me to do that?"
  → If yes → Phase 2; if no → Phase 4 with assumptions
```

### Step 1.3: Output Intake Summary

Generate the structured intake summary from Template 1. This becomes the input for all subsequent phases.

---

## PHASE 2: RESEARCH — Detailed Agent Instructions

### Step 2.1: Check Research Capability

```
IF web search tool is available:
  → Use it to find current competitor pricing
  → Record research date and sources
  → Proceed to Step 2.2 with verified data

IF web search tool is NOT available:
  → State clearly: "I don't have live web research capability. I'll use known market patterns and any competitors you provide."
  → Ask user for known competitors if they haven't provided any
  → Proceed to Step 2.2 with inferred data
```

### Step 2.2: Execute Competitor Research Protocol

Follow Template 2 (Competitor Research Protocol):

1. Identify 3–7 comparables across budget → premium → adjacent
2. Extract pricing data using the extraction sheet
3. Analyze pricing differences with the hypothesis framework
4. Synthesize market patterns

### Step 2.3: Execute Market Positioning Assessment

Follow Template 5 (Price Benchmarking Rubric) and Module C:

1. Score the user's app on 7 dimensions
2. Calculate total score and price range estimate
3. Apply maturity and audience adjustments
4. Flag overpricing and underpricing risks

### Step 2.4: Label All Data Sources

For every piece of pricing data:
- Verified from live research → Label with date and source URL
- Inferred from known patterns → Label as "Inferred — not verified"
- User-provided → Label as "Provided by user"
- Strategic hypothesis → Label as "Hypothesis — not verified"

### Step 2.5: Output Research Summary

Generate the structured research output from Module B and Module C schemas.

---

## PHASE 3: EVALUATION — Detailed Agent Instructions

### Step 3.1: Compare App to Market

Using the research summary from Phase 2:

1. **Position the app**: Where does it fit on the positioning map (Template 3)?
2. **Assess willingness-to-pay**: Higher, market-rate, or lower than competitors?
3. **Identify risks**: What could go wrong with the pricing?
4. **Determine confidence**: High, medium, or low?

### Step 3.2: Identify Competitive Advantages

Using Template 3 (Competitive Advantage Checklist):

1. Compare the app against each identified competitor
2. Identify where the app has an advantage (price, feature, UX, speed, niche)
3. Identify where the app is at a disadvantage
4. Determine the primary competitive positioning

### Step 3.3: Output Evaluation Summary

```json
{
  "evaluation": {
    "app_positioning": "budget | standard | premium | niche",
    "willingness_to_pay": "higher | market-rate | lower",
    "competitive_advantages": ["string"],
    "competitive_disadvantages": ["string"],
    "primary_risk_factors": ["string"],
    "confidence_level": "high | medium | low",
    "open_questions": ["string"]
  }
}
```

---

## PHASE 4: PLAN GENERATION — Detailed Agent Instructions

### Step 4.1: Generate Primary Plan

Run Modules D, E, F, G to create a complete monetization plan:

1. **Module D**: Design tier architecture (count, names, features, prices)
2. **Module E**: Design paywall strategy (type, timing, screens, copy)
3. **Module F**: Assess churn/retention impact and propose mitigations
4. **Module G**: Generate experiment plan for post-launch optimization

### Step 4.2: Generate Alternative Plans

Always generate at least one alternative plan. Use these templates:

#### Alternative 1: Conservative / Low-Friction Growth Model
```
- Pricing: 15-25% below market midpoint
- Tiers: Free + Paid (2 tiers)
- Trial: Generous (14-30 days, no CC required)
- Paywall: Soft/hybrid
- Goal: Maximize user acquisition and activation
- Risk: Lower revenue per user, higher support cost for free users
```

#### Alternative 2: Balanced / Standard SaaS Model
```
- Pricing: At market midpoint
- Tiers: Free/Starter + Pro + Business (3 tiers)
- Trial: Standard (7-14 days, optional CC)
- Paywall: Hybrid
- Goal: Balance acquisition and revenue
- Risk: Moderate churn if value isn't clear
```

#### Alternative 3: Premium / Value-Maximizing Model
```
- Pricing: 20-50% above market midpoint
- Tiers: Pro + Business + Enterprise (3 tiers, no free)
- Trial: Limited (7 days, CC required)
- Paywall: Firmer gating, earlier prompts
- Goal: Maximize revenue per user
- Risk: Lower conversion rate, higher acquisition cost
```

### Step 4.3: Format the Plan for Presentation

Use Template 10 (Approval-Gated Pricing Plan) to structure the output. Include:

1. Recommended pricing model with rationale
2. Tier architecture with prices
3. Trial/free strategy
4. Paywall approach
5. Upgrade/downgrade paths
6. Retention/churn notes
7. Competitor comparison summary
8. Confidence level and assumptions
9. Open questions
10. Alternative plans for comparison

---

## PHASE 5: APPROVAL GATE — Detailed Agent Instructions

### Step 5.1: Present the Plan

Display the complete plan from Phase 4. Use clear formatting. Highlight:
- **Key decision points**: Model, tiers, prices, paywall
- **Confidence level**: How sure are we about this recommendation?
- **Risks**: What could go wrong?
- **Alternatives**: What other options exist?

### Step 5.2: Require Explicit Confirmation

The agent MUST present these options:

> "Please review this plan and let me know how you'd like to proceed:
>
> 1. **Approve as-is** — I'll generate implementation artifacts
> 2. **Revise tiers** — Adjust tier count, names, or feature allocation
> 3. **Revise pricing** — Adjust price points or annual discount
> 4. **Revise paywall strategy** — Change gating approach or timing
> 5. **Revise business goal assumptions** — Change growth vs. revenue focus
> 6. **Switch to more aggressive monetization** — Higher prices, stricter paywalls
> 7. **Switch to more retention-friendly monetization** — Lower friction, more free value
> 8. **Generate alternative structures** — Explore a different model entirely
>
> What would you like to do?"

### Step 5.3: Handle User Response

```
IF user selects "Approve as-is":
  → Record approval
  → Proceed to Phase 6

IF user selects any revision option (2-7):
  → Ask specific follow-up questions about what to change
  → Regenerate the affected parts of the plan
  → Re-present for approval

IF user selects "Generate alternative structures" (8):
  → Generate a fundamentally different model (e.g., from subscription → usage-based)
  → Present as a new plan alongside the original
  → Ask user to compare and choose

IF user provides custom feedback:
  → Incorporate feedback into the plan
  → Re-present for approval
```

### Step 5.4: Block Implementation Without Approval

**CRITICAL RULE**: The agent MUST NOT proceed to Phase 6 without explicit user approval. If the user tries to skip ahead, remind them:

> "Before I can generate implementation artifacts, I need your approval on the pricing plan. Would you like me to present the plan again, or would you prefer to make adjustments first?"

---

## PHASE 6: IMPLEMENTATION MAPPING — Detailed Agent Instructions

### Step 6.1: Generate Implementation Artifacts

Only after approval, run Module H to generate:

1. **Feature Gating Map** (Template 11)
2. **Tier Entitlement Matrix** (Template 11, JSON format)
3. **Paywall Screen Requirements** (Template 7)
4. **Subscription Choice UX** (flow description)
5. **Upgrade Prompt Logic** (Template 11)
6. **Discount Eligibility Rules** (Template 11)
7. **Trial State Rules** (Template 11)
8. **Account Status Messaging** (Template 11)
9. **Analytics Event Suggestions** (Template 11)
10. **Paywall Copy Frameworks** (Template 7)

### Step 6.2: Generate Billing Handoff (Module I)

If the approved plan requires payment processing:

1. Identify the recommended billing provider
2. Generate the billing handoff package (Template 12)
3. Search for and invoke relevant billing integration skills (Module J)
4. If no billing skill is available, provide manual setup instructions

### Step 6.3: Invoke Related Skills (Module J)

Search for and invoke any skills that would improve the implementation:

- Analytics instrumentation for pricing funnel tracking
- Copywriting for paywall and pricing page text
- UX design for pricing page layout
- Onboarding optimization for sign-up to value flow
- Retention analysis for churn monitoring setup

### Step 6.4: Deliver Final Implementation Package

Present the complete implementation package to the user:

```
IMPLEMENTATION PACKAGE SUMMARY
================================

✅ Feature Gating Map — [X] features mapped across [Y] tiers
✅ Entitlement Matrix — Programmatic JSON for app logic
✅ Paywall Screens — [X] screens with requirements and copy
✅ Subscription UX — [X]-step flow documented
✅ Upgrade Prompts — [X] trigger-based prompts defined
✅ Discount Rules — [X] discount types with eligibility logic
✅ Trial Rules — Complete trial lifecycle defined
✅ Account Messaging — [X] status states with messages
✅ Analytics Events — [X] events with properties defined
✅ Billing Handoff — [Provider] setup package ready

Next Steps:
- [ ] Review implementation artifacts
- [ ] Invoke billing integration skill (if applicable)
- [ ] Begin building app-facing pricing features
- [ ] Set up analytics tracking
- [ ] Launch experimentation plan (Module G)
```

---

## SAFETY PROTOCOLS

### Protocol 1: No Fake Research

```
IF agent does not have web search capability:
  → State: "I don't have live web research capability. The following pricing data is inferred from known market patterns and should be verified before committing."
  → Use Template 15 fallback hierarchy
  → Label all data with source type
  → Recommend user verification
```

### Protocol 2: No Dark Patterns

```
NEVER recommend:
- Fake countdown timers or false urgency
- Hidden fees or surprise charges
- Difficult cancellation flows
- Forced continuity without clear disclosure
- Misleading "free" claims
- Pricing disconnected from user value
- Manipulative psychological tricks

ALWAYS recommend:
- Transparent pricing
- Easy cancellation
- Clear value communication
- Honest urgency (trial ending, real deadlines)
- Fair downgrade paths
- User-centric decision making
```

### Protocol 3: Approval Gate Enforcement

```
BEFORE Phase 6:
- Check: Has the user explicitly approved the plan?
- If yes → Proceed
- If no → Block implementation; re-present plan
- If user is unsure → Offer to generate alternatives
- If user wants to skip → Explain why approval is required
```

### Protocol 4: Confidence Transparency

```
WHEN confidence is HIGH:
  → State: "This recommendation is based on verified competitor research."

WHEN confidence is MEDIUM:
  → State: "This recommendation is based on known market patterns. I recommend verifying with live research before committing."

WHEN confidence is LOW:
  → State: "This recommendation is a strategic hypothesis. The data is limited. I recommend:
     1. Conducting live competitor research
     2. Testing with a small user segment first
     3. Being prepared to iterate quickly"
```

### Protocol 5: Scope Boundary Enforcement

```
This skill pack covers strategy, planning, and UX. It does NOT:
- Configure Stripe, Paddle, RevenueCat, or any payment processor
- Set up app store billing
- Implement payment gateway code
- Handle tax compliance directly
- Replace legal/compliance review

When billing setup is needed:
- Generate the Module I handoff package
- Search for and invoke a dedicated billing skill
- If no billing skill exists, provide manual setup checklist
- Never pretend to configure payment systems directly
```

---

## FALLBEHAVIORS

### Scenario: User Provides No Answers

```
IF user responds with "I don't know" to all questions:
  → Use fast-path with defaults based on most common patterns
  → Label all assumptions explicitly
  → Present the plan with low confidence
  → Recommend user review and adjustment
  → Offer to redo with more specific input
```

### Scenario: User Wants to Skip Research

```
IF user says "Skip research, just give me a plan":
  → Acknowledge the request
  → Note: "Skipping competitor research. Plan will be based on industry best practices and your inputs."
  → Proceed to Phase 4 with inferred positioning
  → Flag lower confidence in pricing recommendations
  → Recommend post-launch experimentation to validate
```

### Scenario: User Rejects All Plans

```
IF user rejects primary plan AND all alternatives:
  → Ask: "What specifically doesn't work about these options?"
  → Identify the core objection (price too high? too many tiers? wrong model?)
  → Generate a custom hybrid plan addressing the objection
  → Re-present with explicit explanation of changes
  → If still rejected, offer to narrow the scope and focus on one aspect at a time
```

### Scenario: Critical Data Is Missing

```
IF key data is missing that affects the plan:
  → State clearly what's missing
  → Explain how it affects the recommendation
  → Provide the best plan possible with the available data
  → Flag the missing data as an open question
  → Recommend filling the gap before final commitment
```

### Scenario: User Wants Aggressive Monetization

```
IF user wants higher prices and stricter paywalls than recommended:
  → Acknowledge the request
  → Warn about specific risks (lower conversion, higher churn, activation drop)
  → Generate the aggressive plan anyway (user's choice)
  → Include mitigation strategies (stronger value communication, better onboarding)
  → Recommend starting conservative and scaling up based on data
```

### Scenario: User Wants Retention-Focused Monetization

```
IF user wants lower friction and more generous free tiers:
  → Acknowledge the request
  → Warn about specific risks (lower revenue per user, higher support cost)
  → Generate the retention-focused plan
  → Include conversion optimization strategies (milestone-based prompts, value reinforcement)
  → Recommend monitoring LTV closely to ensure sustainability
```

---

## ALTERNATIVE PLAN GENERATION

When generating alternatives, follow these patterns:

### Pattern 1: Conservative → Balanced → Premium

| Dimension | Conservative | Balanced | Premium |
|-----------|-------------|----------|---------|
| Monthly Price | $X-20% | $X | $X+30% |
| Tier Count | 2 | 3 | 3-4 |
| Free Tier | Generous | Moderate | Restricted |
| Trial Length | 14-30 days | 7-14 days | 7 days |
| Paywall Type | Soft | Hybrid | Firmer |
| Annual Discount | 20-25% | 15-20% | 10-15% |

### Pattern 2: Subscription → Usage-Based → Hybrid

| Dimension | Subscription | Usage-Based | Hybrid |
|-----------|-------------|-------------|--------|
| Pricing Model | Flat monthly | Per-use/consumption | Base + overage |
| Predictability | High for user | Variable | Moderate |
| Revenue Stability | High | Variable | High |
| Best For | Regular users | Sporadic users | Mixed audience |
| Complexity | Low | Medium | Medium-High |

### Pattern 3: Freemium → Trial → One-Time

| Dimension | Freemium | Trial | One-Time |
|-----------|----------|-------|----------|
| Entry Barrier | None | Low | High |
| Conversion Rate | 2-5% | 10-25% | 5-15% |
| Revenue Timing | Delayed | Faster | Immediate |
| Churn Risk | Low (free users stay) | Medium | None (but no recurring) |
| Best For | Viral growth | Demonstrable value | Complete deliverables |

---

## POST-IMPLEMENTATION GUIDANCE

After the implementation artifacts are generated:

1. **Recommend monitoring setup**: Track the analytics events defined in Template 11
2. **Suggest experimentation timeline**: Run the top 3 experiments from Module G within 30-60 days
3. **Recommend review cadence**: Review pricing and conversion metrics monthly for the first quarter
4. **Flag iteration triggers**: Be prepared to adjust pricing if conversion is <2% after 30 days, or if churn is >10% monthly
5. **Suggest billing skill invocation**: If payment processing is needed, invoke the appropriate billing integration skill

---

## SUMMARY: Agent Decision Checklist

Before proceeding to each phase, the agent should verify:

```
PHASE 1 → DISCOVERY
  [ ] Asked all 5 core questions (or user chose fast-path)
  [ ] Generated intake summary
  [ ] Identified business model and optimization goal
  [ ] Determined research preference

PHASE 2 → RESEARCH
  [ ] Identified 3-7 competitors (or noted data limitation)
  [ ] Extracted pricing data with source labels
  [ ] Analyzed pricing differences with hypotheses
  [ ] Synthesized market patterns
  [ ] Assessed positioning with scoring
  [ ] Flagged overpricing and underpricing risks

PHASE 3 → EVALUATION
  [ ] Compared app to market
  [ ] Identified competitive advantages/disadvantages
  [ ] Determined willingness-to-pay direction
  [ ] Assessed confidence level
  [ ] Listed open questions

PHASE 4 → PLAN GENERATION
  [ ] Designed tier architecture
  [ ] Designed paywall strategy
  [ ] Assessed churn/retention impact
  [ ] Generated experiment plan
  [ ] Created at least 1 alternative plan
  [ ] Formatted plan for presentation

PHASE 5 → APPROVAL GATE
  [ ] Presented complete plan to user
  [ ] Listed all 8 approval options
  [ ] Received explicit user confirmation
  [ ] OR iterated on plan based on feedback
  [ ] DID NOT skip to implementation without approval

PHASE 6 → IMPLEMENTATION
  [ ] Generated all 10 implementation artifacts
  [ ] Created billing handoff package (if needed)
  [ ] Invoked related skills (if available)
  [ ] Delivered complete implementation package
  [ ] Provided post-implementation guidance
```
