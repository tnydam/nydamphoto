# Nydam Photography — Design System & wedding migration 2027

Status: draft for approval; production remains on main. Source: approved homepage prototype and Wedding Sales Landing V13 (one-question-at-a-time quiz). Final photography selection pending. The stylesheet is opt-in, not applied to existing pages yet.

## Design rules
- Minimal Chic / Understated Elegance. Brand: Genuine. Intentional. Timeless. Heritage, Romance, Editorial Elegance, Real Connections.
- Ivory #F7F4ED, Antique Gold #92764D, Charcoal #292723, Heritage Green #354438, Warm Ivory #E8DFCD.
- Cormorant Garamond editorial headings, Jost copy, Cinzel only where appropriate for existing brand/logo. Original logo; no recreation or replacement.
- Large original Nydam photographs; intrinsic aspect ratios, accurate alt text, responsive srcset and dimensions, no decorative crop of architecture. No AI stock substitutes. Final imagery pending art direction.
- Whitespace, serif hierarchy, fine rules, rectangular buttons. No promotional emojis, filler badges or generic superlatives. Infographics only when useful.
- First screen: identity, photography positioning, visual proof, Check my wedding date, consultation. No starting price or photo-count anchor in wedding sales hero.
- Reviews: verified quotes, link directly to GBP, do not emphasize review count. No invented ratings, claims or scarcity.

## Wedding architecture: preserve existing routes and search equity
| Route | Responsibility | Transition |
|---|---|---|
| /weddings/ | Organic service hub | Keep canonical, title, valuable indexed copy, FAQs, approach and guide links; restyle in place. |
| /weddings/collections/ | Collection details and configurator | Keep current working configurator and add final verified booking integration, do not duplicate tariff logic. |
| /weddings/portfolio/ | Editorial wedding galleries | Keep all existing image URLs and indexable captions; preserve original image proportions. |
| /portfolio/stories/weddings/ | Real weddings / story index | Keep URL, venue and city information, descriptive internal links. |
| /portfolio/stories/.../ | Individual wedding stories | Preserve canonical, title, image metadata, wedding story text and existing redirects. |
| /weddings/our-approach/ and descendants | Authority content | Retain useful text and SEO architecture. |
| /weddings/guides/ and descendants | GuideHub | Keep travel/venue/portrait/timeline planning content. |
| /catholic/ | Sacraments and Catholic photography hub | Preserve existing services; propose dedicated Catholic weddings route /catholic/weddings/ after content and keyword validation. |
| /weddings/consultation/ | Proposed social-sales landing | Separate purpose; deploy V13 after image selection, booking terms alignment and QA. Initially noindex until index strategy is approved. |
| /book/ | Central booking entry | Coordinate with booking engine owner; keep legacy working choices until new public checkout/availability is verified. |

## Offer, pricing and booking handoff
- Confirm prices using current website/configurator and final booking engine as source of truth. Verified current repository lists micro/elopements from $1,400, Essential $2,500, Signature $5,000, Wedding Story $6,500 (before tax); approved guarantees 100+/250+/600+/800+ edited photographs for corresponding collections.
- Signature & Wedding Story: complimentary engagement OR bridal session, Guest Portrait Station, Wedding Keepsake Album (8 × 10 printed photos; number/physical format to confirm before public launch). Choice of two photographers or photographer + videographer is secondary in the sales hierarchy. 3–5 minute highlight film only for photo + video. Drone by arrangement; weather, venue, airspace and applicable flight rules. Do not promise free aerial service until explicitly confirmed.
- Payment decision from booking work: 30% retainer, balance paid in full before session; align exact due date, cancellation, quote and tax behavior with final engine. Do not use hardcoded rates or a second payment stack.
- Keep check-date and schedule-consultation actions distinct, with collection or service context when supported. Do not invent API routes or enable booking in production before the other workstream validates public availability/reservation/payment.
- Current /book/ uses multiple Calendly links; migrate only when each corresponding path is validated (including micro weddings, variable-hours events, seniors, other services). No cancellation of Calendly before full end-to-end parity.
- Keep all original dataLayer events in the prototypes. Quiz: one question at a time, Back/Next, progress, preserve selection, no required email, collection recommendation, check date, restart.

## Tracking and dynamic content
Read-only repository audit: GA4, Clarity, Meta Pixel already appear in root, /weddings/ and /weddings/collections/. /weddings/portfolio/ has Meta Pixel but no GA4/Clarity found in the HTML. No inline copies of those three found in /book/, story index, Catholic hub, approach or guide hub. Check shared/dynamic injection before adding any tags. Do not duplicate existing tag IDs.
Suggested event taxonomy: wedding_quiz_start, wedding_quiz_complete, check_date_click, consultation_click, collection_view, availability_result, booking_started, retainer_paid, booking_confirmed. Keep attribution UTM fields and non-identifying service/collection keys; no PII or wedding details in analytics events. Mark a confirmed booking only on verified completion; use deduplication and consent where necessary.
Retain existing Cloudflare Dynamic Content Engine (Worker/D1/API/HTMLRewriter) and dynamic FAQs; no new parallel SEO engine. Preserve SSR semantic content, existing structured data and canonicals; validate factual FAQ/JSON-LD parity and avoid review markup claiming unsupported rich results. Search Console reindex only after production approval and deployment.

## Deployment acceptance
1. Finalize photo shortlist and album specification; CSS foundation already added in this draft branch.
2. Import full approved homepage + V13 landing; build opt-in shared components, not global legacy overrides. All other migration tasks above are pending.
3. Verify all existing links, booking/consultation routes, prices, tax/retainer flows, accessible labels, keyboard quiz completion and back navigation.
4. Render at 320, 390, 768, 1024, 1440 widths; verify intact photographs, text, CTA safe areas and layout, no horizontal overflow.
5. Compare canonical/meta/structured data and sitemap against main; keep production paths and redirects. Validate analytics through actual test sessions; do not claim tracking merely because code is present.
6. Inspect existing GitHub Pages deployment configuration and Cloudflare cache/routing permissions; choose preview and production workflow only after verifying. No publication, live configuration, billing or Eugene changes without approval.
7. Create/maintain draft PR; after owner approval, merge and validate deployed site. Roll back via revert if needed.

Next commercial priority: Senior Class of 2027 — three collections plus Senior Year Story.
