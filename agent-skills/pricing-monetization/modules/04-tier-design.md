# Module D: Tier Design Skill

## Purpose
Decide how many tiers to recommend, determine what features/limits belong in each tier, propose price anchors and differentiation logic, and design free, starter, pro, business, enterprise, lifetime, or usage tiers where appropriate.

## When to Invoke
After Module C (Market Positioning) during Phase 4 (Plan Generation), or when the user asks specifically about tier structure.

## Required Inputs
- App type & audience (from Module A)
- Competitor pricing data (from Module B)
- Market positioning assessment (from Module C)
- User's tier preference (1, 2, 3, more, or "recommend")

## Optional Inputs
- Specific features the user wants to gate
- Known usage metrics (e.g., messages/day, projects, storage)
- Target revenue goals
- Existing pricing (if revising)

## Tier Architecture Decision Logic

### Tier Count Recommendations

| App Context | Recommended Tiers | Rationale |
|-------------|-------------------|-----------|
| Simple utility, B2C | 2 (Free + Paid) | Low complexity, clear upgrade |
| Standard SaaS, prosumer | 3 (Free/Starter, Pro, Business) | Captures individual, professional, team |
| AI/Credit-based tools | 3–4 + Usage add-ons | Base tiers + overage flexibility |
| B2B / Enterprise | 4 (Starter, Pro, Business, Enterprise) | Covers SMB to large orgs |
| Niche/Specialized | 2–3 (Free/Trial + Paid + Premium) | Focused audience doesn't need many tiers |
| Marketplace/Platform | 3 + Transaction fees | Tiered access + usage-based revenue |
| Consumer entertainment | 2 (Free with ads, Premium ad-free) | Ad-supported vs. clean experience |

### Tier Naming Conventions

- **Standard SaaS Pattern:** Free / Starter → Pro → Business / Team → Enterprise
- **Creator/Prosumer Pattern:** Free → Plus → Premium
- **AI/Usage Pattern:** Free → Pro → Power / Unlimited
- **Consumer Utility Pattern:** Basic → Premium → Family
- **Enterprise Pattern:** Starter → Professional → Enterprise (Contact Sales)

### Feature Allocation Framework

For each tier, determine what to include:

| Tier | Feature Scope | Usage Limits | Support Level |
|------|---------------|--------------|---------------|
| **Free** | Core experience, limited scope | Restrictive caps (enough to experience value) | Community/self-serve |
| **Starter** | Core features, basic automation | Moderate caps | Email support |
| **Pro** | Full features, advanced tools | High or unlimited caps | Priority email/chat |
| **Business** | Team features, admin controls | Shared/team caps | Dedicated support |
| **Enterprise** | Everything + custom integrations, SLAs | Unlimited + custom SLAs | Account manager, 24/7 support |

### Price Anchoring Strategy

1. **Decoy Tier:** Include a middle tier that makes the "Pro" tier look like the best value
   - Example: Starter $9, Pro $19, Business $39 → Pro becomes the obvious choice
2. **Anchor High:** List the highest tier first to make lower tiers seem affordable
3. **Highlight Savings:** Show annual price prominently with "Save X%" badge
4. **Round Numbers:** Use $9, $19, $29, $49, $99 (psychological pricing)
5. **Avoid $7 or $13:** Odd prices feel arbitrary in B2B; fine for consumer apps

### Usage-Based Tier Design

If the app uses usage-based pricing:

| Component | Design Guidance |
|-----------|-----------------|
| **Value Metric** | Choose something that correlates with user value (messages, generations, projects, storage, API calls) |
| **Free Tier Limits** | Enough to experience value, not enough to replace paid usage |
| **Paid Tier Limits** | 5–10× free tier limits |
| **Overage Pricing** | Charge for usage beyond tier limits; make it clear per-unit cost |
| **Top-Up Options** | Allow users to buy additional credits without upgrading tiers |

### Tier Differentiation Checklist

For each tier transition, ensure there's a **clear, compelling reason to upgrade**:

- [ ] Feature gap is obvious and meaningful
- [ ] Usage limit is hit before frustration, not before value
- [ ] Upgrade prompt ties to a user milestone or need
- [ ] Higher tier solves a real pain point, not just removes artificial limits
- [ ] Pricing difference feels proportional to value added

## Output Schema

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
          "metric": "string (e.g., messages, projects, credits, GB)",
          "limit": "number or 'unlimited'",
          "overage_policy": "string or null"
        },
        "seat_limits": "number or 'unlimited' or null",
        "support_level": "string",
        "is_recommended": "boolean",
        "upgrade_trigger": "string (what prompts upgrade to next tier)"
      }
    ],
    "price_anchoring_strategy": "string",
    "differentiation_logic": "string",
    "rationale": "string"
  }
}
```

## Dependencies / Related Skills
- Module C: Market Positioning (input for pricing range)
- Module E: Paywall Design Strategy (uses tier structure)
- Module H: Implementation Mapping (consumes tier design)

## Failure / Fallback Behavior
| Scenario | Fallback |
|----------|----------|
| User wants too many tiers (5+) | Recommend consolidating to 3–4; explain complexity risk |
| User wants only one tier | Suggest at least Free + Paid or Trial + Paid for funnel |
| Feature list is too long for one tier | Split into Pro vs. Business tiers |
| No clear usage metric | Recommend feature-based gating instead |

## Example Usage
### Scenario: AI Writing Assistant — Tier Design

**Input**: Prosumer audience, mid-market positioning, 3 tiers preferred

**Recommended Tiers**:

| Tier | Monthly | Annual | Features | Limits |
|------|---------|--------|----------|--------|
| **Free** | $0 | $0 | Basic AI writing, 5 templates | 2,000 words/month, no history |
| **Pro** | $14/mo | $120/yr ($10/mo) | All templates, history, export, tone control | 50,000 words/month |
| **Business** | $29/mo | $276/yr ($23/mo) | Team workspace, admin, analytics, API, priority support | 200,000 words/month, up to 5 seats |

**Price Anchoring**: Pro is highlighted as "Most Popular" with 14% annual savings

**Differentiation Logic**:
- Free → Pro: Unlock unlimited words, history, all templates
- Pro → Business: Team collaboration, admin, analytics, API

**Rationale**: Matches mid-market competitor pricing ($12–$25/mo range). Free tier is generous enough to demonstrate value but restrictive enough to drive upgrades. Business tier captures teams and agencies.
