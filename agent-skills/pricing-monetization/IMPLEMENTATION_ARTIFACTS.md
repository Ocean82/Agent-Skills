# IMPLEMENTATION_ARTIFACTS.md

## Module H: Implementation Mapping — Complete Artifact Reference

This document provides the complete specifications for all implementation-ready artifacts generated after Phase 5 (User Approval Gate). These artifacts are designed so that an app-building agent can directly build the pricing, paywall, and monetization features.

---

## ARTIFACT 1: Feature Gating Map

### Purpose
Maps every feature in the app to the tier(s) that have access. This is the single source of truth for access control.

### Format
```
FEATURE GATING MAP
===================

Feature              | Free | Pro | Business | Enterprise
---------------------|------|-----|----------|-----------
[Feature 1]          | ✅   | ✅  | ✅       | ✅
[Feature 2]          | ❌   | ✅  | ✅       | ✅
[Feature 3]          | ❌   | ❌  | ✅       | ✅
[Feature 4]          | ❌   | ❌  | ❌       | ✅
[Limited Feature]    | 5    | All | All      | All + Custom
[Usage Metric]       | 1K   | 50K | 200K     | Unlimited
```

### JSON Representation (for programmatic use)
```json
{
  "feature_gating": {
    "core_writing": { "free": true, "pro": true, "business": true, "enterprise": true },
    "templates": { "free": 5, "pro": "all", "business": "all", "enterprise": "all+custom" },
    "history": { "free": false, "pro": true, "business": true, "enterprise": true },
    "export_formats": { "free": "text_only", "pro": "all", "business": "all", "enterprise": "all+api" },
    "team_workspace": { "free": false, "pro": false, "business": true, "enterprise": true },
    "analytics_dashboard": { "free": false, "pro": false, "business": true, "enterprise": true },
    "admin_controls": { "free": false, "pro": false, "business": "basic", "enterprise": "full" },
    "api_access": { "free": false, "pro": false, "business": false, "enterprise": true },
    "priority_processing": { "free": false, "pro": false, "business": true, "enterprise": true },
    "custom_branding": { "free": false, "pro": false, "business": false, "enterprise": true },
    "dedicated_support": { "free": false, "pro": false, "business": false, "enterprise": true }
  }
}
```

### Usage in App Code
```javascript
function hasAccess(user, feature) {
  const tier = user.tier; // 'free', 'pro', 'business', 'enterprise'
  const featureMap = FEATURE_GATING_MAP[feature];
  if (!featureMap) return false;
  
  const access = featureMap[tier];
  if (access === true || access === 'all') return true;
  if (access === false || access === undefined) return false;
  
  // Handle numeric limits
  if (typeof access === 'number') {
    // Check if user has remaining quota
    return getUserQuota(user, feature) < access;
  }
  
  return false;
}
```

---

## ARTIFACT 2: Tier Entitlement Matrix

### Purpose
Structured JSON defining all entitlements per tier. Used for billing system sync, app logic, and UI rendering.

### Full JSON Schema
```json
{
  "entitlements": {
    "free": {
      "tier_id": "free",
      "tier_name": "Free",
      "features": [
        { "id": "core_writing", "name": "Core Writing", "enabled": true },
        { "id": "templates", "name": "Templates", "enabled": true, "limit": 5 },
        { "id": "basic_export", "name": "Export to Text", "enabled": true },
        { "id": "community_support", "name": "Community Support", "enabled": true }
      ],
      "limits": {
        "words_per_month": 2000,
        "generations_per_day": 10,
        "history_days": 0,
        "export_formats": ["text"],
        "team_seats": 1,
        "api_calls_per_month": 0
      },
      "support": "community",
      "billing": "none"
    },
    "pro": {
      "tier_id": "pro",
      "tier_name": "Pro",
      "price": { "monthly": 1400, "annual": 12000, "currency": "USD" },
      "features": [
        { "id": "core_writing", "name": "Core Writing", "enabled": true },
        { "id": "templates", "name": "All Templates", "enabled": true, "limit": "unlimited" },
        { "id": "history", "name": "Work History", "enabled": true },
        { "id": "export_all", "name": "All Export Formats", "enabled": true },
        { "id": "tone_control", "name": "Tone Control", "enabled": true },
        { "id": "priority_models", "name": "Priority AI Models", "enabled": true },
        { "id": "email_support", "name": "Email Support", "enabled": true }
      ],
      "limits": {
        "words_per_month": 50000,
        "generations_per_day": 100,
        "history_days": 90,
        "export_formats": ["text", "pdf", "docx", "markdown"],
        "team_seats": 1,
        "api_calls_per_month": 0
      },
      "support": "email",
      "billing": "stripe_product_pro"
    },
    "business": {
      "tier_id": "business",
      "tier_name": "Business",
      "price": { "monthly": 2900, "annual": 27600, "currency": "USD" },
      "features": [
        { "id": "everything_in_pro", "name": "Everything in Pro", "enabled": true },
        { "id": "team_workspace", "name": "Team Workspace", "enabled": true },
        { "id": "analytics", "name": "Analytics Dashboard", "enabled": true },
        { "id": "api_access", "name": "API Access", "enabled": true },
        { "id": "admin_controls", "name": "Basic Admin Controls", "enabled": true },
        { "id": "priority_support", "name": "Priority Support", "enabled": true }
      ],
      "limits": {
        "words_per_month": 200000,
        "generations_per_day": "unlimited",
        "history_days": 365,
        "export_formats": ["text", "pdf", "docx", "markdown", "html", "api"],
        "team_seats": 5,
        "api_calls_per_month": 10000
      },
      "support": "priority_email_chat",
      "billing": "stripe_product_business"
    },
    "enterprise": {
      "tier_id": "enterprise",
      "tier_name": "Enterprise",
      "price": { "custom": true, "contact_sales": true },
      "features": [
        { "id": "everything_in_business", "name": "Everything in Business", "enabled": true },
        { "id": "custom_integrations", "name": "Custom Integrations", "enabled": true },
        { "id": "sla", "name": "SLA Guarantees", "enabled": true },
        { "id": "sso", "name": "SSO / SAML", "enabled": true },
        { "id": "custom_branding", "name": "Custom Branding", "enabled": true },
        { "id": "dedicated_support", "name": "Dedicated Account Manager", "enabled": true },
        { "id": "custom_models", "name": "Custom AI Models", "enabled": true }
      ],
      "limits": {
        "words_per_month": "unlimited",
        "generations_per_day": "unlimited",
        "history_days": "unlimited",
        "export_formats": "all",
        "team_seats": "unlimited",
        "api_calls_per_month": "unlimited"
      },
      "support": "dedicated_24_7",
      "billing": "stripe_product_enterprise"
    }
  }
}
```

### How to Use in App Code
```javascript
// Check if user has access to a feature
function hasFeature(user, featureId) {
  const entitlements = ENTITLEMENT_MATRIX[user.tier];
  return entitlements.features.some(f => f.id === featureId && f.enabled);
}

// Check user's remaining quota
function getRemainingQuota(user, metric) {
  const limits = ENTITLEMENT_MATRIX[user.tier].limits;
  const limit = limits[metric];
  if (limit === 'unlimited') return Infinity;
  return limit - getUserUsage(user, metric);
}
```

---

## ARTIFACT 3: Paywall Screen Requirements

### Purpose
Detailed specifications for each paywall screen the app needs to build.

### Screen 1: Pricing Page (Before Signup)
```json
{
  "screen": "pricing_page",
  "type": "static",
  "visible_before_signup": true,
  "layout": "side-by-side comparison",
  "elements": [
    { "type": "headline", "text": "Choose the plan that fits your workflow" },
    { "type": "toggle", "options": ["Monthly", "Annual"], "default": "Annual" },
    { "type": "tier_cards", "count": 3, "highlight": "middle" },
    { "type": "feature_comparison_table" },
    { "type": "trust_signals", "items": ["30-day money-back guarantee", "Cancel anytime", "No hidden fees"] },
    { "type": "faq_section" },
    { "type": "footer_cta", "text": "Start your free trial" }
  ],
  "mobile_adaptation": "stacked cards",
  "analytics_events": ["pricing_page_viewed", "tier_selected"]
}
```

### Screen 2: In-App Paywall (After Value Demonstration)
```json
{
  "screen": "in_app_paywall",
  "type": "contextual",
  "trigger": "after_first_meaningful_action",
  "layout": "modal or inline banner",
  "elements": [
    { "type": "headline", "text": "You've written 500 words in 30 seconds. Imagine doing this all day." },
    { "type": "subheadline", "text": "Upgrade to Pro for unlimited AI writing, all templates, and full history." },
    { "type": "feature_highlights", "count": 3 },
    { "type": "price_display", "format": "$14/mo or $120/yr (save 14%)" },
    { "type": "cta", "text": "Start 7-Day Free Trial", "action": "begin_trial" },
    { "type": "secondary_cta", "text": "Maybe later", "action": "dismiss" }
  ],
  "dismissal": "user_can_dismiss",
  "dismiss_cooldown_days": 3,
  "analytics_events": ["in_app_paywall_shown", "in_app_paywall_dismissed", "trial_started"]
}
```

### Screen 3: Usage Limit Gate
```json
{
  "screen": "usage_limit_gate",
  "type": "blocking",
  "trigger": "user_reaches_free_limit",
  "layout": "full-screen modal",
  "elements": [
    { "type": "headline", "text": "You've used 2,000 of 2,000 words this month" },
    { "type": "progress_bar", "value": 100, "label": "Monthly usage" },
    { "type": "upgrade_cta", "text": "Upgrade to Pro for 50,000 words/month", "action": "show_pricing" },
    { "type": "secondary_cta", "text": "See all plans", "action": "show_pricing_page" }
  ],
  "dismissal": "user_cannot_dismiss",
  "analytics_events": ["usage_limit_reached", "upgrade_cta_clicked"]
}
```

### Screen 4: Trial Expiration Warning
```json
{
  "screen": "trial_expiry",
  "type": "warning",
  "trigger": "3_days_before_trial_ends",
  "layout": "in-app banner",
  "elements": [
    { "type": "headline", "text": "Your Pro trial ends in 3 days" },
    { "type": "loss_warning", "text": "You'll lose access to unlimited writing, all templates, and your work history." },
    { "type": "subscribe_cta", "text": "Subscribe to Pro — $14/mo", "action": "show_pricing" },
    { "type": "secondary_cta", "text": "Download my work", "action": "export_data" }
  ],
  "dismissal": "user_can_dismiss",
  "follow_up": "reminder_at_1_day",
  "analytics_events": ["trial_expiry_warning_shown", "trial_expiry_cta_clicked"]
}
```

### Screen 5: Feature Gate (Premium Feature Request)
```json
{
  "screen": "feature_gate",
  "type": "inline",
  "trigger": "user_attempts_premium_feature",
  "layout": "inline prompt within feature area",
  "elements": [
    { "type": "headline", "text": "This feature requires Pro" },
    { "type": "benefit", "text": "Unlock tone control, priority models, and all templates." },
    { "type": "cta", "text": "Upgrade to Pro", "action": "show_pricing" },
    { "type": "dismiss", "text": "Not now", "action": "dismiss" }
  ],
  "dismissal": "user_can_dismiss",
  "dismiss_cooldown_actions": 5,
  "analytics_events": ["feature_gate_shown", "feature_gate_dismissed"]
}
```

---

## ARTIFACT 4: Subscription Choice UX Flow

### Purpose
Step-by-step flow for how users navigate the subscription purchase process.

### Flow Diagram
```
[User clicks "Upgrade" or "See Plans"]
         │
         ▼
[Plan Comparison Screen]
  ├─ Shows 2-3 tiers side-by-side
  ├─ Highlights recommended tier
  ├─ Monthly/Annual toggle (annual pre-selected)
  ├─ "Most Popular" badge on recommended tier
  └─ "Start Free Trial" CTA
         │
         ▼
[Review Screen]
  ├─ Selected tier name and price
  ├─ What's included (bullet list)
  ├─ Billing terms (monthly/annual)
  ├─ Cancellation policy
  ├─ "Confirm Subscription" CTA
  └─ "Go back" link
         │
         ▼
[Payment Processing]
  ├─ Handled by billing system (Module I)
  ├─ If trial: no payment method needed (or needed, depends on plan)
  └─ If paid: payment method collected
         │
         ▼
[Success Screen]
  ├─ "Welcome to [Tier Name]!"
  ├─ Onboarding to new features
  ├─ "What's now available to you" tour
  └─ CTA to explore new features
         │
         ▼
[User enters paid state]
```

### Error States
```
IF payment fails:
  → Show error message: "Something went wrong. Please try again."
  → Offer alternative payment method
  → Don't lose user's place in flow

IF user abandons mid-flow:
  → Save their selection
  → Show reminder on next visit: "You were looking at [Tier Name]"
  → Don't be aggressive about it

IF user has existing subscription:
  → Show current subscription status
  → Offer upgrade/downgrade options
  → Don't show pricing as if they're a new user
```

---

## ARTIFACT 5: Upgrade Prompt Logic

### Purpose
Conditional logic for when and how to prompt users to upgrade.

### Prompt Rules Engine
```json
{
  "upgrade_prompts": [
    {
      "id": "usage_75_pct",
      "trigger": "usage_percentage",
      "condition": "user.usage >= user.limit * 0.75",
      "tier_target": ["free"],
      "prompt_type": "soft_nudge",
      "frequency": "once_per_billing_cycle",
      "cooldown_days": 3,
      "message": {
        "headline": "You're using 75% of your monthly words",
        "body": "Upgrade to Pro for 50,000 words and never worry about limits.",
        "cta": "Upgrade to Pro",
        "dismiss": "Maybe later"
      }
    },
    {
      "id": "usage_100_pct",
      "trigger": "usage_percentage",
      "condition": "user.usage >= user.limit",
      "tier_target": ["free"],
      "prompt_type": "hard_gate",
      "frequency": "always",
      "cooldown_days": 0,
      "message": {
        "headline": "You've reached your monthly limit",
        "body": "Upgrade to Pro for unlimited writing and 50+ templates.",
        "cta": "Upgrade Now",
        "dismiss": "See all plans"
      }
    },
    {
      "id": "premium_feature_attempt",
      "trigger": "feature_access",
      "condition": "!user.features.includes(requested_feature)",
      "tier_target": ["free", "pro"],
      "prompt_type": "feature_gate",
      "frequency": "on_each_attempt",
      "cooldown_actions": 5,
      "message": {
        "headline": "This feature requires [Tier Name]",
        "body": "Unlock [feature] and [other_benefits] with [Tier Name].",
        "cta": "Upgrade to [Tier Name]",
        "dismiss": "Not now"
      }
    },
    {
      "id": "trial_expiring_3d",
      "trigger": "trial_expiry",
      "condition": "user.trial_days_remaining <= 3",
      "tier_target": ["trial"],
      "prompt_type": "warning",
      "frequency": "daily_until_expiry",
      "cooldown_days": 0,
      "message": {
        "headline": "Your trial ends in [X] days",
        "body": "Subscribe now to keep your Pro features and work history.",
        "cta": "Subscribe to Pro",
        "dismiss": "Remind me tomorrow"
      }
    },
    {
      "id": "post_value_milestone",
      "trigger": "milestone",
      "condition": "user.completed_tasks >= 10",
      "tier_target": ["free"],
      "prompt_type": "celebration",
      "frequency": "once",
      "cooldown_days": 30,
      "message": {
        "headline": "You've completed [X] tasks! 🎉",
        "body": "Unlock even more powerful features with Pro.",
        "cta": "Explore Pro Features",
        "dismiss": "Thanks!"
      }
    },
    {
      "id": "inactivity_14d",
      "trigger": "inactivity",
      "condition": "user.last_active >= 14 days ago",
      "tier_target": ["free"],
      "prompt_type": "re_engagement",
      "frequency": "once",
      "cooldown_days": 30,
      "message": {
        "headline": "We miss you!",
        "body": "Come back and try our new features.",
        "cta": "Come back",
        "dismiss": "Not interested"
      }
    }
  ]
}
```

### Implementation Pseudocode
```javascript
function evaluatePrompts(user, context) {
  const prompts = UPGRADE_PROMPT_RULES;
  const triggered = [];
  
  for (const prompt of prompts) {
    if (!prompt.tier_target.includes(user.tier)) continue;
    if (isOnCooldown(prompt, user)) continue;
    if (!evaluateCondition(prompt.condition, user, context)) continue;
    
    triggered.push(prompt);
    recordPromptShown(prompt.id, user.id);
  }
  
  // Sort by priority (hard gate > warning > celebration > nudge)
  return triggered.sort((a, b) => priorityRank(a) - priorityRank(b));
}

function isOnCooldown(prompt, user) {
  const lastShown = user.prompt_history[prompt.id];
  if (!lastShown) return false;
  
  if (prompt.cooldown_days > 0) {
    const daysSince = daysBetween(lastShown, today);
    return daysSince < prompt.cooldown_days;
  }
  
  if (prompt.cooldown_actions > 0) {
    const actionsSince = user.action_count_since[prompt.id] || 0;
    return actionsSince < prompt.cooldown_actions;
  }
  
  return false;
}
```

---

## ARTIFACT 6: Discount Eligibility Rules

### Purpose
Rules determining who qualifies for what discounts and offers.

### Discount Rules Engine
```json
{
  "discounts": [
    {
      "id": "annual_discount",
      "name": "Annual Billing Discount",
      "type": "billing_commitment",
      "eligibility": "all_users",
      "discount_type": "percentage",
      "discount_value": 14,
      "conditions": {
        "billing_cycle": "annual",
        "min_commitment_months": 12
      },
      "auto_apply": true,
      "display": "Save 14% with annual billing"
    },
    {
      "id": "introductory_offer",
      "name": "New User Introductory Offer",
      "type": "acquisition",
      "eligibility": "new_users_only",
      "discount_type": "percentage",
      "discount_value": 50,
      "conditions": {
        "user_age_days": "<= 7",
        "previous_subscriber": false,
        "duration_months": 1
      },
      "auto_apply": false,
      "requires_code": false,
      "display": "50% off your first month"
    },
    {
      "id": "winback_offer",
      "name": "Win-Back Discount",
      "type": "retention",
      "eligibility": "cancelled_subscribers",
      "discount_type": "percentage",
      "discount_value": 30,
      "conditions": {
        "days_since_cancellation": "<= 90",
        "previous_subscriber": true,
        "duration_months": 3
      },
      "auto_apply": false,
      "requires_code": true,
      "code": "WELCOMEBACK30",
      "display": "Come back with 30% off for 3 months"
    },
    {
      "id": "referral_discount",
      "name": "Referral Reward",
      "type": "growth",
      "eligibility": "all_users",
      "discount_type": "fixed_duration_free",
      "discount_value": 1,
      "conditions": {
        "referrer_must_be_active": true,
        "referee_must_subscribe": true,
        "duration_months": 1
      },
      "auto_apply": true,
      "requires_code": false,
      "display": "Get 1 month free for each referral"
    },
    {
      "id": "loyalty_discount",
      "name": "Loyalty Discount",
      "type": "retention",
      "eligibility": "long_term_subscribers",
      "discount_type": "percentage",
      "discount_value": 10,
      "conditions": {
        "continuous_months": ">= 12",
        "no_cancellation_history": true
      },
      "auto_apply": true,
      "display": "10% loyalty discount applied automatically"
    }
  ]
}
```

---

## ARTIFACT 7: Account Status Messaging

### Purpose
Standardized messages for every possible account state.

```json
{
  "account_messages": {
    "free": {
      "status_bar": "You're on the Free plan. Upgrade to Pro for unlimited writing.",
      "cta_text": "Upgrade to Pro",
      "cta_action": "show_pricing",
      "secondary_cta": null,
      "tone": "informative"
    },
    "trial_active": {
      "status_bar": "You have {days_remaining} days left in your Pro trial. Enjoy all features!",
      "cta_text": "View trial benefits",
      "cta_action": "show_trial_benefits",
      "secondary_cta": "Subscribe now",
      "tone": "encouraging"
    },
    "trial_expiring_soon": {
      "status_bar": "Your Pro trial ends in {days_remaining} days. Subscribe now to keep your benefits.",
      "cta_text": "Subscribe to Pro",
      "cta_action": "show_pricing",
      "secondary_cta": null,
      "tone": "urgent_but_friendly"
    },
    "trial_expired": {
      "status_bar": "Your trial has ended. You're on the Free plan. Upgrade to Pro to unlock unlimited writing.",
      "cta_text": "Upgrade to Pro",
      "cta_action": "show_pricing",
      "secondary_cta": "See what you're missing",
      "tone": "informative"
    },
    "paid_monthly": {
      "status_bar": "You're subscribed to {tier_name}. Next billing date: {billing_date}.",
      "cta_text": "Manage subscription",
      "cta_action": "show_subscription_management",
      "secondary_cta": null,
      "tone": "confirming"
    },
    "paid_annual": {
      "status_bar": "You're subscribed to {tier_name} (Annual). You save {discount_pct}%! Next billing date: {billing_date}.",
      "cta_text": "Manage subscription",
      "cta_action": "show_subscription_management",
      "secondary_cta": null,
      "tone": "confirming"
    },
    "downgraded": {
      "status_bar": "You're on the {new_tier} plan. You can upgrade back anytime.",
      "cta_text": "Upgrade to {previous_tier}",
      "cta_action": "show_pricing",
      "secondary_cta": null,
      "tone": "welcoming"
    },
    "cancelled_grace_period": {
      "status_bar": "Your subscription ends on {end_date}. You have access until then.",
      "cta_text": "Reactivate subscription",
      "cta_action": "reactivate",
      "secondary_cta": "Change my mind",
      "tone": "understanding"
    },
    "cancelled_active": {
      "status_bar": "Your subscription has ended. You're on the Free plan.",
      "cta_text": "Subscribe again",
      "cta_action": "show_pricing",
      "secondary_cta": null,
      "tone": "neutral"
    }
  }
}
```

---

## ARTIFACT 8: Analytics Event Schema

### Purpose
Complete event taxonomy for measuring pricing funnel performance.

```json
{
  "analytics_events": {
    "pricing_page_viewed": {
      "description": "User viewed the pricing page",
      "properties": {
        "source": "nav | inline_prompt | email | direct",
        "user_tier": "free | pro | business | enterprise | trial",
        "user_id": "string"
      },
      "when_to_fire": "On page load"
    },
    "tier_selected": {
      "description": "User clicked on a specific tier",
      "properties": {
        "tier": "free | pro | business | enterprise",
        "billing_cycle": "monthly | annual",
        "user_id": "string"
      },
      "when_to_fire": "On tier card click"
    },
    "trial_started": {
      "description": "User started a free trial",
      "properties": {
        "tier": "string",
        "referral_source": "string",
        "cc_provided": "boolean",
        "user_id": "string"
      },
      "when_to_fire": "On trial activation"
    },
    "trial_usage_milestone": {
      "description": "User hit a usage milestone during trial",
      "properties": {
        "milestone": "1st_use | 5th_use | 10th_use | 50pct_limit | 75pct_limit | 100pct_limit",
        "user_tier": "string",
        "user_id": "string"
      },
      "when_to_fire": "On milestone reached"
    },
    "upgrade_prompt_shown": {
      "description": "An upgrade prompt was displayed to the user",
      "properties": {
        "trigger": "usage_limit | feature_gate | trial_end | post_value | milestone",
        "prompt_type": "soft | hard | celebration",
        "user_tier": "string",
        "user_id": "string"
      },
      "when_to_fire": "On prompt render"
    },
    "upgrade_prompt_dismissed": {
      "description": "User dismissed an upgrade prompt",
      "properties": {
        "trigger": "string",
        "prompt_type": "string",
        "user_tier": "string",
        "user_id": "string"
      },
      "when_to_fire": "On dismissal click"
    },
    "upgrade_clicked": {
      "description": "User clicked the upgrade CTA",
      "properties": {
        "tier_from": "string",
        "tier_to": "string",
        "prompt_source": "string",
        "user_id": "string"
      },
      "when_to_fire": "On upgrade CTA click"
    },
    "subscription_created": {
      "description": "User successfully subscribed",
      "properties": {
        "tier": "string",
        "billing_cycle": "monthly | annual",
        "price": "number",
        "trial_converted": "boolean",
        "user_id": "string"
      },
      "when_to_fire": "On successful payment"
    },
    "subscription_cancelled": {
      "description": "User cancelled their subscription",
      "properties": {
        "tier": "string",
        "reason": "string | null",
        "days_subscribed": "number",
        "save_offer_accepted": "boolean",
        "user_id": "string"
      },
      "when_to_fire": "On cancellation confirmation"
    },
    "save_offer_shown": {
      "description": "A save offer was presented to a canceling user",
      "properties": {
        "offer_type": "discount | pause | downgrade",
        "discount_value": "number | null",
        "user_tier": "string",
        "user_id": "string"
      },
      "when_to_fire": "On save offer display"
    },
    "save_offer_accepted": {
      "description": "User accepted a save offer",
      "properties": {
        "offer_type": "string",
        "user_tier": "string",
        "user_id": "string"
      },
      "when_to_fire": "On save offer acceptance"
    },
    "downgrade_completed": {
      "description": "User downgraded to a lower tier",
      "properties": {
        "tier_from": "string",
        "tier_to": "string",
        "reason": "string | null",
        "user_id": "string"
      },
      "when_to_fire": "On downgrade confirmation"
    },
    "pricing_experiment_variant": {
      "description": "User was assigned to an experiment variant",
      "properties": {
        "experiment_id": "string",
        "variant": "control | variant_a | variant_b",
        "user_id": "string"
      },
      "when_to_fire": "On experiment assignment"
    }
  }
}
```

---

## ARTIFACT 9: Trial State Machine

### Purpose
Complete state machine for trial lifecycle management.

```
TRIAL STATE MACHINE
====================

States:
  ┌──────────────┐
  │   NOT_TRIAL  │ ← Default state (free or paid user)
  └──────┬───────┘
         │ user clicks "Start Trial"
         ▼
  ┌──────────────┐
  │ TRIAL_ACTIVE │ ← Full paid-tier access, usage limits same as paid
  └──────┬───────┘
         │
         ├─ user subscribes → PAID
         ├─ trial expires → TRIAL_EXPIRED
         ├─ user cancels trial → TRIAL_CANCELLED
         └─ days_remaining <= 3 → TRIAL_EXPIRING_SOON

  ┌──────────────┐
  │ TRIAL_EXPIRED│ ← Downgraded to free tier, data preserved
  └──────┬───────┘
         │
         ├─ user subscribes → PAID
         └─ days_since_expiry <= 7 → WIN_BACK_OFFER_AVAILABLE

  ┌──────────────┐
  │ TRIAL_CANCELLED│ ← User cancelled before trial ended
  └──────┬───────┘
         │
         ├─ user resubscribes → TRIAL_ACTIVE (reset)
         └─ user subscribes to paid → PAID

  ┌──────────────┐
  │ PAID         │ ← Active subscriber
  └──────┬───────┘
         │
         ├─ payment fails → PAST_DUE
         ├─ user cancels → CANCELLATION_GRACE_PERIOD
         └─ user downgrades → tier changes but remains PAID

  ┌──────────────┐
  │ PAST_DUE     │ ← Payment failed
  └──────┬───────┘
         │
         ├─ payment succeeds → PAID
         ├─ payment fails after retries → FREE
         └─ user updates payment method → PAID

  ┌──────────────┐
  │ CANCELLATION │ ← User initiated cancellation
  │ GRACE_PERIOD │
  └──────┬───────┘
         │
         ├─ grace period ends → FREE
         └─ user reactivates → PAID

  ┌──────────────┐
  │ FREE         │ ← No active subscription
  └──────┬───────┘
         │
         ├─ user starts trial → TRIAL_ACTIVE
         ├─ user subscribes → PAID
         └─ user inactive > 30 days → DORMANT
```

---

## ARTIFACT 10: Pricing Funnel Metrics Dashboard

### Purpose
Key metrics to track for measuring pricing and monetization performance.

### Core Metrics

| Metric | Formula | Target | Alert Threshold |
|--------|---------|--------|-----------------|
| **Visitor → Signup Rate** | signups / visitors | 5-15% | < 3% |
| **Signup → Activation Rate** | activated / signups | 60-80% | < 40% |
| **Activation → Trial Rate** | trials / activated | 20-40% | < 10% |
| **Trial → Paid Conversion** | paid / trials | 15-35% | < 8% |
| **Monthly Churn Rate** | cancelled / active_subscribers | 3-7% | > 10% |
| **Annual Churn Rate** | cancelled / active_annual | 10-20% | > 30% |
| **ARPU** | total_monthly_revenue / active_subscribers | $10-30 | declining |
| **LTV** | ARPU × (1 / monthly_churn_rate) | 3× CAC | < 2× CAC |
| **Free → Paid Rate** | paid / free_users | 2-5% | < 1% |
| **Upgrade Rate** | upgraded / eligible_users | 5-15% | < 2% |
| **Downgrade Rate** | downgraded / eligible_users | 1-3% | > 5% |
| **Save Offer Acceptance** | accepted / offered | 10-25% | < 5% |

### Dashboard Layout
```
PRICING FUNNEL DASHBOARD
==========================

Conversion Funnel:
┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐
│ Visitors│───►│ Signups │───►│Activated│───►│ Paid    │
│  10,000 │    │  1,200  │    │   900   │    │  150    │
│  100%   │    │  12%    │    │  75%    │    │  17%    │
└─────────┘    └─────────┘    └─────────┘    └─────────┘

Revenue Metrics:
┌──────────────────────┐  ┌──────────────────────┐
│ MRR: $2,100          │  │ ARPU: $14.00         │
│ MoM Growth: +12%     │  │ LTV: $280            │
│ Churn: 5.2%          │  │ LTV:CAC: 3.2×        │
└──────────────────────┘  └──────────────────────┘

Tier Distribution:
┌──────────────────────┐
│ Free:    85% (8,500) │
│ Trial:    3% (  300) │
│ Pro:     10% (1,000) │
│ Business: 2% (  200) │
└──────────────────────┘

Upgrade Prompt Performance:
┌──────────────────────────────────────────┐
│ Prompt              │ Shown │ Clicked │ Conv% │
│ Usage 75%           │ 2,400 │   360   │  15%  │
│ Feature Gate        │ 1,800 │   270   │  15%  │
│ Trial Expiry        │   600 │   180   │  30%  │
│ Post-Value Milestone│ 3,200 │   160   │   5%  │
└──────────────────────────────────────────┘
```

---

## How the Agent Should Generate These Artifacts

1. **Use the approved plan** from Phase 5 as the source of truth
2. **Fill in the templates** with specific values from the tier design
3. **Generate JSON artifacts** that can be directly used in app code
4. **Create copy frameworks** that the user can customize
5. **Include all edge cases** (payment failures, downgrades, cancellations)
6. **Provide clear next steps** for billing integration (Module I)

Each artifact should be presented to the user with a clear explanation of what it is, how it's used, and what they need to customize for their specific app.
