# Module B: Competitor Pricing Research Skill

## Purpose
Identify comparable apps/products/services, compare pricing across budget → mid → premium tiers, analyze billing cadences, free structures, trials, paywalls, feature caps, and extract reasons for pricing differences.

## When to Invoke
After Phase 1 (Discovery) when the user has requested competitor research, or during Phase 2 (Research) as part of the standard workflow.

## Required Inputs
- App category/type (from Module A intake)
- Known competitors (if any, from Module A)
- Target audience (from Module A)

## Optional Inputs
- User-specified competitors to prioritize
- Geographic market focus
- Specific features to compare

## Research Protocol

### Step 1: Identify Comparables

Search for and identify products in these categories:

| Category | What to Look For |
|----------|------------------|
| **Direct Competitors** | Products solving the same problem for the same audience |
| **Budget Alternatives** | Lower-priced products offering subset of features or targeting price-sensitive users |
| **Mid-Market** | Standard-priced products with balanced feature sets |
| **Premium Competitors** | Higher-priced products with advanced features, brand trust, or enterprise positioning |
| **Adjacent Substitutes** | Different products that could partially substitute (e.g., a general tool vs. a niche tool) |

Aim for **3–7 total comparables** across these categories.

### Step 2: Extract Pricing Data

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
| **AI-specific limits** | If applicable: token limits, generation caps, model access |
| **Collaboration features** | Team features, sharing, permissions |
| **Premium support** | SLA, dedicated support, priority handling |
| **Business/Enterprise pricing** | "Contact sales" or listed? |
| **Lifetime deals** | Any one-time purchase option? |
| **Onboarding-to-paywall timing** | How quickly do they ask for payment? |
| **Paywall placement & frequency** | Where and how often do paywalls appear? |

### Step 3: Analyze Pricing Differences

For each competitor that is priced higher or lower, hypothesize **why**:

#### Reasons Competitors May Charge MORE:
- Stronger brand recognition and trust
- Better or more reliable outcomes
- Broader, more complete feature set
- Team/business/enterprise utility
- Network effects
- Deeper automation and workflow integration
- More trust signals, compliance certifications
- Stronger niche positioning or category ownership
- Higher switching costs (data lock-in, workflow dependence)
- Superior UX and onboarding experience
- More obvious, measurable ROI
- Larger customer base and social proof
- Established market position

#### Reasons Competitors May Charge LESS:
- Growth-focused funnel strategy (low price → high volume)
- Fewer features or narrower scope
- Targets a more price-sensitive audience
- Self-serve approach with less support overhead
- Lower differentiation from alternatives
- Lower brand power or market trust
- Operating in a commoditized category
- Intentional low-price market disruption
- Less mature product (early-stage pricing)

> **⚠️ IMPORTANT:** If evidence is not explicit, clearly label these as **"strategic hypotheses, not verified facts."**

### Step 4: Synthesize Patterns

Identify market-wide patterns:
- Typical price ranges for this category
- Common tier counts and names
- Standard free/trial approaches
- Feature gating norms
- Annual discount conventions
- Usage-based pricing prevalence

## Research Behavior

### If Web Search Is Available and Permitted
- Use web search to find current competitor pricing pages
- Record the date of research
- Note URLs or sources for reference
- If pricing is behind login or "contact sales," note that and estimate from public information or reviews

### If Web Search Is NOT Available
- Rely on known market patterns from training data
- Use user-provided competitor information
- Ask the user to provide competitor names or pricing if they have specific concerns
- Label all findings as **"Inferred from known market patterns — not live research"**

## Output Schema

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

## Dependencies / Related Skills

- Module C: Market Positioning & Price Benchmark (consumes this output)
- Module J: Skill Bank Connector (may invoke market research or web search skills)

## Failure / Fallback Behavior

| Scenario | Fallback |
|----------|----------|
| No competitors found in category | Expand to adjacent categories; label clearly |
| Pricing behind login/enterprise-only | Estimate from public sources; label as estimate |
| Web search unavailable | Use inferred patterns; label as such |
| User provides no competitor names | Suggest likely competitors based on app category |
| Category is too new/niche | Look at analogous categories; state analogies explicitly |

## Safety & Uncertainty Labeling Rules

- Never present inferred data as verified research
- Always state: "The following competitor pricing data is [verified from live research on DATE / inferred from known market patterns / provided by user]"
- When making strategic hypotheses about pricing rationale, prefix with "Strategic hypothesis — not verified"
- If confidence is low, state what additional data would improve the analysis

## Example Usage

### Scenario: AI Writing Assistant Competitor Research

**Competitors Identified**:
- Jasper AI (premium)
- Copy.ai (mid-market)
- Writesonic (budget-to-mid)
- ChatGPT Plus (adjacent/general AI)
- Wordtune (budget)

**Extracted Data**:
- Jasper: $49/mo Pro, $125/mo Business, annual discount ~20%
- Copy.ai: Free tier (2,000 words), $49/mo Unlimited, annual discount ~17%
- Writesonic: Free tier (10,000 words), $16/mo Individual, $199/mo Enterprise
- ChatGPT Plus: $20/mo flat, no tiers
- Wordtune: Free tier (10 rewrites/day), $9.99/mo Premium

**Market Patterns**:
- Price range: $0–$200+/mo
- Common tier count: 2–3
- Free tiers common in this space
- Annual discounts: 15–25%
- Usage-based limits common (word counts, rewrite limits)

**Confidence**: High (data from live research)
