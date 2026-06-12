# MODULES.md — Complete Module Specifications

All 14 modules of the Pricing, Paywalls, and Monetization Strategy Skill Pack.

---

## TABLE OF CONTENTS

| # | Module | File | Purpose | Phase |
|---|--------|------|---------|-------|
| **A** | [Monetization Intake](#module-a-monetization-intake-skill) | `01-monetization-intake.md` | Ask 5 core questions; determine guided vs. fast-path | Phase 1 |
| **B** | [Competitor Pricing Research](#module-b-competitor-pricing-research-skill) | `02-competitor-research.md` | Research budget → premium competitors; extract pricing logic | Phase 2 |
| **C** | [Market Positioning & Benchmark](#module-c-market-positioning--price-benchmark-skill) | `03-market-positioning.md` | Place app against market segments; flag pricing risks | Phase 2-3 |
| **D** | [Tier Design](#module-d-tier-design-skill) | `04-tier-design.md` | Design tier count, names, features, limits, anchors | Phase 4 |
| **E** | [Paywall Design Strategy](#module-e-paywall-design-strategy-skill) | `05-paywall-design.md` | Timing, triggers, screen count, copy frameworks | Phase 4 |
| **F** | [Churn, Retention & Conversion](#module-f-churn-retention-and-conversion-strategy-skill) | `06-churn-retention.md` | Impact on activation, churn, downgrades; save offers | Phase 4 |
| **G** | [Experimentation & Optimization](#module-g-experimentation--optimization-skill) | `07-experimentation.md` | A/B tests, staged rollouts, PIE scoring | Phase 4-6 |
| **H** | [Implementation Mapping](#module-h-implementation-mapping-skill) | `08-implementation-mapping.md` | Feature gating, entitlements, prompts, analytics | Phase 6 |
| **I** | [Billing/Processor Handoff](#module-i-billingprocessor-handoff-skill) | `09-billing-handoff.md` | Provider selection, sync strategy, integration checklist | Phase 6 |
| **J** | [Skill Bank Connector](#module-j-skill-bank-connector) | `10-skill-connector.md` | Search/invoke related skills for enhanced outcomes | All phases |
| **K** | Quality Assessment | `11-quality-assessment.md` | Score app quality; adjust pricing for maturity | Phase 2-3 |
| **L** | Dynamic Pricing Iteration | `12-dynamic-pricing-iteration.md` | Continuous pricing adjustment based on user signals | Post-launch |
| **M** | Competitive Differentiation | `13-competitive-differentiation.md` | Moat analysis; competitive positioning matrix | Phase 3 |
| **N** | Market Validation Testing | `14-market-validation-testing.md` | Pre-launch testing; willingness-to-pay validation | Phase 4 |

> Modules K–N are critical additions for autonomous agent pricing accuracy.

---

## MODULE A: Monetization Intake Skill

### Purpose
Ask the minimum critical questions needed to frame pricing strategy. Determine whether the user wants guided setup or a full recommendation (fast-path).

### When to Invoke
**Always invoke first.** This is the entry point for the entire skill pack.

### Required Inputs
None. The agent initiates the intake conversation.

### Optional Inputs
- App name
- App description (if already known)
- Known competitors (if user mentions them upfront)

### Core Questions (Always Ask — Compact Set)

1. **Monetization Model Preference**
   > "What kind of monetization are you aiming for: one-time payment, subscription, usage-based, freemium, hybrid, or would you like me to recommend the best fit?"

2. **Target Price Range**
   > "Do you already have a target price range in mind, or should I propose one from market research?"

3. **Tier Structure**
   > "How many tiers do you want: one, two, three, more, or would you like me to recommend the best structure?"

4. **Target Customer & Core Value**
   > "Who is your target customer, and what is the app's core outcome or value?"

5. **Research & Planning Preference**
   > "Would you like me to research competitors and propose a full pricing/paywall plan for your review before implementation?"

### Fast-Path Offer (Always Include)
> "If you'd like, I can propose a full recommended monetization structure now and you can adjust it after review."

### Follow-Up Questions (Only If Needed)
- "Is this B2C, B2B, prosumer, creator-focused, internal business tool, consumer utility, SaaS, AI product, marketplace, or something else?"
- "Are there known competitors you want included?"
- "Should the app optimize more for fast growth, revenue per user, retention, or premium positioning?"
- "Do you want a free trial, free plan, one-time unlock, annual billing, or do you have no preference?"

### Decision Logic
```
IF user provides answers to all core questions:
  → Build intake summary
  → Proceed to Phase 2 (Research) IF research requested
  → Proceed to Phase 4 (Plan Generation) IF fast-path chosen

IF user chooses fast-path:
  → Use reasonable defaults based on app type
  → Label all assumptions explicitly
  → Proceed to Phase 4

IF user provides partial answers:
  → Fill gaps with reasonable assumptions
  → Label assumptions explicitly
  → Proceed to Phase 4

IF user provides no answers:
  → Ask the 5 core questions again
  → Offer fast-path as fallback
```

### Output Schema
```json
{
  "intake_summary": {
    "app_name": "string or null",
    "app_type": "string",
    "target_audience": "string",
    "core_value_proposition": "string",
    "monetization_preference": "one-time | subscription | usage-based | freemium | hybrid | recommend",
    "target_price_range": "string or null",
    "tier_preference": "one | two | three | more | recommend",
    "research_requested": "boolean",
    "fast_path_chosen": "boolean",
    "business_model": "B2C | B2B | prosumer | creator | internal | marketplace | other",
    "optimization_goal": "growth | revenue | retention | premium",
    "known_competitors": ["string"],
    "billing_preference": "free-trial | free-plan | one-time-unlock | annual | no-preference | null",
    "assumptions_made": ["string"]
  }
}
```

### Dependencies
- Module B: Competitor Pricing Research (if research requested)
- Module J: Skill Bank Connector (for additional context skills)

### Failure / Fallback Behavior
| Scenario | Fallback |
|----------|----------|
| User is unresponsive | Offer fast-path with defaults |
| User gives vague answers | Make best-effort assumptions and label them |
| App type is unclear | Ask one clarifying question about the app's primary function |
| User says "I don't know" | Recommend based on the most common pattern for similar apps |

---

## MODULE B: Competitor Pricing Research Skill

### Purpose
Identify comparable apps/products/services, compare pricing across budget → mid → premium tiers, analyze billing cadences, free structures, trials, paywalls, feature caps, and extract reasons for pricing differences.

### When to Invoke
After Phase 1 (Discovery) when the user has requested competitor research, or during Phase 2 (Research) as part of the standard workflow.

### Required Inputs
- App category/type (from Module A intake)
- Known competitors (if any, from Module A)
- Target audience (from Module A)

### Optional Inputs
- User-specified competitors to prioritize
- Geographic market focus
- Specific features to compare

### Research Protocol

#### Step 1: Identify Comparables
Aim for **3–7 total comparables** across these categories:

| Category | What to Look For |
|----------|------------------|
| **Direct Competitors** | Products solving the same problem for the same audience |
| **Budget Alternatives** | Lower-priced products offering subset of features or targeting price-sensitive users |
| **Mid-Market** | Standard-priced products with balanced feature sets |
| **Premium Competitors** | Higher-priced products with advanced features, brand trust, or enterprise positioning |
| **Adjacent Substitutes** | Different products that could partially substitute |

#### Step 2: Extract Pricing Data
For each competitor, gather:

| Data Point | Description |
|------------|-------------|
| **Pricing levels** | Exact prices or ranges per tier |
| **Free vs paid structure** | Is there a free tier? What's included? |
| **Monthly vs annual billing** | Both offered? Annual-only? |
| **Annual discount %** | Typically 15–25% off monthly |
| **Trial structure** | Length, requires payment method or not |
| **Freemium scope** | What can free users actually do? |
| **Tier names & segmentation** | How do they name and divide tiers? |
| **Feature packaging** | What's in each tier? |
| **User seat limits** | Per-user pricing? Team limits? |
| **Usage quotas** | Message limits, credit caps, task limits, storage limits |
| **AI-specific limits** | Token limits, generation caps, model access (if applicable) |
| **Collaboration features** | Team features, sharing, permissions |
| **Premium support** | SLA, dedicated support, priority handling |
| **Business/Enterprise pricing** | "Contact sales" or listed? |
| **Lifetime deals** | Any one-time purchase option? |
| **Onboarding-to-paywall timing** | How quickly do they ask for payment? |
| **Paywall placement & frequency** | Where and how often do paywalls appear? |

#### Step 3: Analyze Pricing Differences

**Reasons Competitors May Charge MORE:**
Stronger brand recognition and trust · Better or more reliable outcomes · Broader feature set · Team/business/enterprise utility · Network effects · Deeper automation · More trust signals/compliance · Stronger niche positioning · Higher switching costs · Superior UX/onboarding · More obvious ROI · Larger customer base · Established market position

**Reasons Competitors May Charge LESS:**
Growth-focused funnel strategy · Fewer features or narrower scope · Targets price-sensitive audience · Self-serve approach with less support · Lower differentiation · Lower brand power · Commoditized category · Intentional low-price disruption · Less mature product

> ⚠️ **IMPORTANT:** If evidence is not explicit, clearly label these as **"strategic hypotheses, not verified facts."**

#### Step 4: Synthesize Patterns
- Typical price ranges for this category
- Common tier counts and names
- Standard free/trial approaches
- Feature gating norms
- Annual discount conventions
- Usage-based pricing prevalence

### Research Behavior

#### If Web Search Is Available and Permitted
- Use web search to find current competitor pricing pages
- Record the date of research
- Note URLs or sources for reference
- If pricing is behind login or "contact sales," note that and estimate from public information or reviews

#### If Web Search Is NOT Available
- Rely on known market patterns from training data
- Use user-provided competitor information
- Ask the user to provide competitor names or pricing if they have specific concerns
- Label all findings as **"Inferred from known market patterns — not live research"**

### Output Schema
```json
{
  "competitor_research": {
    "research_date": "YYYY-MM-DD",
    "research_method": "web-search | inferred-patterns | user-provided",
    "competitors": [
      {
        "name": "string",
        "category": "budget | mid-market | premium | adjacent",
        "pricing": {
          "free_tier": "boolean",
          "free_tier_scope": "string",
          "trial": "none | days-X | requires-card | no-card-required",
          "tiers": [
            {
              "name": "string",
              "monthly_price": "number or null",
              "annual_price": "number or null",
              "annual_discount_pct": "number or null",
              "key_features": ["string"],
              "usage_limits": "string or null",
              "seat_limits": "string or null"
            }
          ],
          "enterprise_pricing": "listed | contact-sales | null",
          "lifetime_option": "boolean"
        },
        "paywall_approach": "hard | soft | hybrid",
        "onboarding_to_paywall": "string",
        "price_reasoning_hypothesis": "string",
        "source_url": "string or null"
      }
    ],
    "market_patterns": {
      "typical_price_range_low": "string",
      "typical_price_range_mid": "string",
      "typical_price_range_high": "string",
      "common_tier_count": "number",
      "common_annual_discount": "percentage",
      "free_model_prevalence": "string",
      "usage_based_prevalence": "string"
    },
    "confidence_level": "high | medium | low",
    "data_quality_notes": "string"
  }
}
```

### Dependencies
- Module C: Market Positioning & Price Benchmark (consumes this output)
- Module J: Skill Bank Connector (may invoke market research or web search skills)

### Failure / Fallback Behavior
| Scenario | Fallback |
|----------|----------|
| No competitors found in category | Expand to adjacent categories; label clearly |
| Pricing behind login/enterprise-only | Estimate from public sources; label as estimate |
| Web search unavailable | Use inferred patterns; label as such |
| User provides no competitor names | Suggest likely competitors based on app category |
| Category is too new/niche | Look at analogous categories; state analogies explicitly |

### Safety & Uncertainty Labeling Rules
- Never present inferred data as verified research
- Always state: "The following competitor pricing data is [verified from live research on DATE / inferred from known market patterns / provided by user]"
- When making strategic hypotheses about pricing rationale, prefix with "Strategic hypothesis — not verified"
- If confidence is low, state what additional data would improve the analysis

---

## MODULE C: Market Positioning & Price Benchmark Skill

### Purpose
Place the user's app against budget, standard, premium, and niche value positions. Estimate where the app most credibly fits and flag risks of overpricing or underpricing.

### When to Invoke
After Module B (Competitor Pricing Research) or when the user skips research but needs pricing guidance. Always runs during Phase 3 (Evaluation).

### Required Inputs
- Output from Module A: Intake Summary (app type, audience, value proposition)
- Output from Module B: Competitor Research (if available), OR inferred market patterns

### Optional Inputs
- User's desired market positioning (budget, mid, premium, niche)
- Product maturity level (new, growing, established)
- Known differentiators or unique features

### Positioning Framework

#### Market Segment Matrix

| Segment | Price Level | Target Audience | Value Expectation | Feature Expectation |
|---------|-------------|-----------------|-------------------|---------------------|
| **Budget** | Low | Price-sensitive, casual, individual | "Good enough" | Core features only |
| **Standard** | Mid-market | General users, small teams, prosumers | Reliable, complete | Well-rounded, competitive |
| **Premium** | High | Professionals, businesses, enterprises | Superior outcomes, trust | Advanced features, support |
| **Niche** | Variable | Specific use-case audience | Specialized value | Tailored features, domain expertise |

#### Positioning Assessment (Score 1-5 per dimension)

| Dimension | Notes |
|-----------|-------|
| Feature completeness vs. market | More features = higher pricing ceiling |
| Brand maturity and trust signals | New brand = pricing discount expected |
| Audience willingness-to-pay | B2B > prosumer > consumer generally |
| Value obviousness (time-to-value) | Faster value = easier pricing |
| Differentiation from alternatives | Unique = pricing power; commodity = price pressure |
| Switching cost for users | High switching cost = pricing retention |
| Outcome measurability (ROI clarity) | Measurable ROI = higher pricing support |

#### Price Range Estimation

1. **Find the market midpoint**: Average price of mid-market competitors
2. **Adjust upward or downward** based on positioning scores:
   - Total score ≥ 24: Price at or above market midpoint
   - Total score 18–23: Price at market midpoint
   - Total score 12–17: Price below market midpoint
   - Total score < 12: Consider freemium or very low entry pricing
3. **Apply maturity discount** if product is new:
   - 0–6 months old: -20% to -30% from estimated range
   - 6–12 months old: -10% to -15%
   - 12+ months old: 0% adjustment
4. **Apply audience multiplier**:
   - B2B / Enterprise: ×1.5–2.0× consumer equivalent
   - Prosumer: ×1.2–1.5×
   - Consumer: ×1.0 (baseline)

### Overpricing Risk Flags

| Flag | Risk Level |
|------|------------|
| Pricing above premium competitors without premium features | 🔴 High |
| High price + new brand + no trial | 🔴 High |
| Complex pricing with unclear value | 🟡 Medium |
| No free tier in a free-dominated category | 🟡 Medium |
| Annual-only pricing in a new category | 🟡 Medium |

### Underpricing Risk Flags

| Flag | Risk Level |
|------|------------|
| Pricing significantly below budget competitors | 🔴 High |
| Free tier that includes all core value | 🔴 High |
| No premium tier for B2B audience | 🟡 Medium |
| Single low-priced tier | 🟡 Medium |
| No annual billing option | 🟡 Medium |

### Output Schema
```json
{
  "market_positioning": {
    "recommended_segment": "budget | standard | premium | niche",
    "positioning_scores": {
      "feature_completeness": "1-5",
      "brand_maturity": "1-5",
      "audience_willingness_to_pay": "1-5",
      "value_obviousness": "1-5",
      "differentiation": "1-5",
      "switching_cost": "1-5",
      "outcome_measurability": "1-5"
    },
    "total_score": "number (out of 35)",
    "estimated_price_range": {
      "monthly_low": "number",
      "monthly_high": "number",
      "annual_low": "number",
      "annual_high": "number",
      "currency": "USD"
    },
    "adjustments_applied": {
      "maturity_discount_pct": "number",
      "audience_multiplier": "number",
      "reason": "string"
    },
    "overpricing_risks": ["string"],
    "underpricing_risks": ["string"],
    "positioning_confidence": "high | medium | low",
    "notes": "string"
  }
}
```

### Dependencies
- Module B: Competitor Pricing Research (primary input)
- Module D: Tier Design Skill (consumes this output)

---

## MODULE D: Tier Design Skill

### Purpose
Decide how many tiers to recommend, determine what features/limits belong in each tier, propose price anchors and differentiation logic, and design free, starter, pro, business, enterprise, lifetime, or usage tiers where appropriate.

### When to Invoke
After Module C (Market Positioning) during Phase 4 (Plan Generation), or when the user asks specifically about tier structure.

### Required Inputs
- App type & audience (from Module A)
- Competitor pricing data (from Module B)
- Market positioning assessment (from Module C)
- User's tier preference (1, 2, 3, more, or "recommend")

### Optional Inputs
- Specific features the user wants to gate
- Known usage metrics (e.g., messages/day, projects, storage)
- Target revenue goals
- Existing pricing (if revising)

### Tier Architecture Decision Logic

#### Tier Count Recommendations

| App Context | Recommended Tiers | Rationale |
|-------------|-------------------|-----------|
| Simple utility, B2C | 2 (Free + Paid) | Low complexity, clear upgrade |
| Standard SaaS, prosumer | 3 (Free/Starter, Pro, Business) | Captures individual, professional, team |
| AI/Credit-based tools | 3–4 + Usage add-ons | Base tiers + overage flexibility |
| B2B / Enterprise | 4 (Starter, Pro, Business, Enterprise) | Covers SMB to large orgs |
| Niche/Specialized | 2–3 (Free/Trial + Paid + Premium) | Focused audience doesn't need many tiers |
| Marketplace/Platform | 3 + Transaction fees | Tiered access + usage-based revenue |
| Consumer entertainment | 2 (Free with ads, Premium ad-free) | Ad-supported vs. clean experience |

#### Tier Naming Conventions
- **Standard SaaS:** Free / Starter → Pro → Business / Team → Enterprise
- **Creator/Prosumer:** Free → Plus → Premium
- **AI/Usage:** Free → Pro → Power / Unlimited
- **Consumer Utility:** Basic → Premium → Family
- **Enterprise:** Starter → Professional → Enterprise (Contact Sales)

#### Feature Allocation Framework

| Tier | Feature Scope | Usage Limits | Support Level |
|------|---------------|--------------|---------------|
| **Free** | Core experience, limited scope | Restrictive caps (enough to experience value) | Community/self-serve |
| **Starter** | Core features, basic automation | Moderate caps | Email support |
| **Pro** | Full features, advanced tools | High or unlimited caps | Priority email/chat |
| **Business** | Team features, admin controls | Shared/team caps | Dedicated support |
| **Enterprise** | Everything + custom integrations, SLAs | Unlimited + custom SLAs | Account manager, 24/7 support |

#### Price Anchoring Strategy
1. **Decoy Tier:** Include a middle tier that makes the "Pro" tier look like the best value (e.g., Starter $9, Pro $19, Business $39 → Pro becomes the obvious choice)
2. **Anchor High:** List the highest tier first to make lower tiers seem affordable
3. **Highlight Savings:** Show annual price prominently with "Save X%" badge
4. **Round Numbers:** Use $9, $19, $29, $49, $99 (psychological pricing)
5. **Avoid $7 or $13:** Odd prices feel arbitrary in B2B; fine for consumer apps

#### Usage-Based Tier Design

| Component | Design Guidance |
|-----------|-----------------|
| **Value Metric** | Choose something that correlates with user value (messages, generations, projects, storage, API calls) |
| **Free Tier Limits** | Enough to experience value, not enough to replace paid usage |
| **Paid Tier Limits** | 5–10× free tier limits |
| **Overage Pricing** | Charge for usage beyond tier limits; make it clear per-unit cost |
| **Top-Up Options** | Allow users to buy additional credits without upgrading tiers |

#### Tier Differentiation Checklist
For each tier transition, ensure there's a **clear, compelling reason to upgrade**:
- [ ] Feature gap is obvious and meaningful
- [ ] Usage limit is hit before frustration, not before value
- [ ] Upgrade prompt ties to a user milestone or need
- [ ] Higher tier solves a real pain point, not just removes artificial limits
- [ ] Pricing difference feels proportional to value added

### Output Schema
```json
{
  "tier_design": {
    "recommended_tier_count": "number",
    "tiers": [
      {
        "name": "string",
        "type": "free | starter | pro | business | enterprise | premium | lifetime",
        "monthly_price": "number or null",
        "annual_price": "number or null",
        "annual_discount_pct": "number or null",
        "features_included": ["string"],
        "usage_limits": {
          "metric": "string",
          "limit": "number or 'unlimited'",
          "overage_policy": "string or null"
        },
        "seat_limits": "number or 'unlimited' or null",
        "support_level": "string",
        "is_recommended": "boolean",
        "upgrade_trigger": "string"
      }
    ],
    "price_anchoring_strategy": "string",
    "differentiation_logic": "string",
    "rationale": "string"
  }
}
```

### Dependencies
- Module C: Market Positioning (input for pricing range)
- Module E: Paywall Design Strategy (uses tier structure)
- Module H: Implementation Mapping (consumes tier design)

---

## MODULE E: Paywall Design Strategy Skill

### Purpose
Recommend paywall timing, triggers, number of screens, upsell moments, and packaging strategies. Support soft paywalls, hard paywalls, hybrid gating, and progressive upgrade prompts.

### When to Invoke
After Module D (Tier Design) during Phase 4 (Plan Generation).

### Required Inputs
- Tier design (from Module D)
- App type and audience (from Module A)
- Core value proposition and time-to-value estimate

### Optional Inputs
- Existing paywall screens (if redesigning)
- Conversion funnel data (if available)
- User preferences for aggressive vs. gentle gating

### Paywall Types

| Type | Description | Best For | Retention Risk |
|------|-------------|----------|----------------|
| **Hard Paywall** | Blocks access entirely | Niche tools, high-value products, enterprise | 🔴 High if no value experienced yet |
| **Soft Paywall** | Limited usage, prompts upgrade | Most SaaS, consumer apps, growth-focused | 🟢 Low; good for funnel |
| **Hybrid Paywall** | Some features free, some gated | AI tools, content platforms, utilities | 🟡 Medium; depends on free tier generosity |
| **Progressive Paywall** | Starts soft, gets firmer with usage | Trial-based, freemium with usage limits | 🟢 Low if implemented well |
| **Timed Paywall** | Free for X days, then payment required | Trial-based products, event-driven apps | 🟡 Medium; trial length matters |
| **Usage-Capped Paywall** | Free up to X uses, then payment required | Credit-based, API-based, generation-based | 🟢 Low if cap proves value |

### Paywall Timing Framework

| Moment | Strategy | Rationale |
|--------|----------|-----------|
| **Before sign-up** | Show pricing page; don't gate exploration | Reduce friction, let users evaluate |
| **After sign-up** | Welcome + value demo first, paywall second | Don't scare users off immediately |
| **During onboarding** | Soft paywall after first meaningful action | User has experienced "aha moment" |
| **After value delivery** | Paywall after completing first task/output | Proven value = higher conversion |
| **At usage limit** | Triggers when free limit is reached | Natural friction point |
| **At feature request** | When user tries to access premium feature | Intent-driven |
| **Post-trial expiration** | Hard paywall when trial ends | Expected behavior |
| **At cancellation** | Save offer or downgrade option | Retention moment |

### Upsell Moment Mapping

| Trigger Moment | Prompt Type | Message Focus |
|----------------|-------------|---------------|
| First feature usage | Soft nudge | "You're using [feature]. Upgrade to unlock [benefit]." |
| Usage at 75% of limit | Warning | "You've used 75% of your free [limit]. Upgrade for more." |
| Usage at 100% of limit | Hard gate | "You've reached your limit. Upgrade to continue." |
| Attempting premium feature | Feature gate | "This feature is available on [tier]. Upgrade now." |
| Export/share action | Soft upsell | "Upgrade to export without watermark." |
| Team invite | Tier upgrade | "Invite more team members with [tier name]." |
| Post-success moment | Celebration upsell | "Great result! Upgrade to [tier] for even more." |
| Inactivity period | Re-engagement offer | "We miss you. Come back with [offer]." |

### Paywall Copy Framework

```
1. HEADLINE: Value-driven, benefit-focused
   "Unlock unlimited AI writing" or "Write 10× faster with Pro"

2. SUBHEADLINE: Specific outcome or proof
   "Join 50,000+ writers who save 5+ hours per week"

3. FEATURE LIST: 3–5 bullet points, benefit-oriented
   - Unlimited words, no caps
   - Access all 50+ templates
   - Export to any format

4. PRICE DISPLAY: Clear, simple, annual savings highlighted
   "$14/mo or $120/yr (save 14%)"

5. CALL TO ACTION: Action-oriented, low-friction
   "Start Pro Trial" or "Upgrade Now"

6. TRUST SIGNALS: Logos, testimonials, guarantees
   "No credit card required · Cancel anytime · 30-day money-back guarantee"
```

### Copy Do's and Don'ts

| Do | Don't |
|----|-------|
| Focus on outcomes, not features | List every feature in detail |
| Use social proof | Make claims without evidence |
| Show annual savings prominently | Hide the annual option |
| Make cancellation clear and easy | Make cancellation difficult |
| Use urgency honestly (trial ending) | Use false scarcity or countdown timers |
| Match tone to audience | Use one-size-fits-all copy |
| Test multiple variations | Assume one version works for everyone |

### Paywall Retention Sensitivity Checklist
- [ ] Is the user given enough free value to experience the "aha moment"?
- [ ] Does the paywall appear at a natural point of interest, not arbitrarily?
- [ ] Is the upgrade prompt clear about what changes after paying?
- [ ] Are there multiple upgrade moments, not just one aggressive gate?
- [ ] Is the pricing page transparent about what's included?
- [ ] Is there a graceful downgrade path (not just cancellation)?
- [ ] Are trial users reminded of trial status without harassment?
- [ ] Is cancellation easy and does it include a save offer?
- [ ] Does the paywall avoid dark patterns (hidden fees, forced annual)?
- [ ] Is the paywall tested on mobile and desktop?

### Output Schema
```json
{
  "paywall_strategy": {
    "paywall_type": "hard | soft | hybrid | progressive | timed | usage-capped",
    "timing": {
      "before_signup": "string",
      "after_signup": "string",
      "during_onboarding": "string",
      "at_usage_limit": "string",
      "at_feature_request": "string",
      "post_trial": "string"
    },
    "screen_count": "1 | 2 | 3 | inline",
    "upsell_moments": [{"trigger": "string", "prompt_type": "string", "message_focus": "string"}],
    "paywall_copy_framework": {
      "headline": "string",
      "subheadline": "string",
      "feature_bullets": ["string"],
      "price_display_format": "string",
      "cta_text": "string",
      "trust_signals": ["string"]
    },
    "retention_sensitivity_score": "1-5",
    "retention_notes": "string"
  }
}
```

### Dependencies
- Module D: Tier Design (input for tier names and features)
- Module F: Churn, Retention, and Conversion Strategy (consumes paywall approach)
- Module H: Implementation Mapping (uses paywall structure for artifacts)

---

## MODULE F: Churn, Retention, and Conversion Strategy Skill

### Purpose
Assess how pricing structure impacts activation, conversion, retention, downgrades, and churn. Propose tactics to reduce pricing-related churn. Recommend structures that help move users from browse → sign-in → active user → trial → paid.

### When to Invoke
After Module E (Paywall Design Strategy) during Phase 4 (Plan Generation).

### Required Inputs
- Pricing model and tier design (from Modules A, C, D)
- Paywall strategy (from Module E)
- User's optimization goal (growth vs. revenue vs. retention)

### Churn Risk Assessment by Pricing Model

| Model | Churn Risk | Primary Risk Factors | Mitigation |
|-------|-----------|---------------------|------------|
| **Freemium** | 🟡 Medium | Free tier too generous; no upgrade reason | Cap free tier at "experience value" level |
| **Free trial** | 🟡 Medium | Trial too short; no card → low urgency | 7–14 day trial; usage milestone emails |
| **Monthly subscription** | 🔴 High | Easy cancel; no commitment; renewal shock | Annual discount; value before renewal |
| **Annual subscription** | 🟢 Low | Upfront commitment barrier | Offer annual + monthly; 30-day guarantee |
| **Usage-based** | 🟡 Medium | Unpredictable bills → sticker shock | Alerts at 50/80/100%; budget caps |
| **One-time purchase** | 🟢 Low (no recurring) | No ongoing revenue | "Pro 2.0" upgrade path; companion sub |
| **Hybrid** | Variable | Complexity → confusion → churn | Simplify messaging; clear upgrade paths |

### Conversion Funnel: Visitor → Paid

| Stage | Goal | Key Tactics |
|-------|------|-------------|
| **Visitor** | Awareness | Clear value prop; visible pricing; social proof |
| **Sign-up** | Low-friction entry | Email-only; no card; immediate core value |
| **Activation** | First meaningful action | "Aha moment" within 60 seconds |
| **Engagement** | Repeated usage | Milestones; progress indicators; discovery |
| **Trial** | Experience premium | Full paid features; no artificial caps |
| **Conversion** | Upgrade | Timed prompts; value reminders; trial discount |
| **Retention** | Ongoing value | Usage reports; summaries; proactive support |

### Conversion Friction Points

| Friction | Impact | Fix |
|----------|--------|-----|
| Credit card required for trial | -30–50% trial starts | Remove card requirement |
| Too many pricing options | -15–25% conversion | Limit to 3 tiers; highlight recommended |
| Unclear feature differentiation | -20–30% conversion | Clear comparison table |
| No annual discount shown | -10–15% annual conversion | Show savings prominently with badge |
| Hidden fees at checkout | -40–60% conversion | Transparent pricing; no surprises |
| Complex cancellation | Long-term trust damage | Easy cancellation + save offer |

### Retention-Sensitive Pricing Tactics

#### Graceful Downgrade Paths
- Downgrade to a lower tier (keep some features)
- Pause subscription (reactivate later)
- Reduced-rate annual plan (commit to 6 months at lower rate)

#### Save Offers at Cancellation
- Ask why (feedback collection)
- Offer a targeted save (discount, extended trial, feature unlock)
- Make cancellation easy (don't force calls or long forms)
- Offer a "pause" alternative to full cancellation

#### Pricing Psychology That Improves Retention

| Tactic | Effect | Risk |
|--------|--------|------|
| Annual discount | Locks in revenue; reduces monthly churn | Higher upfront commitment may reduce signups |
| Grandfathering | Existing users keep old price after increases | Revenue impact; billing complexity |
| Loyalty pricing | Discount after X months continuous | May delay upgrade if users wait for it |
| Usage-based alerts | Warn before overage charges | Can cause anxiety if not done gently |
| Price increase transparency | Notify 30+ days ahead with justification | Some users will leave; better than surprises |

#### Feature Gating Mistakes to Avoid

| Mistake | Consequence | Fix |
|---------|-------------|-----|
| Gating core value behind paywall | Users never experience reason to pay | Give enough free value to prove worth |
| Gating too many features | Free tier feels useless | Cap usage, not core functionality |
| Inconsistent gating across tiers | Confusion and frustration | Clear entitlement matrix; test thoroughly |
| Gating features users don't want | No upgrade incentive | Research which features users actually value |

#### Onboarding-to-Paid Transition

| Best Practice | Description |
|---------------|-------------|
| **Time-to-value < 60 seconds** | Users should experience core value quickly |
| **Progressive disclosure** | Show free features first, premium features later |
| **Milestone-based prompts** | Trigger upgrade prompts at meaningful moments |
| **Usage-driven urgency** | Show remaining free usage, not just time |
| **Social proof at conversion** | "X writers upgraded this week" |
| **No surprise billing** | Be transparent about what happens after trial |

### Retention/Churn Diagnostic Checklist

Rate each item from 1 (weak) to 5 (strong):
- [ ] Free tier allows users to experience real value
- [ ] Paywall appears after value demonstration, not before
- [ ] Trial length is sufficient to form a habit (7–14 days)
- [ ] Trial does not require credit card (or offers compelling reason)
- [ ] Upgrade prompts are tied to user milestones, not arbitrary timing
- [ ] Pricing page is clear and comparison-friendly
- [ ] Annual option is presented with clear savings
- [ ] Cancellation is easy and includes a save offer
- [ ] Downgrade path exists between paid tiers
- [ ] Usage alerts are proactive, not reactive
- [ ] Price increases are communicated transparently
- [ ] Value is reinforced regularly (usage reports, outcomes)

**Score Interpretation:**
- **45–55:** Strong retention foundation
- **33–44:** Moderate; address weak areas
- **22–32:** High churn risk; significant pricing UX issues
- **Below 22:** Critical; pricing design is actively driving churn

### Output Schema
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
      "friction_points": [{"stage": "string", "issue": "string", "impact": "string", "fix": "string"}]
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

### Dependencies
- Module E: Paywall Design Strategy (input)
- Module D: Tier Design (input)
- Module G: Experimentation & Optimization (uses churn insights)

---

## MODULE G: Experimentation & Optimization Skill

### Purpose
Generate pricing hypotheses, propose A/B tests or staged rollouts, and design experiments for trial length, annual discounting, tier count, paywall placement, and packaging.

### When to Invoke
After the approved monetization plan is in place (Post-Phase 5) or when the user wants to test pricing assumptions before full launch.

### Required Inputs
- Approved monetization plan (from Phase 5)
- Current pricing structure (if modifying existing pricing)
- Key metrics to optimize (conversion, revenue, retention, LTV)

### Experiment Categories

#### 1. Pricing & Tier Experiments

| Experiment | What to Test | Hypothesis |
|------------|--------------|------------|
| **Price elasticity** | ±10–20% from base price | Higher price may reduce conversion but increase ARPU |
| **Tier count** | 2 vs. 3 vs. 4 tiers | 3 tiers with decoy optimizes Pro selection |
| **Tier naming** | "Starter/Pro/Business" vs. "Free/Plus/Premium" | Naming affects perceived value and choice |
| **Annual discount** | 10% vs. 15% vs. 20% vs. 25% | 20% annual discount maximizes annual conversion |
| **Free tier scope** | Generous vs. restrictive | Generous increases top-of-funnel; restrictive increases urgency |
| **Decoy tier placement** | Highlight middle vs. highest | Middle tier highlighting increases Pro selection |

#### 2. Trial Experiments

| Experiment | What to Test | Hypothesis |
|------------|--------------|------------|
| **Trial length** | 7 vs. 14 vs. 30 days | 14 days maximizes conversion without dragging commitment |
| **Credit card required** | CC vs. no-CC for trial | No-CC increases trial starts; CC increases trial-to-paid |
| **Trial scope** | Full access vs. limited access | Full access during trial creates stronger habit formation |
| **Trial end reminder** | 1 day vs. 3 days vs. none | 3-day reminder reduces post-trial churn |

#### 3. Paywall Experiments

| Experiment | What to Test | Hypothesis |
|------------|--------------|------------|
| **Paywall timing** | After 1st use vs. after 3rd use vs. after 7 days | Later paywall improves activation but may delay monetization |
| **Paywall type** | Hard vs. soft vs. progressive | Soft maximizes long-term LTV; hard maximizes short-term revenue |
| **Paywall copy** | Feature vs. benefit vs. social proof | Benefit-focused copy converts better for most audiences |
| **Upsell prompt frequency** | Every session vs. weekly vs. milestone-triggered | Milestone-triggered prompts feel less intrusive |

#### 4. Packaging Experiments

| Experiment | What to Test | Hypothesis |
|------------|--------------|------------|
| **Feature bundling** | Bundle features differently across tiers | Bundling high-value features in Pro increases Pro selection |
| **Add-on pricing** | Sell specific features as add-ons vs. tier upgrades | Add-ons for occasional users; tiers for power users |
| **Usage-based vs. flat rate** | Per-use pricing vs. subscription flat rate | Usage-based is fairer for light users |
| **Team pricing** | Per-seat vs. flat team vs. tiered by team size | Flat team is simpler; per-seat scales with value |

#### 5. Conversion Funnel Experiments

| Experiment | What to Test | Hypothesis |
|------------|--------------|------------|
| **Sign-up flow** | Email-only vs. social login vs. full form | Email-only increases sign-ups; full form increases quality |
| **Onboarding length** | 2-step vs. 5-step vs. skip | Shorter increases activation; longer increases discovery |
| **Pricing page placement** | Nav link vs. in-app prompt vs. landing page | In-app converts better; landing page attracts more visitors |
| **Social proof** | Testimonials vs. user count vs. logos vs. none | User count works for consumer; logos for B2B |

### Experiment Design Template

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

### Staged Rollout Strategy

| Phase | Audience | Purpose |
|-------|----------|---------|
| **Alpha** | Internal + trusted users (1–5%) | Catch bugs, validate UX |
| **Beta** | Early adopters (5–20%) | Test conversion impact, gather feedback |
| **Limited Rollout** | Subset of traffic (20–50%) | Measure at scale with safety net |
| **Full Rollout** | All users (100%) | Deploy winning variant |

### When to Stop or Roll Back

| Trigger | Action |
|---------|--------|
| Conversion drops >10% | Pause, investigate, iterate |
| Churn increases >5% | Roll back to previous pricing |
| Revenue per user drops >15% | Pause, analyze cohort data |
| Negative user feedback > threshold | Investigate, iterate messaging |

### PIE Score Prioritization

| Factor | Description | Score (1–10) |
|--------|-------------|--------------|
| **Potential Impact** | How much could this move the needle? | 1–10 |
| **Importance** | How critical is the question being tested? | 1–10 |
| **Ease** | How easy is it to implement and measure? | 1–10 |

**PIE Score = (Potential + Importance + Ease) / 3** — Prioritize experiments with scores ≥ 7.

### Output Schema
```json
{
  "experimentation_plan": {
    "experiments": [
      {"name": "string", "category": "pricing | trial | paywall | packaging | conversion", "hypothesis": "string", "variable": "string", "metric": "string", "duration_days": "number", "sample_size": "number", "success_criteria": "string", "rollback_plan": "string", "pie_score": "number"}
    ],
    "staged_rollout_plan": {
      "phases": [
        {"phase": "alpha | beta | limited | full", "audience_pct": "number", "purpose": "string", "entry_criteria": "string", "exit_criteria": "string"}
      ]
    },
    "priority_ranking": [
      {"experiment_name": "string", "pie_score": "number", "recommended_order": "number"}
    ]
  }
}
```

### Dependencies
- Module F: Churn, Retention, and Conversion Strategy (inputs for experiment focus)
- Module H: Implementation Mapping (experiments require gating/analytics setup)

---

## MODULE H: Implementation Mapping Skill

### Purpose
Convert approved monetization strategy into implementation-ready artifacts the app agent can build directly.

> ⚠️ **This module does NOT configure payment processors.** Payment setup is handled by Module I (Billing Handoff).

### When to Invoke
**Only after Phase 5 (User Approval Gate)** has been completed.

### Required Inputs
- Approved monetization plan (from Phase 5)
- Tier design (from Module D)
- Paywall strategy (from Module E)
- App type and technical context (from Module A)

### Artifact Types

The implementation mapping generates 10 artifact categories. See `TEMPLATES.md` for full specifications:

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

### Output Schema
```json
{
  "implementation_map": {
    "feature_gating_map": "2D array of feature x tier access",
    "entitlement_matrix": "JSON object of tier → features/limits/support",
    "paywall_screens": [{"screen_name": "string", "type": "string", "requirements": ["string"], "copy_framework": {"headline": "string", "body": "string", "cta": "string", "dismissal": "string"}}],
    "subscription_choice_ux": "flow description",
    "upgrade_prompt_logic": [{"trigger": "string", "condition": "string", "action": "string", "dismissal_policy": "string"}],
    "discount_eligibility_rules": ["string"],
    "trial_state_rules": {"start": "string", "during": "string", "end_subscribe": "string", "end_no_subscribe": "string", "cancel_early": "string"},
    "account_status_messages": [{"status": "string", "message": "string", "cta": "string"}],
    "analytics_events": [{"event_name": "string", "properties": "object"}],
    "paywall_copy_frameworks": [{"screen": "string", "copy": "object"}]
  }
}
```

### Dependencies
- Module I: Billing/Processor Handoff (consumes implementation map for billing setup)
- Module J: Skill Bank Connector (may invoke analytics, onboarding, or copywriting skills)

---

## MODULE I: Billing/Processor Handoff Skill

### Purpose
Identify when Stripe, Paddle, RevenueCat, App Store Connect, Google Play Billing, or other billing/payment systems are needed. Generate structured handoff notes for dedicated billing integration skills.

> ⚠️ **This module does NOT configure billing systems directly.** It prepares the handoff package.

### When to Invoke
After Module H (Implementation Mapping) is complete, or when the approved plan requires payment processing setup.

### Required Inputs
- Approved monetization plan (from Phase 5)
- Implementation mapping artifacts (from Module H)
- App platform (web, iOS, Android, cross-platform)

### Billing Provider Selection Guide

| Provider | Best For | Key Strengths |
|----------|----------|---------------|
| **Stripe** | Web SaaS, marketplaces, custom billing | Most flexible, great API, global |
| **Paddle** | SaaS, software downloads | Handles tax compliance, global payments |
| **RevenueCat** | Mobile apps (iOS + Android) | Unified subscription management, cross-platform |
| **App Store Connect** | iOS/macOS apps | Required for in-app purchases, built-in |
| **Google Play Billing** | Android apps | Required for in-app purchases, built-in |
| **LemonSqueezy** | Digital products, creators | Simple setup, handles taxes |
| **Chargebee** | Enterprise SaaS | Advanced billing logic, dunning management |

### Selection Decision Tree
```
Is the app primarily mobile (iOS/Android)?
├── Yes → RevenueCat (cross-platform) or native App Store/Google Play
│   ├── iOS only → App Store Connect
│   ├── Android only → Google Play Billing
│   └── Both → RevenueCat
└── No → Web SaaS or digital product?
    ├── SaaS with custom billing logic → Stripe
    ├── SaaS with global tax concerns → Paddle
    ├── Digital products / creator tools → LemonSqueezy
    ├── Enterprise with complex billing → Chargebee
    └── Uncertain → Stripe (most flexible default)
```

### Handoff Package Components
1. **Billing Setup Requirements** — Products, prices, webhooks, configuration
2. **Entitlement Sync Strategy** — How billing events map to app user states
3. **Integration Checklist** — 15-step checklist from account creation to production

### Output Schema
```json
{
  "billing_handoff": {
    "recommended_provider": "string",
    "alternatives": ["string"],
    "rationale": "string",
    "products_to_create": [{"name": "string", "tier": "string", "monthly_price": "number", "annual_price": "number", "trial_days": "number", "features": ["string"]}],
    "webhook_events": ["string"],
    "entitlement_sync_strategy": {"mapping": [{"billing_event": "string", "app_state_transition": "string"}]},
    "integration_checklist": ["string"],
    "related_skill_to_invoke": "string"
  }
}
```

### Dependencies
- Module H: Implementation Mapping (provides entitlements and pricing)
- Module J: Skill Bank Connector (searches for billing integration skills)

---

## MODULE J: Skill Bank Connector

### Purpose
Search for and invoke related skills that may improve pricing, monetization, and conversion outcomes.

### When to Invoke
At any point during the workflow when the agent determines that additional expertise would improve outcomes.

### Related Skills Catalog

#### Tier 1: Core Dependencies (Strongly Recommended)
| Skill | When Needed | What It Adds |
|-------|-------------|--------------|
| **Web / Market Research** | Phase 2 | Live competitor pricing, market trends |
| **Competitor Analysis** | Phase 2 | Structured comparison, SWOT analysis |
| **Billing Provider Integration** | Phase 6 | Actual Stripe/Paddle/RevenueCat setup |
| **Analytics Instrumentation** | Phase 6 | Event tracking for pricing funnel |
| **Pricing Copywriting** | Phase 5-6 | Conversion-optimized copy |

#### Tier 2: Enhancement Skills (Recommended)
| Skill | When Needed | What It Adds |
|-------|-------------|--------------|
| **Onboarding Optimization** | Phase 4-6 | Reduce friction between signup and first value |
| **Retention Analysis** | Phase 4-6 | Cohort analysis, churn prediction |
| **Paywall UX Design** | Phase 5-6 | Visual design for paywall screens |
| **A/B Testing Design** | Phase 4-6 | Statistical rigor for pricing experiments |
| **Customer Segmentation** | Phase 3-4 | Persona-based pricing optimization |
| **Value Proposition Analysis** | Phase 1-3 | Articulate user-perceived value |
| **Subscription Lifecycle Handling** | Phase 5-6 | Trial management, renewal flows, dunning |
| **Feature Gating / Entitlement Design** | Phase 6 | Technical implementation of tier-based access |

#### Tier 3: Specialized Skills (Useful in Context)
| Skill | When Needed | What It Adds |
|-------|-------------|--------------|
| **Discount / Promotions Management** | Phase 4-6 | Campaign design, offer timing |
| **Localization / Geo-Pricing** | Phase 4-6 | Regional pricing, currency adaptation |
| **Legal / Compliance Review** | Phase 5-6 | Pricing display compliance, auto-renewal laws |
| **App Store Monetization** | Phase 4-6 | App Store Connect, Google Play guidelines |
| **Marketplace Monetization** | Phase 3-4 | Commission structures, two-sided pricing |
| **Usage-Based Metering** | Phase 4-6 | Consumption tracking, billing integration |

### Skill Invocation Protocol

```
IF in Phase 2 (Research) AND web research not yet done:
  → Search for "web-research" or "market-research" skill
  → If found, invoke for competitor pricing data
  → If not found, proceed with inferred patterns and label as such

IF in Phase 4 (Planning) AND pricing copy needed:
  → Search for "pricing-copywriting" skill
  → If found, invoke for paywall copy, pricing page text
  → If not found, generate copy using frameworks from Module E

IF in Phase 6 (Implementation) AND billing setup needed:
  → Search for "stripe-setup" / "paddle-integration" / "revenuecat-config"
  → If found, invoke with handoff package from Module I
  → If not found, generate manual setup instructions
```

### Handling Missing Skills
1. Proceed with the best-effort strategy from this pack
2. Note the missing skill and what it would have added
3. Suggest manual alternatives or external tools
4. Flag the gap for the user to consider addressing later

### Output Schema
```json
{
  "skill_connector": {
    "invoked_skills": [{"skill_name": "string", "invocation_stage": "string", "input_provided": "string", "output_received": "string", "status": "invoked | not_found | deferred"}],
    "missing_skills": [{"skill_name": "string", "would_add": "string", "manual_alternative": "string", "priority": "high | medium | low"}],
    "integration_notes": "string"
  }
}
```

### Dependencies
- No hard dependencies (connects to other skills)
- Falls back to manual generation if skills are not available
