# Sub-Skill 02: Structured Data, Schema.org & AEO Markup

Focus: Emit clean, valid, server-rendered JSON-LD `@graph` markup so Google and Answer Engines (AI Overviews, Voice Search, ChatGPT Search, Perplexity, Claude) understand your business entity, services, pricing, navigation, speakable passages, and FAQs without modifying visible page text.

## Rules

1. **Always Server-Render JSON-LD**: Inject `<script type="application/ld+json">` in the initial HTML document (`is:inline` in Astro, SSR in Next.js/Laravel/Remix). Safely escape `<` as `\u003c`.
2. **Use `@graph` with Linked `@id` URIs**:
   - Declare `"@context": "https://schema.org"` once at the root.
   - Link entities cleanly (`#organization`, `#website`, `#webpage`, `#breadcrumb`, `#sitenav`, `#faq`, `#offers`).
   - Use full absolute canonical URLs for every `url`, `@id`, `logo`, and `image` field.
3. **Choose Active Schema Types Only**:
   - **Recommended core (SEO + AEO)**: `Organization`, `LocalBusiness` / `LodgingBusiness` / `ProfessionalService`, `WebSite`, `WebPage` (with `SpeakableSpecification`), `BreadcrumbList`, `ItemList` + `SiteNavigationElement`, `OfferCatalog`, `Offer`, `Service`, `Product`, `SoftwareApplication`, `Article` / `BlogPosting`, `Person`, `ContactPage`, `FAQPage`.
   - **AEO Answer Signals (Zero-Copy-Change safe)**:
     - Add `SpeakableSpecification` (`cssSelector` pointing to existing editorial summary, package intro, or FAQ selectors already in the DOM).
     - Emit `FAQPage` automatically from existing published FAQ items on the page or DB.
     - Emit `OfferCatalog` / `Offer` on package/service pages backed by existing data.
   - **Never emit deprecated types**: `HowTo`, `SpecialAnnouncement`, `CourseInfo`, `EstimatedSalary`, `LearningVideo`, `ClaimReview` (for SERP rich results), `VehicleListing`, or `PracticeProblem`.
4. **Truth & Integrity**:
   - Only include `price` when an explicit numeric price exists on the page (omit numeric `price` on custom/unpriced tiers).
   - Never add fabricated `AggregateRating` or `Review` schema without real, visible, verifiable reviews on the page.

See `references/schema-templates.md` for copy-ready JSON-LD `@graph` blocks.
