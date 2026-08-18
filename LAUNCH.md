# THE OTHER YOU — USA Launch Pack

## What is live in this package
- Mobile-first U.S. landing page
- 6-step onboarding
- Working prototype result generator
- Premium CTA at $9.99
- Share action
- Privacy + Terms placeholder pages

## What is intentionally NOT connected yet
- AI API key
- Stripe account/payment link
- Analytics IDs
- TikTok Ads account
- Production database/authentication

Those require the owner's accounts/credentials and should not be embedded in client-side code.

## Production wiring
1. Create a production domain and host this static site.
2. Create a Stripe Payment Link for the $9.99 product. Stripe Payment Links support one-time and recurring payments; standard U.S. card pricing is currently 2.9% + $0.30 per successful domestic card charge. See official Stripe pricing.
3. Replace the placeholder `buy()` action with the live Stripe URL.
4. Create GA4 and add the Google tag. Track: landing_view, start, step_complete, result_view, share_click, checkout_click, purchase.
5. Create/link an official TikTok Business account. New TikTok campaigns in 2026 are expected to use a linked TikTok account.
6. Add a server-side AI endpoint. Never expose an AI API secret in `index.html`.
7. Replace the fixed demo result with the server-generated scenario.
8. Add a production privacy policy, terms, refund policy, contact email and cookie/consent behavior appropriate to the actual stack.

## Recommended AI output contract
Return strict JSON:
{
  "title": "...",
  "premise": "...",
  "timeline": [{"year":2026,"headline":"...","body":"..."}],
  "gains":["..."],
  "sacrifices":["..."],
  "turning_point":"...",
  "closing_question":"..."
}

## Safety/quality rules for the AI
- Clearly label the output as speculative.
- Never claim certainty about the future.
- Do not provide medical, legal, financial, or mental-health diagnosis/advice.
- Do not infer sensitive traits from user data.
- Avoid deterministic statements such as “you will become rich.”
- Explain major assumptions used to construct the scenario.
- If the user's prompt asks for harmful or illegal guidance, refuse that portion.

## First paid test
Offer only one paid SKU: Full Other You — $9.99.
Do not add subscriptions until purchase conversion and repeat interest are measured.

## First advertising test
Use 3 creative angles:
A: “I asked AI to show me who I could have become.”
B: “What if one decision changed your entire life?”
C: “Meet the version of you that chose differently.”

Start with a small controlled budget and stop/iterate based on funnel metrics rather than impressions alone.
