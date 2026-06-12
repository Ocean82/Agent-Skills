# ALTERNATIVES.md — Alternative Monetization Plan Generator

This module enables agents to generate and compare multiple alternative monetization structures before the user approves one.

---

## Alternative Plan Types

The agent should generate **at least the primary recommendation plus 1-2 alternatives**. Use the frameworks below to create distinct, comparable options.

---

## Alternative A: Conservative / Low-Friction Growth Model

### Philosophy
Maximize user acquisition and activation. Lower prices, generous free tier, soft paywall. Prioritize top-of-funnel growth over immediate revenue.

### When to Recommend
- New product with no brand recognition
- Highly competitive category with many free alternatives
- Network effects are important (more users = more value)
- User wants to validate product-market fit first
- Target audience is price-sensitive

### Structure
```
Model: Freemium with soft paywall
Tiers: 2 (Free + Paid)
Free Tier: Generous — includes core features, limited usage
  - Enough to experience full value
  - Usage limit set high (e.g., 10,000 words/month for writing app)
  - No time-based restrictions
  - No credit card required
Paid Tier: $X-20% below market midpoint
  - Unlimited usage
  - All features unlocked
  - Priority support
Trial: Not needed (generous free tier serves as trial)
Paywall: Soft — prompts but doesn't block
  - Appears at usage limits, not at sign-up
  - Multiple gentle nudges before hard gate
Annual Discount: 20-25% off monthly
Conversion Strategy: Volume-based
  - Lower price → higher conversion rate → more total revenue
  - Free tier acts as acquisition funnel
  - Paid tier captures power users
Retention Strategy: High — users have habit and data invested
  - Generous free tier means users don't feel trapped
  - Upgrade feels like a natural progression
  - Low churn because price is accessible
```

### Pricing Example
```
Free: $0
  - Core features
  - 10,000 uses/month
  - Community support
Pro: $9/mo ($72/yr, save 33%)
  - All features
  - Unlimited uses
  - Priority support
  - Export and API access
```

### Risk Assessment
| Risk | Level | Mitigation |
|------|-------|------------|
| Low revenue per user | 🔴 High | Need large user base; plan for volume |
| Free tier too generous | 🟡 Medium | Monitor free-to-paid conversion; adjust limits |
| Support cost from free users | 🟡 Medium | Community support only; automated help |
| Hard to raise prices later | 🔴 High | Grandfather existing users; communicate value increases |

---

## Alternative B: Balanced / Standard SaaS Model

### Philosophy
Balance acquisition and revenue. Market-rate pricing, standard tier count, hybrid paywall. This is the "default" recommendation for most products.

### When to Recommend
- Established product category with clear value proposition
- Moderate competition with room for differentiation
- Audience is willing to pay for quality
- User wants sustainable growth with reasonable revenue

### Structure
```
Model: Freemium or Free Trial with hybrid paywall
Tiers: 3 (Free/Starter + Pro + Business)
Free Tier: Moderate — includes core features, limited scope
  - Enough to experience value, not complete workflow
  - Usage limit set at "experience" level (e.g., 2,000 uses/month)
  - Key advanced features gated to paid tiers
Paid Tier 1 (Pro): At market midpoint
  - Full feature access
  - High or unlimited usage
  - Priority support
Paid Tier 2 (Business): 2× Pro price
  - Team features
  - Admin controls
  - Analytics
  - Higher usage limits
Trial: 7-14 days, no credit card required
  - Full Pro features during trial
  - Usage limits same as paid tier
Paywall: Hybrid — some features free, some gated
  - Soft nudge during onboarding
  - Hard gate at usage limit
  - Feature gate for premium features
Annual Discount: 15-20% off monthly
Conversion Strategy: Balanced
  - Free tier drives acquisition
  - Pro tier captures individuals
  - Business tier captures teams
Retention Strategy: Moderate — standard SaaS patterns
  - Clear upgrade path between tiers
  - Graceful downgrade options
  - Save offers at cancellation
```

### Pricing Example
```
Free: $0
  - Core features
  - 2,000 uses/month
  - Community support
Pro: $14/mo ($120/yr, save 14%)
  - All features
  - 50,000 uses/month
  - Priority support
  - Export and templates
Business: $29/mo ($276/yr, save 21%)
  - Everything in Pro
  - Team workspace (5 seats)
  - Analytics dashboard
  - API access
  - Admin controls
```

### Risk Assessment
| Risk | Level | Mitigation |
|------|-------|------------|
| Too many tiers confuse users | 🟡 Medium | Highlight "Most Popular" tier clearly |
| Free tier not generous enough | 🟡 Medium | Monitor drop-off at free tier limits |
| Business tier too expensive for SMBs | 🟡 Medium | Consider a "Team" tier between Pro and Business |
| Trial too short for habit formation | 🟡 Medium | 14 days recommended; test 7 vs. 14 |

---

## Alternative C: Premium / Value-Maximizing Model

### Philosophy
Maximize revenue per user. Higher prices, restricted free access, firmer paywall. Target users who value quality and are willing to pay for it.

### When to Recommend
- Product has strong differentiation or unique capabilities
- Audience is less price-sensitive (B2B, professionals, enterprises)
- Brand positioning supports premium pricing
- User wants to maximize revenue over user count

### Structure
```
Model: Free Trial with firmer paywall
Tiers: 2-3 (Trial + Pro + Enterprise)
Free Tier: Restricted or none
  - If present: Very limited (e.g., 500 uses/month)
  - Purpose is demonstration, not ongoing use
Paid Tier 1 (Pro): 30-50% above market midpoint
  - Full feature access
  - High usage limits
  - Premium support
  - Advanced features
Paid Tier 2 (Enterprise): "Contact Sales"
  - Everything in Pro
  - Custom integrations
  - SLA guarantees
  - Dedicated support
  - Unlimited seats
Trial: 7 days, credit card required
  - Full Pro features during trial
  - CC requirement increases conversion intent
  - Automatic conversion if not cancelled
Paywall: Firmer — appears earlier and more prominently
  - Pricing page visible before sign-up
  - Trial promotion during onboarding
  - Upgrade prompts at key moments
Annual Discount: 10-15% off monthly (lower discount signals premium)
Conversion Strategy: Quality over quantity
  - Higher price → lower conversion rate → higher ARPU
  - CC-required trial filters for serious users
  - Premium positioning attracts quality customers
Retention Strategy: Moderate — higher commitment reduces churn
  - Annual plans lock in revenue
  - CC-required trials increase post-trial conversion
  - Premium support reduces frustration-based churn
```

### Pricing Example
```
Trial: 7 days (CC required)
  - Full Pro features
  - No usage limits during trial
Pro: $24/mo ($240/yr, save 17%)
  - All features
  - 100,000 uses/month
  - Priority support
  - Advanced analytics
  - Export and API access
Enterprise: Contact Sales
  - Everything in Pro
  - Unlimited uses
  - Custom integrations
  - SLA guarantees
  - Dedicated account manager
  - Unlimited seats
```

### Risk Assessment
| Risk | Level | Mitigation |
|------|-------|------------|
| Low conversion rate | 🔴 High | Strong value proposition and onboarding |
| High acquisition cost | 🟡 Medium | Focus on inbound and referrals |
| Users bounce at pricing page | 🔴 High | Transparent pricing, clear value communication |
| Trial CC requirement reduces starts | 🔴 High | Consider no-CC option for top-of-funnel |

---

## Alternative D: Usage-Based / Consumption Model

### Philosophy
Pay for what you use. No fixed tiers, variable pricing based on consumption. Fair for light users, scalable for heavy users.

### When to Recommend
- Usage varies significantly between users
- Product value correlates directly with usage volume
- Audience includes both casual and power users
- User wants to minimize barrier to entry

### Structure
```
Model: Usage-based with optional base tier
Tiers: Free (pay-per-use) + Optional Base Plan
Free Tier: Pay-per-use
  - No monthly fee
  - Per-unit pricing (e.g., $0.01 per generation)
  - Enough free credits to try (e.g., 100 free uses)
Base Plan (Optional): $X/month includes Y units
  - Base fee includes bundled usage
  - Overage charged at per-unit rate
  - Encourages commitment with discount
Paywall: Soft — always accessible, upgrade reduces cost
  - Free users always have access (pay per use)
  - Upgrade to base plan for lower per-unit cost
  - No hard gate on functionality
Annual Discount: 15-20% off base plan
Conversion Strategy: Bottom-up
  - Free usage drives adoption
  - Heavy users naturally upgrade to save money
  - Base plan provides predictable revenue
Retention Strategy: High — users pay for what they need
  - No wasted subscription fees
  - Usage naturally scales with value
  - Easy to pause (just stop using)
```

### Pricing Example
```
Pay-As-You-Go: $0.02/use
  - 100 free uses on signup
  - No monthly commitment
  - Pay only for what you use
Starter: $10/mo
  - Includes 1,000 uses ($0.01/use effective rate)
  - Overage: $0.015/use
  - Priority processing
Pro: $25/mo
  - Includes 5,000 uses ($0.005/use effective rate)
  - Overage: $0.01/use
  - API access
  - Team features
```

### Risk Assessment
| Risk | Level | Mitigation |
|------|-------|------------|
| Unpredictable revenue | 🔴 High | Offer base plans with committed usage |
| User sticker shock | 🟡 Medium | Usage alerts, budget caps, cost estimates |
| Hard to forecast costs | 🟡 Medium | Monitor usage patterns; adjust per-unit pricing |
| Users leave after free credits | 🟡 Medium | Generous free credits; clear value demonstration |

---

## Alternative E: One-Time Purchase Model

### Philosophy
Pay once, own forever. No recurring revenue, but no churn either. Best for products that deliver complete value upfront.

### When to Recommend
- Product delivers a complete, self-contained deliverable
- No ongoing service or infrastructure costs
- Audience prefers ownership over subscription
- User wants simple, straightforward pricing

### Structure
```
Model: One-time purchase with optional companion subscription
Tiers: 1-2 (Base + Pro)
Base: $X one-time
  - Core features
  - Lifetime access
  - Free updates for 1 year
Pro: $Y one-time
  - All features
  - Lifetime access
  - Free updates for 2 years
Companion Subscription (Optional): $Z/month
  - Ongoing services (cloud sync, AI features, support)
  - Required only for premium ongoing features
  - Base product works without subscription
Paywall: Hard — pay once to unlock
  - Free trial or demo available
  - Purchase unlocks full product
  - No recurring billing for core features
Conversion Strategy: Upfront commitment
  - One-time price must be compelling
  - Demo or trial proves value before purchase
  - Companion subscription for ongoing revenue
Retention Strategy: Low churn (no recurring) but no recurring revenue
  - Users own the product forever
  - Companion subscription drives ongoing revenue
  - "Pro 2.0" upgrade path for major versions
```

### Pricing Example
```
Basic: $29 one-time
  - Core features
  - Lifetime access
  - Free updates for 1 year
Pro: $59 one-time
  - All features
  - Lifetime access
  - Free updates for 2 years
  - Priority support
Cloud Sync Add-On: $3/month (optional)
  - Sync across devices
  - Cloud backup
  - Real-time collaboration
  - Not required for core product
```

### Risk Assessment
| Risk | Level | Mitigation |
|------|-------|------------|
| No recurring revenue | 🔴 High | Companion subscription for ongoing services |
| Users expect lifetime updates | 🟡 Medium | Clear update policy; time-limited free updates |
| Hard to justify high one-time price | 🟡 Medium | Demo or trial proves value first |
| Revenue spikes then drops | 🔴 High | Continuous marketing; referral program |

---

## Alternative F: Hybrid Model

### Philosophy
Combine multiple models to capture different audience segments. Subscription + usage-based + one-time elements.

### When to Recommend
- Product serves multiple audience types
- Different features have different value structures
- User wants maximum revenue flexibility
- Product has both core and add-on components

### Structure
```
Model: Hybrid (subscription + usage-based + one-time)
Tiers: 3-4 (Free + Subscription + Usage Add-Ons + One-Time)
Free Tier: Core features, limited usage
Subscription Tier: Monthly/annual access to full features
Usage Add-Ons: Pay-per-use for premium features
One-Time Purchase: Lifetime access to specific features
Paywall: Hybrid — different gates for different components
  - Subscription gate for ongoing features
  - Usage gate for premium features
  - One-time gate for specific tools
Conversion Strategy: Multiple paths to revenue
  - Users can choose their preferred model
  - Subscription for committed users
  - Usage-based for occasional users
  - One-time for feature-specific buyers
Retention Strategy: Flexible — users can switch models
  - Downgrade from subscription to usage-based
  - Upgrade from usage-based to subscription
  - One-time purchases create permanent revenue
```

### Pricing Example
```
Free: $0
  - Core features
  - 500 uses/month
Pro Subscription: $12/mo ($108/yr, save 25%)
  - All core features
  - 10,000 uses/month
  - Priority support
Usage Add-Ons:
  - Extra 1,000 uses: $2
  - Premium AI model: $0.05/use
  - Advanced export: $1/export
One-Time Purchases:
  - Lifetime basic export: $19
  - Lifetime template pack: $29
Enterprise: Contact Sales
  - Custom pricing
  - Dedicated support
  - SLA guarantees
```

### Risk Assessment
| Risk | Level | Mitigation |
|------|-------|------------|
| Complexity confuses users | 🔴 High | Clear communication; simple default path |
| Hard to manage multiple models | 🟡 Medium | Start with 2 models; add more later |
| Revenue cannibalization | 🟡 Medium | Price models so they complement, not compete |
| Support complexity | 🟡 Medium | Different support tiers for different models |

---

## Comparison Matrix

Use this matrix to compare all alternatives:

| Dimension | Conservative | Balanced | Premium | Usage-Based | One-Time | Hybrid |
|-----------|-------------|----------|---------|-------------|----------|--------|
| **Entry Price** | $0 | $0 | $0 (trial) | $0 | $29+ | $0 |
| **Monthly Price** | $9 | $14 | $24 | $10-25 | N/A | $12 |
| **Annual Price** | $72 | $120 | $240 | $108-288 | N/A | $108 |
| **Tier Count** | 2 | 3 | 2-3 | 2-3 + add-ons | 1-2 | 3-4 |
| **Free Tier** | Generous | Moderate | Restricted | Pay-per-use | None | Moderate |
| **Trial** | None | 7-14 days | 7 days (CC) | N/A | Demo | Demo |
| **Paywall Type** | Soft | Hybrid | Firmer | Soft | Hard | Hybrid |
| **Conversion Strategy** | Volume | Balanced | Quality | Bottom-up | Upfront | Flexible |
| **Churn Risk** | Low | Medium | Medium-High | Low | N/A | Low |
| **Revenue Predictability** | Low | High | High | Variable | Spike | High |
| **Best For** | Growth | Most apps | Premium | Variable use | Simple tools | Mixed audience |

---

## How the Agent Should Present Alternatives

1. **Generate the primary recommendation** based on intake and research
2. **Generate 1-2 alternatives** using the frameworks above
3. **Present all options side-by-side** with pros, cons, and risk assessments
4. **Ask the user to compare and choose** or provide feedback for iteration
5. **Once chosen, proceed to approval gate** (Phase 5)
