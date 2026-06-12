# Module A: Monetization Intake Skill

## Purpose
Ask the minimum critical questions needed to frame pricing strategy. Determine whether the user wants guided setup or a full recommendation (fast-path).

## When to Invoke
**Always invoke first.** This is the entry point for the entire skill pack.

## Required Inputs
None. The agent initiates the intake conversation.

## Optional Inputs
- App name
- App description (if already known)
- Known competitors (if user mentions them upfront)

## Questions to Ask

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

## Decision Logic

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

## Output Schema

```json
{
  "intake_summary": {
    "app_name": "string or null",
    "app_type": "string (e.g., SaaS, AI tool, marketplace, utility)",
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

## Dependencies / Related Skills

- Module B: Competitor Pricing Research (if research requested)
- Module J: Skill Bank Connector (for additional context skills)

## Failure / Fallback Behavior

- If user is unresponsive: Offer fast-path with defaults
- If user gives vague answers: Make best-effort assumptions and label them
- If app type is unclear: Ask one clarifying question about the app's primary function
- If user says "I don't know": Recommend based on the most common pattern for similar apps

## Example Usage

### Example 1: Full Intake

**Agent**: "What kind of monetization are you aiming for: one-time payment, subscription, usage-based, freemium, hybrid, or would you like me to recommend the best fit?"

**User**: "I want a subscription model."

**Agent**: "Got it. Do you have a target price range, or should I propose one from market research?"

**User**: "I'm thinking around $10–15/month."

**Agent**: "Who is your target customer, and what does your app do?"

**User**: "It's an AI writing assistant for freelance writers."

**Agent**: "How many tiers would you like, or should I recommend a structure?"

**User**: "Recommend."

**Agent**: "Should I research competitors in the AI writing assistant space and propose a full plan for your review?"

**User**: "Yes."

→ Proceed to Phase 2 (Research)

### Example 2: Fast-Path

**Agent**: "I can propose a full recommended monetization structure now — want me to do that? You can adjust it after review."

**User**: "Sure, do the fast-path."

→ Agent generates intake summary with explicit assumptions → Proceed to Phase 4
