# PRICING_STRATEGY_GUIDE.md — Comprehensive Strategy Reference

## Complete Pricing Strategy Areas Reference

This document covers all pricing strategy areas the skill pack addresses, organized as a reference for agents during plan generation.

---

## 1. One-Time Payment vs. Recurring Subscription

### When to Choose One-Time
- Product delivers complete value upfront with minimal ongoing costs
- No continuous infrastructure, data storage, or API costs
- User preference for ownership over renting
- Simple product with clear boundaries
- "Set it and forget it" usage pattern

### When to Choose Recurring
- Ongoing value delivery (updates, data, infrastructure)
- Continuous costs to serve the user
- Product improves over time with new features/data
- User expects ongoing support and improvements
- Predictable revenue enables better product investment

### Hybrid Approach
- One-time purchase for core product + subscription for premium services
- Free base product + paid subscription for advanced features
- One-time unlock + optional usage-based add-ons

---

## 2. Monthly vs. Annual vs. Quarterly Billing

### Monthly Billing
**Pros:** Lower barrier to entry, flexible, familiar to consumers
**Cons:** Higher churn, less predictable revenue, monthly decision fatigue
**Best for:** B2C, new products, price-sensitive audiences, products with uncertain retention

### Annual Billing
**Pros:** Lower churn, predictable revenue, higher LTV, less decision fatigue
**Cons:** Higher upfront commitment, lower initial conversion, refund risk
**Best for:** B2B, established products, professional tools, products with proven retention

### Quarterly Billing
**Pros:** Middle ground between monthly and annual
**Cons:** Less common, harder to communicate value
**Best for:** Seasonal products, products with quarterly usage cycles

### Annual Discount Strategy
| Discount Level | Effect | When to Use |
|---------------|--------|-------------|
| 10% | Mild incentive | Premium products, high-demand products |
| 15% | Standard incentive | Most SaaS products |
| 20% | Strong incentive | Competitive markets, growth-focused products |
| 25%+ | Very strong incentive | New products, price-sensitive markets |

**Recommendation:** Start with 15-20% annual discount. Test different levels to find the sweet spot.

---

## 3. Usage-Based or Consumption-Based Pricing

### Value Metrics for Usage-Based Pricing
Choose a metric that correlates directly with user value:

| Metric Type | Examples | Best For |
|-------------|----------|----------|
| **Action-based** | API calls, generations, renders, exports | AI tools, creative tools |
| **Volume-based** | Storage, bandwidth, data processed | Data tools, file services |
| **Outcome-based** | Leads generated, sales closed, tasks completed | Marketing tools, sales tools |
| **Time-based** | Active hours, compute time, session duration | Infrastructure, hosting |
| **User-based** | Seats, team members, workspaces | Collaboration tools |

### Pricing Structure
```
Free Tier: X free units/month (enough to experience value)
Pay-As-You-Go: $Y per unit beyond free tier
Base Plan: $Z/month includes W units (lower per-unit cost)
Overage: $V per unit beyond base plan
```

### Usage-Based Risks
- **Sticker shock:** Users surprised by large bills
  → Mitigation: Usage alerts, budget caps, cost estimates
- **Revenue unpredictability:** Hard to forecast monthly revenue
  → Mitigation: Offer base plans with committed usage
- **Gaming the system:** Users optimizing to minimize costs
  → Mitigation: Fair usage policies, transparent pricing

---

## 4. Credit-Based Systems

### How Credits Work
- Users purchase credits in bundles
- Each action costs a certain number of credits
- Unused credits roll over (or expire, depending on model)
- Top-up available without changing plan

### Credit Pricing Strategy
| Bundle Size | Per-Credit Cost | Target User |
|-------------|----------------|-------------|
| Small (100 credits) | $0.05/credit | Casual users |
| Medium (500 credits) | $0.03/credit | Regular users |
| Large (2,000 credits) | $0.02/credit | Power users |
| Enterprise (10,000+) | Custom | Organizations |

### Credit System Benefits
- Predictable cost per action for users
- Scalable revenue for product
- Easy to implement top-ups and overages
- Users feel in control of spending

### Credit System Risks
- Complexity in understanding cost per action
- Users may hoard credits and not use the product
- Need clear expiration policy

---

## 5. Seat-Based / Team Pricing

### Pricing Models
| Model | Formula | Best For |
|-------|---------|----------|
| **Per-Seat Flat** | $X per user/month | Simple products, consistent usage per user |
| **Per-Seat Tiered** | $X for 1-5, $Y for 6-20, $Z for 20+ | Products where team size correlates with value |
| **Seat Bundle** | $X for up to 5 seats, $Y for up to 20 seats | Products where teams buy in groups |
| **Hybrid Seat + Usage** | $X per seat + $Y per usage unit | Products with both collaboration and consumption |

### Seat Pricing Best Practices
- Offer volume discounts (more seats = lower per-seat cost)
- Make it easy to add/remove seats
- Provide admin tools for seat management
- Consider "inactive user" policies (don't charge for unused seats)

---

## 6. Free Trial vs. Free Plan vs. No Free Access

### Free Trial
```
Structure: Full access for X days, then payment required
Length: 7-14 days (sweet spot for most products)
CC Required: No (higher starts) vs. Yes (higher conversion)
Best For: Products where full experience demonstrates value
Risk: Users try and leave without converting
```

### Free Plan (Freemium)
```
Structure: Limited features or usage forever, paid upgrade available
Scope: Enough to experience value, not complete workflow
Best For: Products with network effects, viral growth potential
Risk: Users stay on free tier indefinitely
```

### No Free Access
```
Structure: Pay from day one, no free tier or trial
Best For: Premium products, high-value tools, niche markets
Risk: High barrier to entry, lower conversion
Mitigation: Money-back guarantee, demo version, free consultation
```

### Combination Approach
```
Free Plan + Paid Trial: Free tier always available + trial of paid features
Free Trial + Free Plan: Trial of full features, then drop to free tier
No Free + Money-Back: Pay upfront, refund if not satisfied
```

---

## 7. Hard vs. Soft Paywalls

### Hard Paywall
- Blocks access entirely until payment
- Best for: Niche tools, high-value products, enterprise
- Risk: Users bounce before experiencing value
- Mitigation: Free trial, demo, transparent pricing page

### Soft Paywall
- Allows limited usage, prompts upgrade
- Best for: Most SaaS, consumer apps, growth-focused
- Risk: Users may be satisfied with free tier
- Mitigation: Strategic usage limits, compelling upgrade prompts

### Hybrid Paywall
- Some features free, some gated
- Best for: AI tools, content platforms, utilities
- Risk: Complexity in managing free vs. paid boundaries
- Mitigation: Clear feature differentiation, easy upgrade path

### Progressive Paywall
- Starts soft, gets firmer as usage increases
- Best for: Trial-based, freemium with usage limits
- Risk: Users may feel baited and switched
- Mitigation: Transparent communication about limits upfront

---

## 8. Feature Gating vs. Usage Gating

### Feature Gating
```
Approach: Certain features are locked behind paid tiers
Pros: Clear value proposition, easy to understand
Cons: Users can't experience full product on free tier
Best For: Products with distinct feature sets per tier
```

### Usage Gating
```
Approach: All features available, but limited by usage quota
Pros: Users experience full product, form habits
Cons: May reduce perceived value of paid tier
Best For: Products where usage correlates with value
```

### Combined Approach (Recommended)
```
Free Tier: Core features + limited usage
Paid Tier: All features + higher/unlimited usage
Premium Tier: Everything + advanced features + priority
```

---

## 9. Launch Pricing Strategy

### Early-Access / Beta Pricing
```
Phase 1: Beta (Free or Very Low Price)
- Goal: Gather feedback, build user base
- Duration: 1-3 months
- Price: Free or 50-75% off launch price

Phase 2: Launch (Introductory Price)
- Goal: Convert beta users, attract early adopters
- Duration: 3-6 months
- Price: 20-30% off standard price
- Offer: Grandfathering for early users

Phase 3: Standard (Full Price)
- Goal: Sustainable revenue, market positioning
- Duration: Ongoing
- Price: Standard market rate
- Offer: Annual discount, referral program
```

### Launch Pricing Principles
- Start lower, increase over time (easier than decreasing)
- Grandfather early users at their price (builds loyalty)
- Communicate price increases transparently
- Use launch pricing as a marketing tool, not a crutch

---

## 10. Premium Positioning

### How to Price Premium
- Price above market midpoint
- Emphasize quality, exclusivity, and outcomes
- Use premium branding (design, copy, UX)
- Offer premium support and service levels
- Limit free tier or trial availability

### Premium Positioning Signals
- Higher price = higher perceived quality (psychological effect)
- Exclusive features not available in lower tiers
- Premium branding and design
- Dedicated support with fast response times
- Custom integrations and white-glove onboarding

### Premium Risks
- Smaller addressable market
- Higher user expectations
- More scrutiny on value delivery
- Competitors may undercut on price

---

## 11. Low-Friction Entry Pricing

### How to Reduce Friction
- Free tier with generous scope
- No credit card required for trial
- Simple, transparent pricing page
- Clear value communication before paywall
- Easy cancellation process

### Low-Friction Principles
- Remove barriers at every step
- Let users experience value before paying
- Make the upgrade decision feel natural, not forced
- Use social proof and testimonials at key moments
- Offer money-back guarantees for paid tiers

---

## 12. Decoy Tier Logic

### The Classic Decoy
```
Starter: $9/month (basic features)
Pro: $19/month (all features, highlighted as "Most Popular")
Business: $39/month (everything + team features)
```
The Business tier makes Pro look like a great value. The Starter tier makes Pro look affordable.

### The Premium Anchor
```
Pro: $49/month (full features)
Business: $99/month (everything + priority)
Enterprise: $199/month (everything + custom)
```
The Enterprise tier makes Business look reasonable.

### The Budget Anchor
```
Free: $0 (limited)
Basic: $5/month (core features)
Pro: $15/month (everything)
```
The Free tier makes Basic look like a small investment.

---

## 13. Plan Naming Strategy

### Standard Naming Conventions
| Tier Level | Common Names |
|------------|-------------|
| Entry | Free, Starter, Basic, Lite |
| Mid | Pro, Plus, Premium, Standard |
| High | Business, Team, Professional, Advanced |
| Top | Enterprise, Ultimate, Max, Unlimited |

### Naming Psychology
- "Pro" signals professionalism and capability
- "Plus" signals more value than the base
- "Business" signals team/organizational use
- "Enterprise" signals scale and customization
- Avoid negative connotations (e.g., "Cheap" tier)

### Naming Best Practices
- Keep it simple and intuitive
- Match names to target audience
- Use names that signal value progression
- Test names with your audience

---

## 14. Founder-Led Early Pricing Strategy

### Principles
- Price based on value, not cost
- Start with what feels "too high" and adjust down if needed
- Don't undervalue your product because you're the founder
- Get feedback from early users on pricing perception
- Be prepared to iterate based on data

### Common Founder Mistakes
- Underpricing due to imposter syndrome
- Overcomplicating pricing with too many options
- Not testing pricing assumptions with real users
- Setting prices based on costs rather than value

---

## 15. Regional Pricing Considerations

### Why Regional Pricing Matters
- Purchasing power varies dramatically by country
- A price that's fair in the US may be prohibitive in other markets
- Ignoring regional pricing limits global growth
- Some competitors may already offer regional pricing

### Regional Pricing Strategy
| Region | Multiplier | Rationale |
|--------|-----------|-----------|
| North America / Western Europe | 1.0× | Baseline |
| Eastern Europe / Latin America | 0.6-0.8× | Lower purchasing power |
| Southeast Asia / India | 0.4-0.6× | Significantly lower purchasing power |
| Africa | 0.3-0.5× | Lowest purchasing power |
| Australia / Japan | 1.0-1.2× | Higher purchasing power |

### Implementation
- Use geo-IP to detect user location
- Show prices in local currency
- Adjust features per region if needed
- Communicate regional pricing transparently

---

## 16. B2B Custom Pricing / Contact Sales

### When to Use "Contact Sales"
- Enterprise features that vary by customer
- Custom integrations or SLAs
- Volume pricing for large organizations
- Products where price negotiations are expected

### Best Practices
- Still show standard pricing for smaller tiers
- Make the "Contact Sales" button prominent but not pushy
- Have a clear process for responding to inquiries
- Provide a pricing range or starting point if possible
- Don't use "Contact Sales" to hide pricing for standard tiers

### Enterprise Pricing Structure
```
Starter: $X/month (self-serve)
Pro: $Y/month (self-serve)
Business: $Z/month (self-serve)
Enterprise: Contact Sales (custom pricing, SLAs, integrations)
```

---

## 17. Enterprise Not-Yet-Priced Placeholder Flows

### When to Use Placeholder
- Enterprise features are in development
- Pricing model is still being determined
- Sales team needs to gauge interest first
- Custom enterprise packages are being built

### Placeholder Flow
```
Enterprise Tier Card:
- "Custom pricing for large teams"
- Feature list: [Everything in Business] + [Custom integrations] + [Dedicated support] + [SLA guarantees]
- CTA: "Contact Sales" → Form with: Company name, team size, use case, contact info
- Auto-response: "Thanks! Our team will reach out within 24 hours."
```

### Transition to Priced Enterprise
- Once pricing is determined, update the tier card
- Notify interested prospects with the new pricing
- Grandfather early enterprise customers at negotiated rates
- Update marketing materials and website

---

## 18. Cancellation Friction Ethics and Retention-Safe Tactics

### What's Ethical
- Easy, one-click cancellation
- Clear refund policy
- Transparent billing terms
- Honest communication about what happens after cancellation

### What's Not Ethical (Dark Patterns)
- Hidden cancellation buttons
- Forced phone calls to cancel
- Multiple confirmation screens designed to frustrate
- "We'll email you a cancellation link" with no follow-through
- Charging after cancellation
- Making it harder to cancel than to subscribe

### Retention-Safe Tactics
| Tactic | Description | Ethical? |
|--------|-------------|----------|
| **Pause option** | "Pause your subscription for 30 days instead of canceling" | ✅ Yes |
| **Downgrade prompt** | "Would you like to downgrade to a lower tier instead?" | ✅ Yes |
| **Feedback request** | "We'd love to know why you're leaving" | ✅ Yes |
| **Save offer** | "Stay for 3 months at 30% off" | ✅ Yes |
| **Exit survey** | Optional survey about cancellation reason | ✅ Yes |
| **Hidden cancellation** | Make it hard to find the cancel button | ❌ No |
| **Forced retention** | "You can't cancel, only pause" | ❌ No |
| **Guilt tripping** | "Are you sure? Your team will lose access!" | ❌ No |
| **Multiple confirmations** | 5+ screens to confirm cancellation | ❌ No |

### The Win-Back Flow
```
1. User clicks "Cancel Subscription"
2. Show pause option: "Pause for 30 days instead?"
3. If no, show downgrade option: "Downgrade to [lower tier]?"
4. If no, show save offer: "Stay for 3 months at [discount]?"
5. If no, show exit survey: "Help us improve — why are you leaving?"
6. Process cancellation immediately
7. Send confirmation email with reactivation link
8. Send win-back email after 14-30 days
```

---

## 19. Introductory Offers

### Types of Introductory Offers
| Type | Structure | Best For |
|------|-----------|----------|
| **Discounted first month** | 50% off first month | Quick conversion boost |
| **Extended trial** | 30 days instead of 14 | Products needing longer evaluation |
| **Bundle offer** | Pro + add-ons at Pro price | Increasing perceived value |
| **Early-bird pricing** | Lock in launch price forever | Building initial user base |
| **Referral bonus** | Free month for each referral | Viral growth |

### Introductory Offer Principles
- Make the offer time-limited (creates urgency)
- Ensure the regular price is visible alongside the offer
- Auto-convert to regular pricing after the offer period
- Communicate the conversion clearly (no surprises)
- Track the effectiveness of each offer type

---

## 20. Limited-Time Offers

### When to Use Limited-Time Offers
- Product launches
- Seasonal promotions
- Competitor price changes
- Milestone celebrations
- Win-back campaigns

### Limited-Time Offer Best Practices
- Use real deadlines (not fake countdown timers)
- Communicate the offer clearly and prominently
- Make the value obvious (show the savings)
- Follow through on the deadline (don't extend)
- Track conversion rates during the offer period

---

## 21. Onboarding-Linked Upsells

### How Onboarding Links to Monetization
```
Step 1: User signs up
Step 2: Onboarding walks through core features
Step 3: User completes first meaningful action (value moment)
Step 4: Soft upsell: "Enjoying [feature]? Upgrade to [tier] for more."
Step 5: If user skips, don't push again until next milestone
```

### Onboarding Upsell Principles
- Show upsell AFTER the user experiences value, not before
- Make the upsell feel like a natural next step
- Don't interrupt the onboarding flow with aggressive paywalls
- Use the user's own data to personalize the upsell
- Offer a clear reason to upgrade (not just "go premium")

---

## 22. Value Metric Selection

### How to Choose the Right Value Metric
A good value metric:
1. **Correlates with value delivered** — More usage = more value
2. **Scales with customer size** — Larger customers use more
3. **Is easy to understand** — Users know what they're paying for
4. **Is hard to game** — Users can't easily reduce usage without reducing value
5. **Grows with the customer** — As the customer grows, so does the metric

### Common Value Metrics
| Metric | Product Type | Pros | Cons |
|--------|-------------|------|------|
| **Per user/seat** | Collaboration tools | Simple, scales with team | Doesn't capture usage intensity |
| **Per API call** | Developer tools | Directly tied to usage | Can discourage usage |
| **Per generation** | AI tools | Clear cost basis | Users may feel nickel-and-dimed |
| **Per project** | Creative tools | Natural workflow unit | Hard to define "project" |
| **Per GB stored** | Data tools | Directly tied to cost | Users may not understand storage |
| **Per task completed** | Productivity tools | Tied to outcomes | Hard to measure consistently |

---

## 23. Price Anchoring

### Psychological Price Anchoring Techniques
| Technique | How It Works | Example |
|-----------|-------------|---------|
| **Decoy pricing** | Add a middle tier that makes the target tier look best value | $9 → $19 → $39 (makes $19 look great) |
| **Premium anchor** | Show a high price first to make lower prices seem affordable | "Enterprise: $199/mo" makes "$29/mo Pro" look cheap |
| **Savings display** | Show what the user saves with annual pricing | "$14/mo or $120/yr (save $48!)" |
| **Per-day breakdown** | Break monthly price into daily cost | "$14/mo = just $0.47/day" |
| **Comparison to alternatives** | Show how the product compares to manual work | "Save 5 hours/week = $200/week in time" |

---

## 24. Pricing Page Structure

### Recommended Pricing Page Layout
```
1. HEADLINE: Clear value proposition
   "Plans that grow with your business"

2. TOGGLE: Monthly / Annual (Annual pre-selected with savings badge)

3. TIER CARDS: 3 tiers side-by-side
   - Each card: Name, price, feature list, CTA
   - Middle card highlighted as "Most Popular"
   - Annual prices shown with monthly equivalent

4. FEATURE COMPARISON TABLE: Below tier cards
   - Rows: Features
   - Columns: Tiers
   - Checkmarks and X marks for clarity

5. FAQ SECTION: Common pricing questions
   - "Can I cancel anytime?"
   - "What happens when my trial ends?"
   - "Do you offer discounts for nonprofits?"
   - "Can I switch plans later?"

6. TRUST SIGNALS: Bottom of page
   - "Trusted by X+ companies"
   - "30-day money-back guarantee"
   - "Cancel anytime"
   - Payment method logos

7. CTA: Final call to action
   - "Start your free trial"
   - "Get started in 2 minutes"
```

---

## 25. Pricing Psychology That Can Improve or Harm Long-Term Retention

### Improves Retention
- ✅ Transparent pricing with no hidden fees
- ✅ Easy cancellation with win-back offers
- ✅ Value reinforcement through usage reports
- ✅ Graceful downgrade paths
- ✅ Grandfathering for loyal customers
- ✅ Annual discounts (commits users for longer)
- ✅ Clear upgrade paths tied to user milestones
- ✅ Social proof at key conversion moments

### Harms Retention
- ❌ Surprise price increases without notice
- ❌ Hidden fees discovered at checkout
- ❌ Difficult cancellation processes
- ❌ Aggressive paywalls before value delivery
- ❌ Too many tiers causing decision paralysis
- ❌ Free tier that's too limited to be useful
- ❌ Trial that requires credit card with no warning
- ❌ Pricing that doesn't match the value delivered
