# Module E: Paywall Design Strategy Skill

## Purpose
Recommend paywall timing, triggers, number of screens, upsell moments, and packaging strategies. Support soft paywalls, hard paywalls, hybrid gating, and progressive upgrade prompts.

## When to Invoke
After Module D (Tier Design) during Phase 4 (Plan Generation). Also useful when the user asks specifically about paywall placement or gating strategy.

## Required Inputs
- Tier design (from Module D)
- App type and audience (from Module A)
- Core value proposition and time-to-value estimate

## Optional Inputs
- Existing paywall screens (if redesigning)
- Conversion funnel data (if available)
- User preferences for aggressive vs. gentle gating

## Paywall Types

| Type | Description | Best For | Retention Risk |
|------|-------------|----------|----------------|
| **Hard Paywall** | Blocks access entirely; no usage without payment | Niche tools, high-value products, enterprise | 🔴 High if user hasn't experienced value yet |
| **Soft Paywall** | Allows limited usage; prompts upgrade but doesn't block | Most SaaS, consumer apps, growth-focused | 🟢 Low; good for funnel |
| **Hybrid Paywall** | Some features free, some gated; upgrade unlocks | AI tools, content platforms, utilities | 🟡 Medium; depends on free tier generosity |
| **Progressive Paywall** | Starts soft, gets firmer as usage increases | Trial-based, freemium with usage limits | 🟢 Low if implemented well |
| **Timed Paywall** | Free for X days, then payment required | Trial-based products, event-driven apps | 🟡 Medium; trial length matters |
| **Usage-Capped Paywall** | Free up to X uses, then payment required | Credit-based, API-based, generation-based | 🟢 Low if cap is generous enough to prove value |

## Paywall Timing Framework

### When to Show the Paywall

| Moment | Strategy | Rationale |
|--------|----------|-----------|
| **Before sign-up** | Show pricing page; don't gate exploration | Reduce friction, let users evaluate before committing email |
| **After sign-up** | Welcome screen + value demonstration first, paywall second | Don't scare users off immediately; show value first |
| **During onboarding** | Soft paywall after first meaningful action | User has experienced "aha moment"; more likely to convert |
| **After value delivery** | Paywall appears after completing first task/output | Proven value = higher conversion |
| **At usage limit** | Paywall triggers when free limit is reached | Natural friction point; user wants more |
| **At feature request** | Paywall appears when user tries to access premium feature | Intent-driven; user actively wants the feature |
| **Post-trial expiration** | Hard paywall when trial ends | Expected behavior; no surprise |
| **At cancellation** | Save offer or downgrade option | Retention moment; don't lose user entirely |

### Paywall Screen Count

| Approach | Screens | Best For |
|----------|---------|----------|
| **Single-screen** | 1 pricing page | Simple products, 1–2 tiers |
| **Two-screen** | 1) Value proposition 2) Pricing tiers | Most SaaS, allows storytelling |
| **Three-screen** | 1) Value proof 2) Tier comparison 3) Checkout | Premium products, high-consideration purchases |
| **Inline** | Embedded within the app flow | Usage-capped, progressive gating |

## Upsell Moment Mapping

Map specific moments when users should see upgrade prompts:

| Trigger Moment | Prompt Type | Message Focus |
|----------------|-------------|---------------|
| First feature usage | Soft nudge | "You're using [feature]. Upgrade to unlock [benefit]." |
| Usage at 75% of limit | Warning | "You've used 75% of your free [limit]. Upgrade for more." |
| Usage at 100% of limit | Hard gate | "You've reached your limit. Upgrade to continue." |
| Attempting premium feature | Feature gate | "This feature is available on [tier]. Upgrade now." |
| Export/share action | Soft upsell | "Upgrade to export without watermark / share with more people." |
| Team invite | Tier upgrade | "Invite more team members with [tier name]." |
| Post-success moment | Celebration upsell | "Great result! Upgrade to [tier] for even more powerful features." |
| Inactivity period | Re-engagement offer | "We miss you. Come back with [offer]." |

## Paywall Copy Framework

### Structure for Each Paywall Screen

```
1. HEADLINE: Value-driven, benefit-focused
   Example: "Unlock unlimited AI writing" or "Write 10× faster with Pro"

2. SUBHEADLINE: Specific outcome or proof
   Example: "Join 50,000+ writers who save 5+ hours per week"

3. FEATURE LIST: 3–5 bullet points, benefit-oriented
   - Unlimited words, no caps
   - Access all 50+ templates
   - Export to any format
   - Priority AI models
   - Team collaboration (3 seats)

4. PRICE DISPLAY: Clear, simple, annual savings highlighted
   Example: "$14/mo or $120/yr (save 14%)"

5. CALL TO ACTION: Action-oriented, low-friction
   Example: "Start Pro Trial" or "Upgrade Now"

6. TRUST SIGNALS: Logos, testimonials, guarantees
   Example: "No credit card required for trial" / "Cancel anytime" / "30-day money-back guarantee"
```

### Copy Do's and Don'ts

| Do | Don't |
|----|-------|
| Focus on outcomes, not features | List every feature in detail |
| Use social proof | Make claims without evidence |
| Show annual savings prominently | Hide the annual option |
| Make cancellation clear and easy | Make cancellation difficult |
| Use urgency honestly (trial ending) | Use false scarcity or countdown timers |
| Match tone to audience (B2B vs. consumer) | Use one-size-fits-all copy |
| Test multiple variations | Assume one version works for everyone |

## Paywall Retention Sensitivity Checklist

Before finalizing paywall design, review:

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

## Output Schema

```json
{
  "paywall_strategy": {
    "paywall_type": "hard | soft | hybrid | progressive | timed | usage-capped",
    "timing": {
      "before_signup": "show pricing page | no paywall",
      "after_signup": "welcome + value demo first | paywall immediately",
      "during_onboarding": "soft paywall after first action | no paywall",
      "at_usage_limit": "hard gate | soft warning | no gate",
      "at_feature_request": "feature gate with upgrade prompt | no gate",
      "post_trial": "hard paywall | soft reminder | extended trial"
    },
    "screen_count": "1 | 2 | 3 | inline",
    "upsell_moments": [
      {
        "trigger": "string",
        "prompt_type": "soft nudge | warning | hard gate | celebration upsell | re-engagement",
        "message_focus": "string"
      }
    ],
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

## Dependencies / Related Skills
- Module D: Tier Design (input for tier names and features)
- Module F: Churn, Retention, and Conversion Strategy (consumes paywall approach)
- Module H: Implementation Mapping (uses paywall structure for artifacts)

## Failure / Fallback Behavior
| Scenario | Fallback |
|----------|----------|
| No clear "aha moment" identified | Recommend soft paywall + extended trial to discover value |
| User insists on hard paywall immediately | Warn about activation risk; suggest at minimum a pricing preview |
| Paywall timing conflicts with onboarding flow | Prioritize onboarding first, paywall second |
| Mobile vs. desktop paywall differences | Design separate layouts but keep consistent messaging |

## Example Usage
### Scenario: AI Writing Assistant — Paywall Design

**Recommended Paywall Type**: Hybrid (soft paywall with usage-capped free tier)

**Timing**:
- Before signup: Show pricing page
- After signup: Welcome + first writing action (no paywall)
- During onboarding: Soft nudge after first generation
- At usage limit (2,000 words): Hard gate with upgrade prompt
- At premium feature request: Feature gate with upgrade prompt

**Screen Count**: 2 screens
1. Value proof: "You just wrote 500 words in 30 seconds. Imagine doing this all day."
2. Pricing tiers: Free vs. Pro vs. Business comparison

**Upsell Moments**:
- After first generation: "Enjoying this? Upgrade to Pro for unlimited writing."
- At 75% word limit: "You've used 1,500 of 2,000 words this month. Upgrade for 50,000."
- At export action: "Upgrade to export without watermarks."
- Post-trial: "Your trial ends in 3 days. Upgrade to keep your history and settings."

**Copy Framework**:
- Headline: "Write 10× Faster with Pro"
- Subheadline: "Unlimited AI writing, all templates, full history, and priority models"
- CTA: "Start 7-Day Free Trial"
- Trust: "No credit card required · Cancel anytime · 50,000+ writers trust us"

**Retention Sensitivity**: 4/5 (soft approach, value-first, clear cancellation)
