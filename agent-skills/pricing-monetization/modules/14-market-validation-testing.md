# Module N: Market Validation & Pricing Testing

## Purpose
Validate pricing assumptions with real market signals before full launch. Prevents agents from committing to pricing that sounds good in theory but fails in practice.

## When to Invoke
During Phase 4 (Plan Generation), before presenting the final plan for approval. Also useful after launch to validate ongoing pricing.

## Required Inputs
- Proposed pricing structure (from Modules C, D, K, M)
- Target audience definition
- Any existing user data or feedback (if available)

## Validation Methods

### Method 1: Willingness-to-Pay Survey

```
SURVEY TEMPLATE: Willingness to Pay
=====================================

Question 1 (Van Westendorp Price Sensitivity Meter):
"At what price would you consider this product so inexpensive that you'd question its quality?"
→ Record: Too Cheap threshold

"At what price would you consider this product a good deal?"
→ Record: Cheap/Good Value threshold

"At what price would you start to feel this product is getting expensive, but you'd still consider it?"
→ Record: Expensive threshold

"At what price would you consider this product too expensive to buy?"
→ Record: Too Expensive threshold

Analysis:
- Optimal Price Point: Where "Too Cheap" and "Too Expensive" curves intersect
- Acceptable Range: Between "Cheap/Good Value" and "Expensive" thresholds
- Sample Size Needed: Minimum 100 responses per audience segment

Question 2 (Gabor-Granger Method):
"Would you buy [product name] at $X/month?"
→ Test at 5 price points: $5, $10, $15, $20, $25
→ Calculate demand curve and revenue-maximizing price
```

### Method 2: Landing Page Pricing Test

```
LANDING PAGE TEST PROTOCOL
===========================

Setup:
- Create 3 landing page variants with different pricing
- Variant A: Low price ($X-20%)
- Variant B: Medium price ($X)
- Variant C: High price ($X+20%)
- Drive equal traffic to each variant (minimum 500 visitors per variant)
- Track: Click-through rate to pricing page, signup intent, email captures

Metrics to Measure:
- Pricing Page View Rate: % of visitors who click to see pricing
- Signup Intent Rate: % who click "Get Started" or "Start Free Trial"
- Email Capture Rate: % who enter email on pricing page
- Bounce Rate on Pricing Page: % who leave immediately

Decision Criteria:
- If Variant A has highest signup intent but lowest revenue → Price may be too low
- If Variant C has lowest signup intent but highest revenue per converter → Price may be optimal
- If Variant B has balanced signup intent and revenue → Likely optimal range
- If all variants have <2% signup intent → Value proposition issue, not pricing

Duration: 14-30 days minimum
```

### Method 3: Competitor User Survey

```
COMPETITOR USER SURVEY TEMPLATE
================================

Target: Users of competing products
Sample Size: 20-50 respondents per competitor

Questions:
1. "What do you currently pay for [Competitor Name]?"
   → Validates competitor pricing data

2. "How satisfied are you with the value you get for the price?"
   → Scale: 1 (terrible value) to 5 (excellent value)
   → If average <3: Competitor may be overpriced (opportunity)
   → If average >4: Competitor has strong value perception (barrier)

3. "What features do you wish [Competitor Name] had?"
   → Identifies gaps your product could fill

4. "What would make you switch to a new product?"
   → Lower price? Better features? Easier to use? Better support?

5. "What's the maximum you'd pay for a product that [your value proposition]?"
   → Direct willingness-to-pay data

6. "How important is [your unique feature] to you?"
   → Scale: 1 (not important) to 5 (critical)
   → If average <3: Feature may not justify premium pricing
```

### Method 4: Fake Door / Smoke Test

```
FAKE DOOR TEST PROTOCOL
========================

Purpose: Test demand for pricing tiers before building them

Setup:
- Add pricing page to product with proposed tiers
- Track clicks on each tier's "Get Started" or "Subscribe" button
- When user clicks, show message: "This plan is coming soon! Enter email to be notified."
- Measure interest level by tier

Metrics:
- Click-through rate per tier
- Email capture rate per tier
- Drop-off rate at pricing page

Interpretation:
- High clicks on Free tier, low on paid → Price may be too high
- Balanced clicks across tiers → Good tier structure
- High clicks on expensive tier → May be underpriced
- Low clicks on all tiers → Value proposition issue, not pricing

Duration: 7-14 days
Minimum Sample: 500+ product visitors
```

### Method 5: Early Adopter Pricing Interview

```
INTERVIEW PROTOCOL: Early Adopters
====================================

Target: 5-10 potential users who fit your ideal customer profile
Format: 30-minute video or phone call

Script:
1. "Walk me through how you currently solve [problem your app solves]"
   → Understand current workflow and alternatives

2. "What tools do you use? What do you pay for them?"
   → Validate competitor pricing and usage

3. "What's the most frustrating part of your current solution?"
   → Identify pain points your app could solve

4. "If I showed you a tool that solved [pain point], how much would that be worth to you per month?"
   → Direct value assessment

5. "Would you pay $X/month for that? Why or why not?"
   → Test specific price point

6. "What would make it worth $Y/month (2× your proposed price)?"
   → Understand value ceiling

7. "At what price would you definitely not buy it?"
   → Understand price floor

8. "What features would you absolutely need? What would be nice to have?"
   → Validate tier structure

Analysis:
- Calculate average willingness-to-pay across interviews
- Identify features mentioned by 3+ users as "absolutely needed"
- Note price resistance points
- Look for patterns in how users describe value
```

## Validation Decision Framework

After collecting validation data, use this framework to adjust pricing:

| Validation Result | Interpretation | Action |
|-------------------|----------------|--------|
| Survey WTP > Proposed Price | Users willing to pay more | Test higher price (10-20% increase) |
| Survey WTP < Proposed Price | Users want lower price | Test lower price (10-20% decrease) |
| Landing Page CTR > 5% | Strong interest at this price | Maintain or test slightly higher |
| Landing Page CTR < 2% | Weak interest at this price | Test lower price or improve value prop |
| Fake Door: High clicks on expensive tier | May be underpriced | Test higher price for that tier |
| Fake Door: Low clicks on all paid tiers | Free tier too generous or paid not compelling | Restructure tiers |
| Interviews: Consistent WTP range | Reliable signal | Price within that range |
| Interviews: Wide WTP variance | Uncertain market | Price conservatively; test multiple tiers |

## Confidence Scoring

Rate the reliability of your pricing recommendation:

```
CONFIDENCE SCORING FRAMEWORK
==============================

Data Sources (score 1 point each):
- [ ] Live competitor research (not inferred)
- [ ] Willingness-to-pay survey (100+ responses)
- [ ] Landing page pricing test (500+ visitors per variant)
- [ ] Competitor user survey (20+ respondents per competitor)
- [ ] Fake door / smoke test (500+ product visitors)
- [ ] Early adopter interviews (5+ interviews)
- [ ] Existing user data (conversion, churn, usage metrics)
- [ ] Market research reports or industry data

Total Points: 0-8

Confidence Levels:
- 0-2 points: LOW confidence — pricing is speculative; validate before launch
- 3-4 points: MEDIUM confidence — reasonable estimate; test after launch
- 5-6 points: HIGH confidence — data-driven pricing; launch with monitoring
- 7-8 points: VERY HIGH confidence — robust validation; iterate post-launch

Minimum Required for Launch Recommendation: 3 points
```

## Output Schema

```json
{
  "pricing_validation": {
    "methods_used": ["string"],
    "sample_sizes": {
      "survey_responses": "number",
      "landing_page_visitors": "number",
      "interview_count": "number",
      "fake_door_clicks": "number"
    },
    "willingness_to_pay": {
      "survey_optimal_price": "number or null",
      "survey_acceptable_range_low": "number or null",
      "survey_acceptable_range_high": "number or null",
      "interview_average_wtp": "number or null",
      "interview_price_floor": "number or null",
      "interview_price_ceiling": "number or null"
    },
    "landing_page_results": {
      "variant_a_price": "number",
      "variant_a_ctr": "percentage",
      "variant_b_price": "number",
      "variant_b_ctr": "percentage",
      "variant_c_price": "number",
      "variant_c_ctr": "percentage",
      "optimal_variant": "string"
    },
    "fake_door_results": {
      "free_tier_clicks": "number",
      "tier_1_clicks": "number",
      "tier_2_clicks": "number",
      "tier_3_clicks": "number",
      "most_popular_tier": "string"
    },
    "confidence_score": "0-8",
    "confidence_level": "low | medium | high | very_high",
    "recommended_price_adjustment": "percentage or null",
    "validation_insights": ["string"],
    "next_steps": ["string"]
  }
}
```

## Dependencies / Related Skills
- Module B: Competitor Research (provides competitor data for surveys)
- Module C: Market Positioning (provides base pricing for testing)
- Module K: Quality Assessment (quality-adjusted pricing for validation)
- Module M: Differentiation Analysis (unique value props to test)

## Failure / Fallback Behavior

| Scenario | Fallback |
|----------|----------|
| Cannot recruit survey respondents | Use competitor user interviews instead; lower confidence |
| Landing page test inconclusive | Extend test duration; drive more traffic |
| Fake door test shows low interest across all tiers | Value proposition issue; revisit product-market fit |
| Interviews give wildly different WTP | Price conservatively; use multi-tier structure to capture range |
| User refuses validation testing | Present pricing with LOW confidence; recommend post-launch testing |

## Example Usage

### Scenario: AI Writing Assistant — Market Validation

**Methods Used**:
1. Willingness-to-pay survey (150 freelance writers)
2. Landing page test (600 visitors per variant)
3. Early adopter interviews (8 interviews)

**Survey Results**:
- Optimal Price Point: $11/month
- Acceptable Range: $8-$16/month
- Too Cheap threshold: $5/month
- Too Expensive threshold: $22/month

**Landing Page Results**:
- Variant A ($8/mo): 8.2% signup intent
- Variant B ($12/mo): 5.4% signup intent
- Variant C ($18/mo): 2.1% signup intent
- Revenue-maximizing: Variant B ($12/mo × 5.4% = $0.648/visitor)

**Interview Insights**:
- Average WTP: $10.50/month
- Price floor: $6/month (below this, users question quality)
- Price ceiling: $18/month (above this, users switch to ChatGPT Plus)
- Key value drivers: Time saved on drafting, template variety, tone control
- Feature requests: API access, team collaboration (not willing to pay extra yet)

**Fake Door Results**:
- Free tier: 45% of clicks
- Pro ($12/mo): 40% of clicks
- Business ($24/mo): 15% of clicks
- Most popular paid tier: Pro

**Confidence Score**: 6/8 points (survey ✓, landing page ✓, interviews ✓, fake door ✓)
**Confidence Level**: HIGH

**Recommended Price Adjustment**: Current proposed price $14/mo → Adjust to $12/mo (within survey acceptable range, validated by landing page and interviews)

**Validation Insights**:
1. $12/mo is the sweet spot — balances conversion rate and revenue per user
2. Pro tier is most popular — structure features to make Pro compelling
3. Business tier has lower interest — consider reducing price or adding more value
4. Users value time savings most — emphasize this in pricing copy

**Next Steps**:
1. Launch at $12/mo Pro, $24/mo Business
2. Monitor conversion rates for 30 days
3. Test $14/mo variant with 10% of traffic after 60 days
4. Survey users at 30 days to confirm value perception
