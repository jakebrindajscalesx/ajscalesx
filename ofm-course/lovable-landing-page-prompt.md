# Lovable Prompt — Krown Academy Landing Page (Ad-Safe)

Paste the block below into Lovable as-is. Swap `[SKOOL_CHECKOUT_URL]` for the real Skool link once it exists, and upload `assets/images/krown-logo.jpeg` as the logo once you're in the editor.

**This is the ad-safe version** — since this page will be the destination for paid Meta/Instagram ads, it uses generic wording throughout (no "OnlyFans," no "OFM," no niche-specific terms), matching `sales-page-ads.html` and the rules in `ad-safe-wording-guide.md`. Meta's ad review scans the destination page itself, not just the ad creative, so this page has to stay generic even though the actual course content behind the Skool paywall is fully explicit.

---

```
Build a single-page, high-converting sales landing page for an online course called
"Zero to Agency" by Krown Academy. The course teaches people how to build and run a
digital talent/creator management agency (signing clients, growth marketing, client
communication and monetization strategy, contracts, scaling a team). Price is $97
one-time (anchored against a $197 "regular" price), sold via a Skool community checkout.

IMPORTANT WORDING RULE: this page will be the destination for paid Meta/Instagram ads,
so it must never mention OnlyFans, OFM, "chatting," "PPV," or any specific subscription
platform by name. Describe everything at the level of a generic digital agency / talent
management business — "clients," "accounts," "client communication," "monetization
strategy." Nothing on this page should reveal the specific niche.

BRAND / VISUAL DIRECTION
- Premium, minimal, strict black-and-white palette — no color accent anywhere. Think
  high-end editorial/luxury-consultancy aesthetic, not flashy or "guru" styled. Every
  visual distinction comes from contrast, weight, and spacing, never color.
- Colors (light mode): background #ffffff (pure white), text #0a0a0a (near-black),
  muted/secondary text #6e6e6e (mid gray), borders #e5e5e5 (light gray). CTA buttons are
  solid black (#0a0a0a) with white text, no hover color shift beyond a subtle opacity or
  lift effect.
- Colors (dark mode): fully inverted — background #0a0a0a, text #f5f5f5, muted text
  #a3a3a3, borders #2a2a2a. CTA buttons are solid white (#f5f5f5) with black text.
- Clean sans-serif typography, generous whitespace, sharp-to-minimal corners (0-4px, not
  heavily rounded), no gradients, no colored accents, no neon.
- Mobile-first responsive. Strict black/white consistency throughout — no secondary
  accent color anywhere on the page.

PAGE SECTIONS (in order)

1. HERO
   - Logo placeholder at top (crown icon + "KROWN ACADEMY" wordmark)
   - Eyebrow tag: "Krown Academy Presents"
   - Headline: "The Digital Agency Blueprint — build a talent management business."
   - Subhead: "Learn to build and run an online creator/talent management agency:
     signing clients, growth marketing, client communication strategy, contracts, and
     scaling a team. Taught by someone actually running the business, not a reseller."
   - Primary CTA button: "Get the course — $97" (links to [SKOOL_CHECKOUT_URL])
   - Secondary ghost-style link: "See what's inside" (scrolls to curriculum section)
   - Small trust line under the buttons: "One-time payment · Instant access on Skool ·
     7-day refund"

2. WHO THIS IS FOR (3-column card grid)
   - "Aspiring agency owners" — want to start managing online talent but don't know
     where to begin: finding clients, pricing, contracts.
   - "Existing managers" — already working with one client and want a repeatable
     system to scale to more.
   - "Side-hustlers" — want a low-capital service business they can run from a phone and
     a laptop.
   - Lead-in line above the cards: "This is a business & marketing course. You don't
     need to be a creator, show your face, or make any content yourself."

3. CURRICULUM (numbered list/accordion, 8 items)
   1. Understanding the Agency Business Model — how agencies make money, realistic
      economics, where to specialize first.
   2. Finding & Signing Your First Client — where to look, running a discovery call,
      structuring your first offer.
   3. Content Strategy & Growth Marketing — the funnel, posting cadence,
      cross-promotion, the metrics that matter.
   4. Client Communication & Monetization Strategy — messaging strategy, offer timing,
      and setting clear boundaries with clients.
   5. Contracts, Pricing & Getting Paid — what every contract needs, payment cadence,
      handling disputes before they start.
   6. Tools & Systems — the stack to run this without chaos: scheduling, tracking,
      documentation.
   7. Scaling: Hiring a Team — when and how to hire your first team member, managing
      multiple clients at once.
   8. Longevity: Legal, Reputation & Staying in Business — compliance basics, reputation
      as strategy, your 90-day action plan.
   Section lead-in: "8 modules, straight from real day-to-day operating experience —
   not recycled theory."

4. INSTRUCTOR CREDIBILITY
   - Short bio block: "Founder of Krown Academy, managing [X] client accounts with
     combined monthly revenue of [$X]. Built from zero experience and zero audience to a
     real agency business — now teaching the exact system inside Zero to Agency."
   - Leave a placeholder image area for his photo.

5. WHAT YOU GET (checklist style, feeds into pricing section)
   - All 8 modules + downloadable PDF workbook
   - Contract template you can start using immediately
   - Private Skool community access
   - 7-day no-questions refund

6. OBJECTIONS / FAQ (accordion)
   - "Do I need experience?" — No, the course assumes you're starting from zero.
   - "Is this actually legit?" — No fake income promises, 7-day refund, real process
     from someone actually running the business.
   - "Do I need to be a creator or show my face?" — No, this is 100% business/agency
     operations, not content creation.
   - "What if I'm not happy with it?" — 7-day no-questions refund policy.

7. PRICING (centered card, most visually prominent section after the hero)
   - Strikethrough "$197" above a large "$97"
   - "One-time payment · lifetime access"
   - Checklist of what's included (reuse section 5's list)
   - Full-width CTA button: "Join on Skool — $97" linking to [SKOOL_CHECKOUT_URL]
   - Small line: "Founding price for the first cohort. Goes back to $197 once the intro
     window closes."

8. DISCLAIMER + FOOTER
   - Small muted disclaimer box: "This course provides business education and is not a
     guarantee of income. Results depend on individual effort, market conditions, and
     factors outside our control. Any income examples shown are real results from the
     instructor's own experience and are not typical or promised outcomes for every
     student. Must be 18+. This course does not involve or depict adult content."
   - Footer links: "Terms of Service" and "Privacy Policy" (placeholder links), and
     "© Krown Academy. All rights reserved."

CONVERSION / UX REQUIREMENTS
- Sticky header or sticky bottom CTA bar on mobile that stays visible as the user
  scrolls, always linking to [SKOOL_CHECKOUT_URL].
- Every major section should reinforce the same single CTA — no competing actions.
- Fast-loading, no autoplay video/audio, no popups or exit-intent modals.
- Accessible contrast ratios — CTA buttons are solid black on white (or white on black
  in dark mode), never a mid-gray button that fails contrast.

ANIMATION / MOTION DESIGN
Subtle and premium throughout — nothing bouncy, cartoonish, or distracting. Motion should
feel like a high-end editorial site, not a template. Respect `prefers-reduced-motion`:
disable or shorten every animation below for users who have it set.
- Hero entrance: on page load, headline, subhead, trust line, and CTA buttons fade in
  with a small upward slide (16-20px), staggered about 80-100ms apart, 500-600ms
  ease-out each — the page should feel like it's settling into place, not popping.
- Scroll reveals: every section (Who It's For cards, curriculum items, FAQ items,
  pricing card) fades up (20-24px translate, 450ms ease-out) the first time it enters
  the viewport, using an intersection observer so it only plays once per element.
  Stagger child items (the 3 cards, the 8 curriculum rows, the FAQ entries) by 60-90ms
  each for a cascading reveal rather than everything appearing at once.
- Buttons: on hover, lift 2px with a soft shadow deepening (150-200ms ease), and a
  slight scale-down (0.97) on active/press for tactile feedback. No color change beyond
  the monochrome inversion already specified.
- Sticky mobile CTA bar: slides up from off-screen with a fade (250ms ease-out) once the
  user scrolls past the hero, and slides back down if they scroll back to the very top.
- Curriculum/FAQ accordions: smooth height/opacity transition on expand (300ms
  cubic-bezier(0.4,0,0.2,1)), with the chevron/plus icon rotating 180deg in sync.
- Pricing card: the primary CTA button has a slow, subtle breathing effect — box-shadow
  gently pulsing every 2.5-3s — just enough to draw the eye without feeling like a
  flashing ad. Keep it understated; it should read as "alive," not "urgent."
- Numbers in the Instructor Credibility section ([X] client accounts, $[X] combined
  revenue) count up from 0 to their final value over about 1.2s when that section first
  scrolls into view.
- Smooth scroll behavior for the "See what's inside" anchor link and any other in-page
  jump links.

TECHNICAL
- Single responsive page, no login/auth needed.
- All CTA buttons point to the same external URL: [SKOOL_CHECKOUT_URL]
- No payment processing built here — Skool handles checkout entirely.
```
