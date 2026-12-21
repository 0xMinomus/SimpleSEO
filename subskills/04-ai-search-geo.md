# Sub-Skill 04: AI Search (GEO) & Answer Engine Readiness (AEO)

Focus: Ensure generative AI engines and answer engines (Google AI Overviews, AI Mode, ChatGPT Search, Perplexity, Claude, Gemini, and voice search) can crawl, parse, verify, and accurately cite direct answers from your site without rewriting approved frontend UI copy when Zero-Copy Mode is active.

## Checks & Fixes

1. **Explicit AI Crawler Access (`robots.txt`)**
   - Decide intentionally between Search/Citability bots and Training bots, and declare groups explicitly using standard RFC 9309 directives:
     - Google: `Googlebot`, `Google-Extended`
     - OpenAI: `OAI-SearchBot` (ChatGPT Search index), `ChatGPT-User` (live user browsing), `GPTBot`
     - Anthropic: `Claude-SearchBot`, `Claude-User`, `ClaudeBot`
     - Perplexity: `PerplexityBot`
     - Apple: `Applebot`
   - Never block `OAI-SearchBot` or `Claude-SearchBot` if the user wants AI search citations.

2. **`/llms.txt` (`llmstxt.org` Standard, GEO + AEO)**
   - Serve at `/llms.txt` (`Content-Type: text/markdown; charset=utf-8` or `text/plain; charset=utf-8`).
   - Follow the exact structural rules required by Lighthouse `llms-txt`:
     - Starts with an H1 (`# Brand Name`)
     - Followed by a concise blockquote (`> One-paragraph factual overview...`)
     - Organized `##` sections containing Markdown links (`- [Page Title](https://...): description`), plus existing packages/services and direct Q&A facts (extracted from existing FAQ/page content without altering UI text)
     - Minimum 50+ characters, clean UTF-8, no HTML soup, zero em-dashes (`U+2014`).
   - Link in `<head>`: `<link rel="alternate" type="text/plain" title="AI Guide" href="/llms.txt" />`.

3. **`/.well-known/ai-catalog.json` (ARD v1.0)**
   - Serve valid JSON at `/.well-known/ai-catalog.json` with `Content-Type: application/json; charset=utf-8` and `Access-Control-Allow-Origin: *`.
   - Include `"specVersion": "1.0"`, an `"entries"` array using `"urn:air:<domain>:<namespace>:<name>"` identifiers, `"displayName"`, `"type"`, `"url"` or `"data"`, 2 to 5 `"representativeQueries"`, and `"trustManifest": { "identity": "<domain>" }`.
   - Link in `<head>`: `<link rel="ai-catalog" href="/.well-known/ai-catalog.json" />`.

4. **AEO & Entity Clarity (Respecting Zero-Copy Mode)**
   - When copy edits are **allowed**: use clear `"X is..."` definitions and concise 40 to 60 word direct answers in key sections.
   - When **Zero-Copy Preservation Mode** is active: keep 100% of visible UI text untouched; deliver AEO exclusively through `FAQPage`, `SpeakableSpecification` (pointing to existing answer/summary CSS selectors), `OfferCatalog`, `LodgingBusiness`/`LocalBusiness` (`geo`, `hasMap`), `/llms.txt`, and `ai-catalog.json` `representativeQueries`.

See `references/ai-crawlers-and-ard.md` for full validation rules.
