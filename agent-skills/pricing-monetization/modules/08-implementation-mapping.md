# Module H: Implementation Mapping Skill

## Purpose
Convert approved monetization strategy into implementation-ready artifacts the app agent can build directly. Generate feature gating maps, entitlement matrices, paywall screen requirements, subscription UX flows, upgrade prompt logic, discount rules, trial state rules, and analytics event suggestions.

> ⚠️ **This module does NOT configure payment processors.** It generates the structural, UX, and logic artifacts needed for implementation. Payment setup is handled by Module I (Billing Handoff).

## When to Invoke
**Only after Phase 5 (User Approval Gate)** has been completed. This module is the bridge between strategy and implementation.

## Required Inputs
- Approved monetization plan (from Phase 5)
- Tier design (from Module D)
- Paywall strategy (from Module E)
- App type and technical context (from Module A)

## Optional Inputs
- Existing app structure or codebase
- Preferred tech stack for implementation
- Localization requirements

## Artifact Generation

### 1. Feature Gating Map

Maps each feature to the tier(s) that have access:

```
FEATURE GATING MAP
==================

Feature Name          | Free | Pro | Business | Enterprise
---------------------|------|-----|----------|------------
Core Writing          | ✅   | ✅  | ✅       | ✅
Template Access       | 5    | All | All      | All + Custom
History/Saved         | ❌   | ✅  | ✅       | ✅
Export Formats        | 1    | All | All      | All + API
Team Workspace        | ❌   | ❌  | ✅       | ✅
Analytics Dashboard   | ❌   | ❌  | ✅       | ✅
Admin Controls        | ❌   | ❌  | Basic    | Full
API Access            | ❌   | ❌  | ❌       | ✅
Priority AI Models    | ❌   | ❌  | ✅       | ✅
Custom Branding       | ❌   | ❌  | ❌       | ✅
Dedicated Support     | ❌   | ❌  | ❌       | ✅
```

### 2. Tier Entitlement Matrix

Structured JSON for programmatic entitlement checking:

```json
{
  "entitlements": {
    "free": {
      "features": ["core_writing", "templates:5"],
      "limits": {"words_per_month": 2000, "history": false, "export": "text_only", "team_seats": 1},
      "support": "community"
    },
    "pro": {
      "features": ["core_writing", "templates:all", "history", "export:all", "tone_control", "priority_models"],
      "limits": {"words_per_month": 50000, "history": true, "export": "all", "team_seats": 1},
      "support": "email"
    },
    "business": {
      "features": ["core_writing", "templates:all", "history", "export:all", "tone_control", "priority_models", "team_workspace", "analytics", "api_access"],
      "limits": {"words_per_month": 200000, "history": true, "export": "all", "team_seats": 5},
      "support": "priority_email_chat"
    },
    "enterprise": {
      "features": ["core_writing", "templates:all", "history", "export:all", "tone_control", "priority_models", "team_workspace", "analytics", "api_access", "admin_controls", "custom_branding", "dedicated_support"],
      "limits": {"words_per_month": "unlimited", "history": true, "export": "all", "team_seats": "unlimited"},
      "support": "dedicated_24_7"
    }
  }
}
```

### 3. Paywall Screen Requirements

```
PAYWALL SCREEN REQUIREMENTS
===========================

Screen 1: Pricing Page (Before Signup)
- Display all tiers side-by-side
- Highlight recommended tier ("Most Popular")
- Show monthly/annual toggle
- Show annual savings badge
- Include trust signals (logos, testimonials, guarantee)
- CTA: "Start Free Trial" or "Get Started"
- Link to full feature comparison

Screen 2: In-App Paywall (After Value Demonstration)
- Contextual headline: "You've written X words this week. Go unlimited."
- Show current tier vs. next tier comparison
- Highlight what user is missing
- CTA: "Upgrade to Pro"
- Secondary CTA: "Maybe later" (soft dismiss)

Screen 3: Usage Limit Gate (At Cap)
- Clear message: "You've used X of Y words this month."
- Progress bar showing usage
- CTA: "Upgrade for more" + "See plans"
- Alternative: "Watch a short ad for 500 bonus words" (optional)

Screen 4: Trial Expiration
- Warning: "Your trial ends in X days."
- Show what user will lose
- CTA: "Subscribe now to keep access"
- Secondary: "Download my work" (graceful exit)

Screen 5: Feature Gate (Premium Feature Request)
- Inline prompt: "This feature requires [Tier Name]."
- Show tier benefits briefly
- CTA: "Unlock with [Tier Name]"
- Dismissible: "Not now"
```

### 4. Subscription Choice UX

```
SUBSCRIPTION CHOICE FLOW
========================

1. User clicks "Upgrade" or "See Plans"
2. Navigate to pricing comparison screen
3. Show 2-3 tiers with clear differentiation
4. Highlight recommended tier
5. Monthly/annual toggle (annual pre-selected with savings badge)
6. Click tier → Review screen
7. Review screen shows:
   - Selected tier name
   - Price (monthly or annual)
   - What's included
   - Billing terms
   - Cancellation policy
   - CTA: "Confirm Subscription"
8. On confirmation → Process via billing system (Module I)
9. Show success screen with onboarding to new features
```

### 5. Upgrade Prompt Logic

```
UPGRADE PROMPT LOGIC
====================

Trigger: Usage at 75% of limit
Condition: user.tier === "free" AND user.usage >= user.limit * 0.75
Action: Show soft nudge banner
Dismissal: User can dismiss; prompt again in 3 days

Trigger: Usage at 100% of limit
Condition: user.tier === "free" AND user.usage >= user.limit
Action: Show hard gate with upgrade CTA
Dismissal: User cannot dismiss until they upgrade or wait for reset

Trigger: Premium feature access attempt
Condition: user.tier does not include feature
Action: Show feature gate with upgrade CTA
Dismissal: User can dismiss; prompt again on next attempt

Trigger: Trial end approaching (3 days)
Condition: user.trial_ends_in === 3
Action: Show trial expiration warning
Dismissal: User can dismiss; prompt again at 1 day

Trigger: Post-value milestone
Condition: user.completed_tasks >= 10 AND user.tier === "free"
Action: Show celebration upsell
Dismissal: User can dismiss; prompt again at next milestone

Trigger: Inactivity (14 days)
Condition: user.last_active >= 14 days ago AND user.tier === "free"
Action: Show re-engagement offer
Dismissal: User can dismiss; no further prompts for 30 days
```

### 6. Discount Eligibility Rules

```
DISCOUNT ELIGIBILITY RULES
==========================

Annual Discount:
- Available to: All tiers
- Discount: 14-20% off monthly price
- Conditions: Upfront annual payment
- Auto-renewal: Yes (with 30-day cancellation notice)

Introductory Offer:
- Available to: New users only
- Discount: 50% off first month (or first 3 months)
- Conditions: First-time subscriber
- Auto-renewal: Converts to standard price after intro period

Win-Back Offer:
- Available to: Cancelled subscribers (within 90 days)
- Discount: 30% off for 3 months
- Conditions: Was previously a paying subscriber
- Auto-renewal: Converts to standard price after offer period

Referral Discount:
- Available to: All users (referrer + referred)
- Discount: 1 month free for each
- Conditions: Referred user must subscribe
- Auto-renewal: Standard pricing after free month

Loyalty Discount:
- Available to: Users subscribed for 12+ months
- Discount: 10% ongoing
- Conditions: Continuous subscription, no gaps
- Auto-renewal: Ongoing while subscribed
```

### 7. Trial State Rules

```
TRIAL STATE RULES
=================

Trial Start:
- Trigger: User signs up for trial
- Access: Full Pro features (or selected tier)
- Duration: 14 days (configurable)
- Credit Card: Not required for signup
- Notifications: Day 1 welcome, Day 7 reminder, Day 13 final reminder

Trial During:
- Feature access: Same as paid tier
- Usage limits: Same as paid tier (no artificial caps)
- Upgrade prompt: Soft nudge at Day 7 ("Enjoying Pro?")
- Data retention: All trial data saved regardless of outcome

Trial End (User subscribes):
- Transition: Seamless conversion to paid
- Billing: Starts immediately at chosen tier
- Data: All trial data preserved
- Notification: Welcome to paid confirmation

Trial End (User does not subscribe):
- Transition: Downgrade to Free tier
- Access: Limited to Free tier features and limits
- Data: All data preserved (no deletion)
- Notification: "Trial ended. You're on Free. Upgrade anytime."
- Win-back: Offer introductory discount after 7 days

Trial End (User cancels trial early):
- Transition: Immediate downgrade to Free tier
- Access: Limited to Free tier features and limits
- Data: All data preserved
- Notification: "Trial cancelled. Your data is safe."
```

### 8. Account Status Messaging

```
ACCOUNT STATUS MESSAGES
=======================

Status: Free
Message: "You're on the Free plan. Upgrade to Pro for unlimited writing."
CTA: "Upgrade to Pro"

Status: Trial Active
Message: "You have X days left in your Pro trial. Enjoy all features!"
CTA: "View trial benefits"

Status: Trial Expiring Soon
Message: "Your Pro trial ends in X days. Subscribe now to keep your benefits."
CTA: "Subscribe to Pro"

Status: Trial Expired
Message: "Your trial has ended. You're on the Free plan. Upgrade to Pro to unlock unlimited writing."
CTA: "Upgrade to Pro"

Status: Paid (Monthly)
Message: "You're subscribed to Pro. Next billing date: [date]."
CTA: "Manage subscription"

Status: Paid (Annual)
Message: "You're subscribed to Pro (Annual). You save 14%! Next billing date: [date]."
CTA: "Manage subscription"

Status: Downgraded
Message: "You're on the Free plan. You can upgrade to Pro anytime."
CTA: "Upgrade to Pro"

Status: Cancelled (Grace Period)
Message: "Your subscription ends on [date]. You have access until then."
CTA: "Reactivate subscription"

Status: Cancelled (Active)
Message: "Your subscription has ended. You're on the Free plan."
CTA: "Subscribe again"
```

### 9. Analytics Event Suggestions

```
ANALYTICS EVENTS FOR PRICING FUNNEL
====================================

Event: pricing_page_viewed
Properties: { source: "nav | inline_prompt | email", user_tier: "string" }

Event: tier_selected
Properties: { tier: "string", billing: "monthly | annual" }

Event: trial_started
Properties: { tier: "string", referral_source: "string", cc_provided: "boolean" }

Event: trial_usage_milestone
Properties: { milestone: "string", user_tier: "string" }

Event: upgrade_prompt_shown
Properties: { trigger: "string", prompt_type: "string" }

Event: upgrade_prompt_dismissed
Properties: { trigger: "string", user_tier: "string" }

Event: upgrade_clicked
Properties: { tier_from: "string", tier_to: "string", prompt_source: "string" }

Event: subscription_created
Properties: { tier: "string", billing: "monthly | annual", price: "number", trial_converted: "boolean" }

Event: subscription_cancelled
Properties: { tier: "string", reason: "string | null", days_subscribed: "number", save_offer_accepted: "boolean" }

Event: save_offer_shown
Properties: { offer_type: "string", user_tier: "string" }

Event: downgrade_completed
Properties: { tier_from: "string", tier_to: "string", reason: "string | null" }
```

## Output Schema

```json
{
  "implementation_map": {
    "feature_gating_map": "2D array of feature x tier access",
    "entitlement_matrix": "JSON object of tier → features/limits/support",
    "paywall_screens": [
      {
        "screen_name": "string",
        "type": "pricing_page | in_app | usage_gate | trial_expiry | feature_gate",
        "requirements": ["string"],
        "copy_framework": {
          "headline": "string",
          "body": "string",
          "cta": "string",
          "dismissal": "string"
        }
      }
    ],
    "subscription_choice_ux": "flow description",
    "upgrade_prompt_logic": [
      {
        "trigger": "string",
        "condition": "string",
        "action": "string",
        "dismissal_policy": "string"
      }
    ],
    "discount_eligibility_rules": ["string"],
    "trial_state_rules": {
      "start": "string",
      "during": "string",
      "end_subscribe": "string",
      "end_no_subscribe": "string",
      "cancel_early": "string"
    },
    "account_status_messages": [
      {
        "status": "string",
        "message": "string",
        "cta": "string"
      }
    ],
    "analytics_events": [
      {
        "event_name": "string",
        "properties": "object"
      }
    ]
  }
}
```

## Dependencies / Related Skills
- Module I: Billing/Processor Handoff (consumes implementation map for billing setup)
- Module J: Skill Bank Connector (may invoke analytics, onboarding, or copywriting skills)

## Failure / Fallback Behavior
| Scenario | Fallback |
|----------|----------|
| Tier design is not yet approved | Block implementation; return to Phase 5 |
| Paywall strategy is vague | Generate a recommended paywall structure and flag for review |
| No analytics infrastructure | Recommend basic event tracking; prioritize later |
| Localization needed but not specified | Generate English-only; note localization as future step |

## Example Usage

After the user approves the pricing plan, the agent generates:
1. Feature gating map (which features each tier gets)
2. Entitlement matrix (JSON for programmatic checking)
3. Paywall screen requirements (5 screens with copy frameworks)
4. Subscription choice UX (5-step flow)
5. Upgrade prompt logic (6 trigger-based prompts)
6. Discount eligibility rules (5 discount types)
7. Trial state rules (start/during/end scenarios)
8. Account status messaging (9 status states)
9. Analytics events (13 events with properties)
