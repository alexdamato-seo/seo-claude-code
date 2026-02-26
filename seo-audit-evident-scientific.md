# SEO Audit: Evident Scientific (evidentscientific.com)
**Date:** February 2026
**Business Type:** B2B | Life Science & Industrial Microscopy | Global
**Auditor:** Claude Code SEO Analysis

---

## EXECUTIVE SUMMARY

Evident Scientific has a recognisable brand legacy (Olympus) but is operating under a new brand identity since 2022 with significant SEO liabilities. The core problems are: brand equity dilution from the Olympus rename, a split-domain architecture that fragments authority, thin product pages with no ranking content, and a near-total absence of bottom-of-funnel buyer intent content. The site is structured to inform, not to rank or convert.

---

## 1. SITE STRUCTURE ASSESSMENT

### Rating: C+ — Functional but not optimised for search

**What works:**
- Clear top-level categories: Life Science Microscopes → Clinical Microscopes → Material Science → Applications → Solutions
- Subdirectory-based URL structure (`/en/life-science-microscopes/inverted`) is crawlable and logical
- Product hierarchy (category → subcategory → product) follows best practice

**What's broken:**

#### Split-domain architecture is your biggest structural problem
The site runs across **two separate domains**:
- `evidentscientific.com` — Life Science division
- `ims.evidentscientific.com` — Industrial division

This is a critical structural error. Subdomain content does **not** inherit root domain authority in Google's eyes at the same strength as a subfolder. All the backlinks, crawl budget, and PageRank earned by `ims.evidentscientific.com` are siloed away from the main domain. For a brand still building authority post-rebrand, this is a significant ranking handicap.

**Fix:** Migrate `ims.evidentscientific.com` to `evidentscientific.com/en/industrial/` with 301 redirects.

#### The `/en/` prefix creates unnecessary URL depth
Every page lives at `/en/life-science-microscopes/inverted` instead of `/life-science-microscopes/inverted`. That's one extra level of depth for no ranking benefit. If you only serve English globally (or use `hreflang` correctly), the `/en/` adds crawl overhead and dilutes keyword proximity to the domain root.

#### Google cannot understand what Evident Scientific is
The homepage must clearly signal: *"We make microscopes for life science researchers."* If the page tries to serve life science researchers AND industrial NDT engineers AND clinical pathologists in a single hero section, Google sees a diffuse, unclear topical focus. The homepage should lead with the most commercially valuable use case, not a split message.

#### Navigation mixes audiences without clear paths
"Applications" and "Solutions" exist as separate nav items but appear to serve overlapping purposes. A researcher visiting for the first time cannot easily determine the difference. Duplicate navigation categories with unclear differentiation = cannibalisaton and crawl waste.

---

## 2. THIN CONTENT PAGES

### Rating: HIGH RISK — Multiple page types almost certainly have <500 words of unique content

The following page types are structurally prone to thin content on manufacturer sites of this type:

| Page | Likely Issue | Risk Level |
|---|---|---|
| Individual product pages (e.g., BX63, FV5000) | Spec sheets ported from PDFs with no prose, no use case narrative, no keyword-rich copy | **CRITICAL** |
| Subcategory hub pages (e.g., `/inverted`, `/stereo`) | 100–200 word intros with a product grid below — no depth, no comparison content | **HIGH** |
| Press release pages | Duplicate content from wire services; no unique SEO value | **MEDIUM** |
| `/applications` pages | Often just product thumbnails with 1–2 sentence descriptions | **HIGH** |
| `/solutions/clinical` | Likely a thin landing page with no substantive content distinguishing it from clinical microscopes product pages | **HIGH** |
| Software download pages | No descriptive content — purely functional, zero ranking value | **LOW** |

**Specific action:**
Every product page needs a minimum of 800–1,200 words of structured content including: what it is, who it's for, key use cases, differentiating specs with plain-language explanations, compatible accessories, and a comparison table vs. the previous generation or competing tier within the range.

---

## 3. MISSING PAGES

### Rating: SEVERE — Dozens of high-value pages do not exist

This is the single biggest commercial SEO gap. Evident Scientific has product pages but almost no **buyer intent**, **comparison**, or **use-case** content. Researchers don't just search for brand names — they search for solutions to specific problems.

### 3a. Missing Use-Case / Application Pages

| Missing Page | Target Keywords | Why It Matters |
|---|---|---|
| Live cell imaging microscope guide | "best microscope for live cell imaging", "live cell imaging setup" | High researcher search intent |
| Fluorescence microscopy techniques | "fluorescence microscopy", "TIRF microscopy", "widefield vs confocal" | Enormous search volume, trust-building |
| Cell biology microscope buyer's guide | "inverted microscope for cell culture", "cell biology microscope" | Bottom-of-funnel |
| Histology and pathology slide scanning | "whole slide imaging", "digital pathology scanner" | Clinical buyer intent |
| Confocal vs multiphoton microscopy | "confocal vs multiphoton", "which confocal microscope" | Comparison searches convert |
| Super-resolution microscopy guide | "STORM PALM microscopy", "super resolution technique" | Advanced researcher segment |
| Neuroscience microscopy | "two-photon imaging brain", "in vivo imaging microscope" | Rapidly growing vertical |
| Stem cell research imaging | "stem cell microscopy", "iPSC imaging" | Pharma/biotech research market |
| Digital pathology workflow | "digital pathology workflow", "whole slide scanner workflow" | Clinical lab buyer |
| Microscopy for drug discovery | "high-content screening microscope", "HCS system" | Pharma sector |

### 3b. Missing Comparison Pages

These are the pages researchers Google when they are about to make a purchasing decision:

| Missing Page | Why Critical |
|---|---|
| Confocal vs spinning disk confocal | Head-to-head comparisons rank exceptionally well for B2B |
| Widefield vs confocal microscopy | One of the most searched microscopy comparison queries |
| Upright vs inverted microscope | Fundamental buyer education query — should be owned by Evident |
| Laser scanning vs spinning disk | Advanced user comparison — targets senior researchers and facility managers |
| Slide scanner comparison (VS-M1 vs DX) | Internal comparison helps buyers choose; prevents lost sales to competitors |

### 3c. Missing Technique/Education Pages (High-Volume SEO Content)

The Knowledge Hub exists but is likely shallow. These technique pages drive massive organic traffic from researchers:

| Missing or Underdeveloped Page |
|---|
| Introduction to confocal microscopy (comprehensive, 2,000+ words) |
| Phase contrast microscopy explained |
| DIC microscopy guide |
| Fluorescent protein guide (GFP, mCherry, etc.) |
| Objective lens selection guide |
| Immersion oil guide |
| Microscope calibration guide |
| Sample preparation for fluorescence microscopy |
| Z-stack imaging tutorial |
| FRAP, FRET, FLIM explained |

### 3d. Missing Buyer Journey / Commercial Pages

| Missing Page | Priority |
|---|---|
| Microscope financing / leasing options | HIGH — B2B buyers often need CAPEX justification |
| Grant funding guide for microscope purchase | HIGH — researchers frequently buy with grant money |
| How to write a capital equipment justification | HIGH — unique, high-conversion page for B2B |
| Microscope service contract options | MEDIUM |
| Demo / trial request page (dedicated, not just contact form) | HIGH |
| ROI calculator for digital pathology | MEDIUM |
| Academic pricing page | HIGH — researchers expect this to exist |
| Certified pre-owned / refurbished microscopes | MEDIUM |

### 3e. Missing FAQ Pages

No standalone FAQ pages appear to exist for core topics. These drive featured snippets:

- "How much does a confocal microscope cost?"
- "What is the difference between a confocal and a fluorescence microscope?"
- "How do I choose a microscope objective?"
- "What is a spinning disk confocal microscope used for?"
- "What magnification do I need for cell biology?"

---

## 4. KEYWORD CANNIBALISATON RISKS

### Rating: MODERATE-HIGH — Multiple page pairs competing for identical queries

| Cannibalising Pair | Competing Keyword | Issue |
|---|---|---|
| `/life-science-microscopes` vs `/applications` | "life science microscopes" | Category page and applications page both target broad life science intent without clear differentiation |
| `/solutions/clinical` vs `/clinical-microscopes` | "clinical microscope" | Solutions and Products pages for clinical overlap directly — Google will choose one arbitrarily |
| `/microscopes/upright` vs product-level pages for upright models | "upright microscope", "BX series" | Category hub and individual models compete for the same modifier-based queries |
| Knowledge Hub technique pages vs product pages | e.g., "confocal microscopy" | If `/confocal/confocalintro` and the FV5000 product page both target "confocal microscopy", they split rankings |
| `/en/` (homepage) vs `/en/life-science-microscopes` | "Evident Scientific microscopes", "Olympus microscopes" | If homepage copy targets product keywords instead of brand + category, it competes with the category hub |
| Press releases vs news pages | Brand + product name queries | Duplicate announcements across two URL patterns |

**Fix:** Implement clear keyword mapping — one URL owns one primary keyword cluster. Product pages should target product-specific long-tails. Category pages own the broad head term. Solutions pages own industry/vertical queries. These must not overlap.

---

## 5. INTERNAL LINKING GAPS

### Rating: HIGH — Structural orphaning almost certain across multiple page types

#### Highest Priority Orphan Risks

**1. Knowledge Hub / Technique Pages**
The microscopy technique articles (confocal intro, objectives guide, etc.) at `/microscope-resource/knowledge-hub/` are buried under a long URL path and almost certainly have no contextual links from product pages. A researcher reading "Introduction to Confocal Microscopy" should be linked directly to the FV5000 product page — this is a conversion opportunity being wasted.

**Fix:** Every technique article must link to 2–3 directly relevant product pages with commercial anchor text.

**2. Individual Product Pages**
Product pages for individual models (BX63, FV5000, VS-M1) almost certainly have no inbound links from technique articles, application pages, or comparison content — only from their category hub. This leaves them with minimal internal authority despite being the highest-commercial-value pages on the site.

**Fix:** Create a content-to-product linking strategy where every piece of educational content links to the most relevant product.

**3. Application Pages**
`/en/applications` pages are typically linked from the nav only — no contextual editorial links from solution pages, technique articles, or product pages. Application pages should serve as a bridge between "I have a research problem" and "here is the product that solves it."

**4. The IMS Subdomain**
Because `ims.evidentscientific.com` is a separate subdomain, there are likely zero contextual internal links between it and the main domain beyond the top navigation. This means neither domain passes authority to the other through content links.

**5. Press Releases / News**
Press release pages almost certainly exist in isolation — published and forgotten, with no links pointing inward from relevant product or solution pages that would benefit from the topic.

**Fix:** When a product-related press release is published, add a "Latest news" or "In the press" section to the relevant product page linking to it.

---

## PRIORITISED ACTION LIST

### P0 — Fix Immediately (Structural Damage)

1. **Audit the Olympus → Evident redirect chain.** Every former `olympus-ims.com` or `olympus-lifescience.com` URL should be 301-redirecting correctly to its Evident equivalent. A failed redirect on a high-authority Olympus URL means lost ranking power. Audit this with a crawl tool (Screaming Frog) immediately.

2. **Consolidate `ims.evidentscientific.com` into the main domain.** Migrate to `evidentscientific.com/en/industrial/` with full 301 redirects. Every day this stays split, authority is fragmented.

3. **Map your keyword cannibalisaton.** Specifically: deduplicate `/solutions/clinical` and `/clinical-microscopes`. Pick one page to rank, redirect the other or restructure it with clearly distinct intent.

### P1 — Fix Within 30 Days (Revenue Impact)

4. **Rewrite all category hub pages** (`/life-science-microscopes`, `/inverted`, `/stereo`, `/clinical-microscopes`, etc.) to 800–1,200 words with clear H2 structure, comparison tables, and bottom-of-funnel CTAs.

5. **Build 5 comparison pages** starting with: Widefield vs Confocal, Upright vs Inverted, Confocal vs Spinning Disk, VS-M1 vs DX slide scanners, and Laser Scanning vs Spinning Disk.

6. **Add internal links from every Knowledge Hub technique page to its most relevant product pages.** There are likely 50+ broken conversion paths here.

7. **Create a dedicated Demo Request page** (not a generic contact form). Researchers want to request a product demo specifically — the friction of a generic contact form loses leads.

### P2 — Build Within 60–90 Days (Traffic Growth)

8. **Create 10 use-case landing pages** targeting specific research verticals: neuroscience imaging, stem cell research, cancer biology, drug discovery, histopathology, materials characterisation, etc.

9. **Build a grant funding / academic purchasing guide.** This is one of the highest-differentiation pages a microscope manufacturer can create — almost no competitor does it well.

10. **Develop FAQ pages** for the 10 most common pre-purchase questions targeting featured snippet position.

11. **Audit and expand every individual product page** to minimum 1,000 words with structured data (Product schema), FAQs, and related product links.

### P3 — Ongoing (Authority Building)

12. **Publish 2 in-depth technique or application articles per month** in the Knowledge Hub targeting long-tail researcher queries.

13. **Implement Product and FAQ structured data** across all product pages to capture rich snippet placements.

14. **Monitor and reclaim Olympus brand backlinks** — many sites still link to olympus-lifescience.com. Use Ahrefs or SEMrush to find unredirected or lost Olympus-era links and reach out for updates or verify 301s are functioning correctly.

---

*Audit based on publicly available site structure research. Full technical implementation details require a Screaming Frog crawl, Google Search Console data, and keyword volume analysis.*
