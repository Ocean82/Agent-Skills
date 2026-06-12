# Module K: App Quality & Maturity Assessment Skill

## Purpose
Systematically evaluate the app's actual quality, maturity, and usability to adjust pricing recommendations accordingly. This prevents agents from pricing a basic MVP at premium competitor levels just because competitors charge more.

## When to Invoke
During Phase 2 (Research) or Phase 3 (Evaluation), alongside competitor research. Must run before final pricing recommendation.

## Required Inputs
- App description and current feature list (from Module A)
- Development stage (idea, MVP, beta, v1.0, mature)
- Any existing user feedback or metrics (if available)

## Quality Assessment Framework

### Dimension 1: Feature Completeness & Depth
Score 1–5 based on how fully developed the core features are:

| Score | Level | Indicators |
|-------|-------|------------|
| 1 | Prototype | Basic proof of concept, many gaps, unstable |
| 2 | MVP | Core features work but are minimal; rough edges visible |
| 3 | Functional | All core features present and working; some polish needed |
| 4 | Polished | Features work well; good UX; minor gaps vs. competitors |
| 5 | Mature | Comprehensive features; excellent UX; on par or better than competitors |

### Dimension 2: UX/UI Quality
Score 1–5 based on interface quality and user experience:

| Score | Level | Indicators |
|-------|-------|------------|
| 1 | Rough | Inconsistent design, confusing navigation, visual issues |
| 2 | Basic | Functional but unpolished; some friction in user flows |
| 3 | Decent | Clean design; intuitive navigation; minor UX gaps |
| 4 | Good | Polished interface; smooth user flows; professional feel |
| 5 | Excellent | Best-in-class UX; delightful interactions; zero friction |

### Dimension 3: Performance & Reliability
Score 1–5 based on speed, stability, and error handling:

| Score | Level | Indicators |
|-------|-------|------------|
| 1 | Unstable | Frequent crashes, slow responses, data loss possible |
| 2 | Buggy | Occasional errors, slow in places, some reliability issues |
| 3 | Adequate | Generally stable; occasional slowdowns; errors handled |
| 4 | Reliable | Fast, stable; good error handling; rare issues |
| 5 | Enterprise-grade | 99.9%+ uptime; instant responses; graceful error recovery |

### Dimension 4: Onboarding & Time-to-Value
Score 1–5 based on how quickly new users experience value:

| Score | Level | Indicators |
|-------|-------|------------|
| 1 | None | No onboarding; users left to figure it out |
| 2 | Basic | Simple welcome screen; minimal guidance |
| 3 | Structured | Step-by-step onboarding; tooltips; help docs |
| 4 | Guided | Contextual onboarding; interactive tutorials; quick wins |
| 5 | Frictionless | Instant value; personalized onboarding; <30s to "aha moment" |

### Dimension 5: Brand & Trust Signals
Score 1–5 based on perceived trustworthiness and brand strength:

| Score | Level | Indicators |
|-------|-------|------------|
| 1 | Unknown | No brand presence; no social proof; looks amateur |
| 2 | Emerging | Basic branding; few reviews; minimal social proof |
| 3 | Building | Consistent branding; some reviews/testimonials; growing presence |
| 4 | Established | Strong branding; many positive reviews; recognized in niche |
| 5 | Market Leader | Industry-standard brand; extensive social proof; media coverage |

### Dimension 6: Support & Documentation
Score 1–5 based on help resources and customer support:

| Score | Level | Indicators |
|-------|-------|------------|
| 1 | None | No help docs; no support channels |
| 2 | Minimal | Basic FAQ; email support (slow response) |
| 3 | Adequate | Documentation library; email support; some self-help |
| 4 | Good | Comprehensive docs; live chat; knowledge base; video tutorials |
| 5 | Excellent | 24/7 support; community forum; detailed docs; training resources |

## Maturity Adjustment Multiplier

After scoring all 6 dimensions, apply the maturity multiplier:

| Total Score (out of 30) | Product Stage | Price Multiplier |
|-------------------------|---------------|------------------|
| 6–12 | Early MVP / Prototype | 0.4× – 0.6× |
| 13–18 | MVP with polish | 0.6× – 0.75× |
| 19–22 | Solid v1.0 | 0.75× – 0.9× |
| 23–26 | Mature product | 0.9× – 1.0× |
| 27–30 | Market-leading quality | 1.0× – 1.2× |

## Quality-Adjusted Pricing Formula

```
Step 1: Get base market price range from Module C (Market Positioning)
Step 2: Calculate quality score (sum of 6 dimensions, out of 30)
Step 3: Determine maturity multiplier from table above
Step 4: Apply formula:

Adjusted Price = Base Market Price × Maturity Multiplier

Example:
Base Market Price (from Module C): $12–$25/mo
Quality Score: 18/30 (MVP with polish)
Maturity Multiplier: 0.6× – 0.75×
Adjusted Price Range: $7.20 – $18.75/mo
Recommended Starting Price: $9–$12/mo (conservative entry)
```

## Quality vs. Competitor Comparison

For each major competitor identified in Module B, compare quality dimensions:

```
QUALITY COMPARISON MATRIX
==========================

Dimension           | Your App | Competitor A | Competitor B | Gap
--------------------|----------|--------------|--------------|-----
Feature Completeness|    3     |      5       |      4       |  -1 to -2
UX/UI Quality       |    3     |      4       |      3       |  0 to -1
Performance         |    4     |      4       |      3       |  0 to +1
Onboarding          |    2     |      4       |      3       |  -1 to -2
Brand & Trust       |    2     |      5       |      3       |  -1 to -3
Support & Docs      |    2     |      4       |      3       |  -1 to -2
--------------------|----------|--------------|--------------|-----
TOTAL               |   16     |     26       |     19       |  -3 to -10
```

**Interpretation:**
- If your total is 80%+ of the best competitor: You can price at or near market rate
- If your total is 60–80%: Price 20–40% below market rate
- If your total is <60%: Price 40–60% below market rate; focus on improving quality first

## Red Flags That Should Trigger Price Reduction

| Red Flag | Price Impact | Action |
|----------|-------------|--------|
| Quality score <15/30 | -30% to -50% | Improve quality before pricing |
| Onboarding score ≤2 | -15% | Add better onboarding flow |
| Brand score ≤2 | -10% to -20% | Add social proof and trust signals |
| Performance score ≤2 | -20% | Fix stability issues first |
| Major feature gaps vs. competitors | -15% to -25% | Either add features or price lower |
| No support channels | -10% | Add at minimum email support |
| No documentation | -10% | Create basic help docs |
| Multiple scores at 1 | -25% to -40% | Product not ready for paid pricing |

## Output Schema

```json
{
  "quality_assessment": {
    "dimension_scores": {
      "feature_completeness": "1-5",
      "ux_ui_quality": "1-5",
      "performance_reliability": "1-5",
      "onboarding_time_to_value": "1-5",
      "brand_trust_signals": "1-5",
      "support_documentation": "1-5"
    },
    "total_quality_score": "number (out of 30)",
    "maturity_level": "early_mvp | mvp_with_polish | solid_v1 | mature | market_leading",
    "price_multiplier": "number (0.4-1.2)",
    "competitor_quality_comparison": [
      {
        "competitor": "string",
        "their_score": "number",
        "your_score": "number",
        "gap": "number",
        "pricing_implication": "string"
      }
    ],
    "red_flags": ["string"],
    "adjusted_price_range": {
      "monthly_low": "number",
      "monthly_high": "number",
      "recommended_starting_price": "number"
    },
    "improvement_priorities": ["string"],
    "confidence_level": "high | medium | low"
  }
}
```

## Dependencies / Related Skills
- Module B: Competitor Pricing Research (provides competitor quality data)
- Module C: Market Positioning (provides base market price range)
- Module D: Tier Design (uses quality-adjusted pricing)

## Failure / Fallback Behavior

| Scenario | Fallback |
|----------|----------|
| Cannot assess quality objectively | Ask user to self-score; apply conservative multiplier |
| App is brand new with no users | Use MVP multiplier (0.4–0.6×); flag for re-evaluation at 100 users |
| Quality varies dramatically by feature | Score each major feature area separately; average |
| User disputes quality assessment | Accept user input; note discrepancy; recommend testing with real users |

## Example Usage

### Scenario: AI Writing Assistant for Freelance Writers

**Quality Assessment Results:**

| Dimension | Score | Notes |
|-----------|-------|-------|
| Feature Completeness | 3/5 | Core writing works well; missing advanced templates |
| UX/UI Quality | 3/5 | Clean interface; some rough edges in settings |
| Performance | 4/5 | Fast response times; reliable generation |
| Onboarding | 2/5 | Basic welcome screen; no interactive tutorial |
| Brand & Trust | 2/5 | New product; no reviews or testimonials yet |
| Support & Docs | 2/5 | Email-only support; minimal documentation |

**Total Score: 16/30** → MVP with polish
**Maturity Multiplier: 0.65×**

**Base Market Price (from Module C):** $12–$25/mo
**Adjusted Price Range:** $7.80 – $16.25/mo
**Recommended Starting Price:** $9–$12/mo

**Competitor Quality Comparison:**

| Competitor | Their Score | Your Score | Gap | Pricing Implication |
|------------|-------------|------------|-----|---------------------|
| Jasper AI | 26/30 | 16/30 | -10 | Price 40-50% below Jasper |
| Copy.ai | 20/30 | 16/30 | -4 | Price 15-25% below Copy.ai |
| Writesonic | 18/30 | 16/30 | -2 | Price at or slightly below Writesonic |

**Red Flags Identified:**
- ⚠️ Onboarding score ≤2 (-15% price impact)
- ⚠️ Brand score ≤2 (-15% price impact)
- ⚠️ Support score ≤2 (-10% price impact)

**Improvement Priorities:**
1. Add interactive onboarding flow (highest impact on conversion)
2. Gather user testimonials and reviews (builds trust)
3. Create comprehensive documentation (reduces support load)

**Confidence Level:** Medium (new product, limited user data)
