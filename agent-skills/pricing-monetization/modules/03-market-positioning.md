# Module C: Market Positioning & Price Benchmark Skill

## Purpose
Place the user's app against budget, standard, premium, and niche value positions. Estimate where the app most credibly fits and flag risks of overpricing or underpricing.

## When to Invoke
After Module B (Competitor Pricing Research) or when the user skips research but needs pricing guidance. Always runs during Phase 3 (Evaluation).

## Required Inputs
- Output from Module A: Intake Summary (app type, audience, value proposition)
- Output from Module B: Competitor Research (if available), OR inferred market patterns

## Optional Inputs
- User's desired market positioning (budget, mid, premium, niche)
- Product maturity level (new, growing, established)
- Known differentiators or unique features

## Positioning Framework

### Market Segment Matrix

Map the app against this matrix:

| Segment | Price Level | Target Audience | Value Expectation | Feature Expectation |
|---------|-------------|-----------------|-------------------|---------------------|
| **Budget** | Low | Price-sensitive, casual, individual | "Good enough" | Core features only, limited scope |
| **Standard** | Mid-market | General users, small teams, prosumers | Reliable, complete | Well-rounded, competitive |
| **Premium** | High | Professionals, businesses, enterprises | Superior outcomes, trust | Advanced features, support, automation |
| **Niche** | Variable | Specific use-case audience | Specialized value | Tailored features, domain expertise |

### Positioning Assessment

Evaluate the app on these dimensions:

| Dimension | Score (1–5) | Notes |
|-----------|-------------|-------|
| Feature completeness vs. market | 1–5 | More features = higher pricing ceiling |
| Brand maturity and trust signals | 1–5 | New brand = pricing discount expected |
| Audience willingness-to-pay | 1–5 | B2B > prosumer > consumer generally |
| Value obviousness (time-to-value) | 1–5 | Faster value = easier pricing |
| Differentiation from alternatives | 1–5 | Unique = pricing power; commodity = price pressure |
| Switching cost for users | 1–5 | High switching cost = pricing retention |
| Outcome measurability (ROI clarity) | 1–5 | Measurable ROI = higher pricing support |

### Price Range Estimation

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

## Overpricing Risk Flags

| Flag | Description | Risk Level |
|------|-------------|------------|
| Pricing above premium competitors without premium features | Will cause high bounce on pricing page | 🔴 High |
| High price + new brand + no trial | Users won't trust the value proposition | 🔴 High |
| Complex pricing with unclear value | Confusion leads to abandoned carts | 🟡 Medium |
| No free tier in a free-dominated category | Will lose top-of-funnel acquisition | 🟡 Medium |
| Annual-only pricing in a new category | Users want to test before committing | 🟡 Medium |

## Underpricing Risk Flags

| Flag | Description | Risk Level |
|------|-------------|------------|
| Pricing significantly below budget competitors | May signal low quality to users | 🔴 High |
| Free tier that includes all core value | Users never convert to paid | 🔴 High |
| No premium tier for B2B audience | Leaving money on the table | 🟡 Medium |
| Single low-priced tier | No upgrade path; limited revenue growth | 🟡 Medium |
| No annual billing option | Higher churn, lower cash flow | 🟡 Medium |

## Output Schema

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

## Dependencies / Related Skills
- Module B: Competitor Pricing Research (primary input)
- Module D: Tier Design Skill (consumes this output)

## Failure / Fallback Behavior
| Scenario | Fallback |
|----------|----------|
| No competitor data available | Use broad category averages; state assumptions clearly |
| App category is novel with no comparables | Use analogous categories; explain the analogy |
| Scoring is uncertain | Assign medium scores and flag uncertainty |
| Conflicting signals (great features, new brand) | Weight brand maturity heavily for new products |

## Example Usage
### Scenario: AI Writing Assistant for Freelance Writers
**Input from Module A**: App type: AI writing assistant, Audience: Freelance writers (prosumer), Value proposition: Faster drafting and editing, Maturity: New product (3 months)
**Input from Module B**: Market price range: $0–$200/mo, Mid-market competitors: $16–49/mo

**Positioning Assessment**:
| Dimension | Score | Rationale |
|-----------|-------|-----------|
| Feature completeness | 3/5 | Good core features, not as broad as Jasper |
| Brand maturity | 1/5 | New product, no established trust |
| Audience willingness-to-pay | 3/5 | Freelancers willing to pay, but price-sensitive |
| Value obviousness | 4/5 | Writing quality is immediately visible |
| Differentiation | 3/5 | Many AI writing tools exist |
| Switching cost | 2/5 | Easy to switch between tools |
| Outcome measurability | 3/5 | Time saved is measurable but subjective |

**Total Score**: 19/35 → At market midpoint
**Estimated Price Range**: Monthly: $12–$25/mo, Annual: $99–$229/yr
**Adjustments**: Maturity discount: -20%, Audience multiplier: ×1.2 (prosumer)
**Adjusted range**: $10–$20/mo, $84–$170/yr
**Risk Flags**: ⚠️ Underpricing risk: No premium tier for freelance agencies
⚠️ Overpricing risk: Don't price above ChatGPT Plus ($20) without clear differentiation
ℹ️ No free tier = will lose top-of-funnel in this category
**Confidence**: Medium (new category entrant, limited brand data)
