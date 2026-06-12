# Pricing, Paywalls, and Monetization Strategy Skill Pack

## Complete Package

A modular, implementation-ready skill pack for app-building agents in vibe-coding workflows. Enables agents to **design, research, plan, compare, validate, and implement** pricing strategy, paywalls, subscription tiers, upsells, retention-linked pricing, and conversion-oriented monetization structures.

> ⚠️ **SCOPE BOUNDARY:** This is a **strategic + product-UX** focused pack. It prepares handoff instructions for billing tools but does NOT replace dedicated payment processor configuration skills (Stripe, Paddle, RevenueCat, App Store Billing, Google Play Billing).

---

## Package Structure

```
pricing-monetization-skill-pack/
├── README.md                          ← This overview & quick start
├── WORKFLOW.md                        ← Mandatory 6-phase execution flow
├── MODULES.md                         ← All 14 module specifications
├── TEMPLATES.md                       ← 15 reusable frameworks & checklists
├── AGENT_EXECUTION_GUIDE.md           ← Step-by-step agent instructions
├── ALTERNATIVES.md                    ← 6 alternative plan generators
├── PRICING_STRATEGY_GUIDE.md          ← 25 strategy reference topics
├── IMPLEMENTATION_ARTIFACTS.md        ← 10 build-ready artifact specs
│
└── modules/
    ├── 01-monetization-intake.md      ← Module A: Discovery questions
    ├── 02-competitor-research.md      ← Module B: Market analysis
    ├── 03-market-positioning.md       ← Module C: Segment placement
    ├── 04-tier-design.md              ← Module D: Tier architecture
    ├── 05-paywall-design.md           ← Module E: Gating strategy
    ├── 06-churn-retention.md          ← Module F: Retention analysis
    ├── 07-experimentation.md          ← Module G: A/B testing
    ├── 08-implementation-mapping.md   ← Module H: Build artifacts
    ├── 09-billing-handoff.md          ← Module I: Payment setup
    ├── 10-skill-connector.md          ← Module J: Cross-skill orchestration
    ├── 11-quality-assessment.md       ← Module K: App quality scoring ⭐
    ├── 12-dynamic-pricing-iteration.md ← Module L: Continuous adjustment ⭐
    ├── 13-competitive-differentiation.md ← Module M: Moat analysis ⭐
    └── 14-market-validation-testing.md   ← Module N: Pre-launch testing ⭐
```

⭐ = Critical additions for autonomous agent pricing accuracy

### Module Index (14 Modules)

| # | Module | File | Purpose | Phase |
|---|--------|------|---------|-------|
| **A** | Monetization Intake | `01-monetization-intake.md` | Ask 5 core questions; determine guided vs. fast-path | Phase 1 |
| **B** | Competitor Pricing Research | `02-competitor-research.md` | Research budget → premium; extract pricing logic | Phase 2 |
| **C** | Market Positioning & Benchmark | `03-market-positioning.md` | Place app against market segments; flag pricing risks | Phase 2-3 |
| **D** | Tier Design | `04-tier-design.md` | Design tier count, names, features, limits, price anchors | Phase 4 |
| **E** | Paywall Design Strategy | `05-paywall-design.md` | Timing, triggers, screen count, gating approaches, copy | Phase 4 |
| **F** | Churn, Retention & Conversion | `06-churn-retention.md` | Impact on activation, churn, downgrades; save offers | Phase 4 |
| **G** | Experimentation & Optimization | `07-experimentation.md` | A/B tests, staged rollouts, PIE scoring | Phase 4-6 |
| **H** | Implementation Mapping | `08-implementation-mapping.md` | Convert approved strategy into buildable artifacts | Phase 6 |
| **I** | Billing/Processor Handoff | `09-billing-handoff.md` | Provider selection, sync strategy, integration checklist | Phase 6 |
| **J** | Skill Bank Connector | `10-skill-connector.md` | Search/invoke related skills for enhanced outcomes | All phases |
| **K** | Quality Assessment | `11-quality-assessment.md` | Score app quality; adjust pricing for maturity | Phase 2-3 |
| **L** | Dynamic Pricing Iteration | `12-dynamic-pricing-iteration.md` | Continuous pricing adjustment based on signals | Post-launch |
| **M** | Competitive Differentiation | `13-competitive-differentiation.md` | Moat analysis; competitive positioning matrix | Phase 3 |
| **N** | Market Validation Testing | `14-market-validation-testing.md` | Pre-launch testing; willingness-to-pay validation | Phase 4 |

---

## Enforced Workflow

```
PHASE 1: DISCOVERY ─────────────────────► Module A
  │
PHASE 2: RESEARCH ──────────────────────► Modules B + C + K
  │                                      (Quality assessment adjusts pricing)
PHASE 3: EVALUATION ───────────────────► Modules C + K + M
  │                                      (Differentiation analysis validates positioning)
PHASE 4: PLAN GENERATION (MANDATORY) ──► Modules D + E + F + G + N
  │                                      (Market validation tests pricing assumptions)
PHASE 5: APPROVAL GATE ────────────────► Present plan; require explicit confirmation
  │                                      (Blocks implementation without approval)
PHASE 6: IMPLEMENTATION ───────────────► Modules H + I + J
  │
POST-LAUNCH: ITERATION ────────────────► Module L
                                       (Continuous adjustment based on signals)
```

---

## Absolute Rules (Hard Constraints)

1. **PLAN-FIRST IS MANDATORY:** The skill MUST invoke a planning phase first. It must never directly implement pricing structures without generating a monetization plan and requiring user review/approval.

2. **PRICING APPROVAL GATE:** No implementation actions until the user approves: monetization model, pricing tiers, price points, billing cadence, free/trial structure, core paywall approach, upgrade/downgrade logic, retention assumptions.

3. **NO FAKE RESEARCH:** If competitor pricing research was not actually performed, the agent MUST say so clearly. Label all inferred data as "strategic hypothesis — not verified research."

4. **STRATEGIC + UX FOCUSED:** May prepare handoff instructions for billing tools, but must not become a Stripe/Paddle/RevenueCat setup pack. Connect via other skills.

5. **MINIMAL INTAKE:** Ask only the most important starting questions (max 5). Offer a fast-path mode where the agent makes a recommended structure and the user edits later.

6. **FULL-SPECTRUM COMPETITOR ANALYSIS:** Must look at low-cost alternatives, mid-range competitors, premium/high-end competitors, and adjacent-category substitutes. Investigate WHY price differences exist.

7. **QUALITY-ADJUSTED PRICING:** Module K prevents pricing an MVP at premium levels. Pricing must be adjusted for actual product maturity, not just competitor prices.

8. **RETENTION & CHURN INCLUDED:** Pricing is not static. Include guidance on churn risk, tier complexity risk, trial friction, conversion friction, retention-sensitive packaging, feature gating mistakes, onboarding-to-paid transition, and pricing psychology.

9. **VALIDATE BEFORE LAUNCH:** Module N tests pricing assumptions with real user signals before committing.

10. **ITERATE POST-LAUNCH:** Module L continuously adjusts pricing based on conversion, churn, and revenue signals.

---

## Quick Start for Agents

When a user invokes this skill pack, the master agent should:

1. **Run Module A** (Monetization Intake) — ask the 5 core questions
2. **Run Module B** — Research competitors (or note if unavailable)
3. **Run Module K** — Assess app quality and maturity
4. **Run Module C** — Position against market segments
5. **Run Module M** — Analyze competitive differentiation
6. **Run Module N** — Validate pricing assumptions (if possible)
7. **Run Modules D–G** for tier design, paywall strategy, retention, and experimentation
8. **Present the consolidated plan** for Phase 5 approval
9. **After approval, run Module H** (Implementation Mapping)
10. **Use Modules I–J** — Handle billing and skill coordination
11. **Post-launch, run Module L** — Iterate based on signals

---

## The 5 Core Intake Questions

1. "What kind of monetization are you aiming for: one-time payment, subscription, usage-based, freemium, hybrid, or would you like me to recommend the best fit?"
2. "Do you already have a target price range in mind, or should I propose one from market research?"
3. "How many tiers do you want: one, two, three, more, or would you like me to recommend the best structure?"
4. "Who is your target customer, and what is the app's core outcome or value?"
5. "Would you like me to research competitors and propose a full pricing/paywall plan for your review before implementation?"

**Always offer the fast-path:** "If you'd like, I can propose a full recommended monetization structure now and you can adjust it after review."

---

## Approval Gate Options

When presenting the plan (Phase 5), the agent MUST offer these choices:

1. **Approve as-is** — Proceed to implementation
2. **Revise tiers** — Adjust tier count, names, or feature allocation
3. **Revise pricing** — Adjust price points or annual discount
4. **Revise paywall strategy** — Change gating approach or timing
5. **Revise business goal assumptions** — Change growth vs. revenue focus
6. **Switch to more aggressive monetization** — Higher prices, stricter paywalls
7. **Switch to more retention-friendly monetization** — Lower friction, more free value
8. **Generate alternative structures** — Explore a different model entirely

**If the user does not approve, the agent MUST NOT proceed to Phase 6.**

---

## Key Capabilities for Autonomous Agents

### 1. Quality-Aware Pricing (Module K)
Agents don't just compare feature lists — they evaluate:
- Feature completeness and depth
- UX/UI quality
- Performance and reliability
- Onboarding experience
- Brand and trust signals
- Support and documentation

**Result:** Pricing adjusted for actual product maturity, not just competitor prices.

### 2. Differentiation Analysis (Module M)
Agents assess competitive moats:
- Technical moat (proprietary technology)
- Switching cost moat (how hard to leave)
- Network effect moat (value grows with users)
- Brand moat (recognition and trust)
- Economic moat (cost advantages)

**Result:** Pricing power determined by actual differentiation, not assumptions.

### 3. Market Validation (Module N)
Agents test pricing before committing:
- Willingness-to-pay surveys
- Landing page pricing tests
- Competitor user interviews
- Fake door / smoke tests
- Early adopter pricing interviews

**Result:** Pricing validated with real user signals, not just theory.

### 4. Dynamic Iteration (Module L)
Agents continuously adjust pricing based on:
- Conversion rate signals
- Churn rate signals
- Revenue signals
- External market factors
- Product evolution

**Result:** Pricing evolves with the product and market, staying accurate over time.

---

## Alternative Plans

The pack supports generation of 6 distinct monetization plan types:

| Plan | Best For | Reference |
|------|----------|-----------|
| Conservative / Low-Friction | Growth-focused, new products | `ALTERNATIVES.md` — Alternative A |
| Balanced / Standard SaaS | Most products, balanced approach | `ALTERNATIVES.md` — Alternative B |
| Premium / Value-Maximizing | Differentiated products, B2B | `ALTERNATIVES.md` — Alternative C |
| Usage-Based / Consumption | Variable usage, fair pricing | `ALTERNATIVES.md` — Alternative D |
| One-Time Purchase | Simple tools, deliverables | `ALTERNATIVES.md` — Alternative E |
| Hybrid | Multiple audiences, flexibility | `ALTERNATIVES.md` — Alternative F |

---

## Pricing Strategy Topics Covered (25 total)

See `PRICING_STRATEGY_GUIDE.md` for complete coverage:

1. One-time vs. recurring subscription
2. Monthly vs. annual vs. quarterly billing
3. Usage-based / consumption pricing
4. Credit-based systems
5. Seat-based / team pricing
6. Free trial vs. free plan vs. no free access
7. Hard vs. soft paywalls
8. Feature gating vs. usage gating
9. Launch pricing strategy
10. Premium positioning
11. Low-friction entry pricing
12. Decoy tier logic
13. Plan naming strategy
14. Founder-led early pricing
15. Regional pricing considerations
16. B2B custom pricing / contact sales
17. Enterprise not-yet-priced placeholders
18. Cancellation friction ethics and retention-safe tactics
19. Introductory offers
20. Limited-time offers
21. Onboarding-linked upsells
22. Value metric selection
23. Price anchoring
24. Pricing page structure
25. Pricing psychology (improves vs. harms retention)

---

## Templates Available (15 total)

See `TEMPLATES.md` for all templates:

1. Monetization intake prompt set
2. Competitor research protocol
3. Pricing comparison framework
4. Pricing model decision tree
5. Price benchmarking rubric
6. Tier design framework
7. Paywall design framework
8. Retention/churn pricing diagnostic
9. Experimentation plan templates
10. Approval-gated pricing plan template
11. Implementation artifact templates
12. Billing handoff template
13. Skill-bank dependency/invocation guide
14. Safety/limitations notes
15. Insufficient market data protocol

---

## Implementation Artifacts (10 types)

See `IMPLEMENTATION_ARTIFACTS.md` for complete artifact specifications:

1. **Feature Gating Map** — Maps each feature to the tier(s) that have access
2. **Tier Entitlement Matrix** — Structured JSON for programmatic entitlement checking
3. **Paywall Screen Requirements** — What screens, copy, and elements are needed
4. **Subscription Choice UX** — Plan comparison layout and flow
5. **Upgrade Prompt Logic** — When and how to prompt upgrades
6. **Discount Eligibility Rules** — Who qualifies for what discounts
7. **Trial State Rules** — Trial start, end, conversion, expiration behavior
8. **Account Status Messaging** — Free, trial, paid, expired, downgraded states
9. **Analytics Event Suggestions** — What to track for pricing funnel measurement
10. **Paywall Copy Frameworks** — Suggested messaging structures

---

## Safety & Limitations

- **Do not** turn this into a payment gateway configuration pack
- **Do not** assume billing-provider-specific implementation unless a separate billing skill is invoked
- **Do not** fabricate market research
- **Do not** skip the planning and approval gate
- **Do not** ask excessive upfront questions
- **Do not** recommend manipulative dark-pattern behavior
- **Do not** design pricing disconnected from user value, retention, or market context
- **Always** label data source (verified, inferred, user-provided)
- **Always** require explicit approval before implementation
- **Always** include quality-adjusted pricing (Module K)
- **Always** validate before launch when possible (Module N)
- **Always** iterate post-launch (Module L)

---

## Success Criteria

A successful execution of this skill pack will let an app-building agent:

- ✅ Quickly understand the app and monetization goal
- ✅ Research or compare the market (with clear data quality labeling)
- ✅ Assess app quality and maturity to adjust pricing accordingly
- ✅ Analyze competitive differentiation to determine pricing power
- ✅ Validate pricing assumptions with real user signals before launch
- ✅ Recommend strong pricing structures with rationale
- ✅ Explain why the recommendations make sense
- ✅ Generate alternatives for comparison
- ✅ Protect the user with a mandatory review gate
- ✅ Produce implementation-ready pricing/paywall artifacts
- ✅ Coordinate with related skills for billing, analytics, and UX
- ✅ Continuously iterate pricing based on real signals post-launch
- ✅ Improve business outcomes without blindly copying competitors

---

## File Size Summary

| Category | Files | Total Lines |
|----------|-------|-------------|
| Root documentation | 8 | ~5,500 |
| Module specifications | 14 | ~3,200 |
| **Total** | **22** | **~8,700+** |

This package is designed to be self-contained, modular, and reusable. Each module can be invoked independently or as part of the complete workflow.
