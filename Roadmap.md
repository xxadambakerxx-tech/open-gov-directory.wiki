# Project Roadmap: Public Records Directory MVP

Welcome to the project roadmap! This document outlines our phased execution plan to build, scale, monetize, and maintain a lightning-fast static public records directory using Jekyll.

---

## Phase 1: Foundation & Data Structuring

*Goal: Establish the core framework and seed initial high-traffic data.*

* **[ ] Initialize Repository**: Set up a clean Jekyll repository structure with `_data`, `_layouts`, and `_includes` directories.
* **[ ] YAML Schema Design**: Define standardized data structures in `_data/states/` mapping state codes, county names, county seats, and official department portals (Assessor, Recorder, Treasurer, GIS Maps).
* **[ ] Seed Test States**: Populate initial YAML files for high-traffic pilot states (e.g., Texas, California, Florida) to test rendering and data loops.
* **[ ] Base Templates**: Build clean, minimalist layouts (`_layouts/default.html` and `_layouts/state.html`) using Pico.css or Tailwind via CDN.

---

## Phase 2: Automation & Search Scalability

*Goal: Automate page generation and add lightning-fast lookups.*

* **[ ] Data-Driven Page Generation**: Write Liquid loops to automatically compile thousands of individual county landing pages from your YAML datasets without manual file creation.
* **[ ] Client-Side Search**: Integrate **Simple-Jekyll-Search** using a local JSON feed for instantaneous county and assessor lookups.
* **[ ] SEO & Schema Markup**:
* Install `jekyll-sitemap` for automated search engine discovery.
* Inject `Schema.org BreadcrumbList` structured data into front-matter templates to capture long-tail local search traffic.



---

## Phase 3: Deployment, Compliance & Monetization

*Goal: Launch globally, establish compliance, and set up monetization.*

* **[ ] Production Deployment**: Push the repository to GitHub and connect it to **Cloudflare Pages** or Netlify for automated global CDN hosting and free SSL certificates.
* **[ ] Trust & Compliance Pages**: Create essential auxiliary pages (Privacy Policy, Terms of Service, Disclaimer) to ensure transparency and meet programmatic ad network guidelines.
* **[ ] Ad Integration**: Insert responsive ad banner partials (`_includes/ad-banner.html`) near high-intent areas like external government resource links.

---

## Phase 4: Long-Term Scaling & Maintenance

*Goal: Expand coverage and manage data freshness.*

* **[ ] Country/National Expansion**: Scale YAML datasets from 3 pilot states to cover all 50 U.S. states and their respective county equivalents (parishes, boroughs).
* **[ ] Link Rot Monitoring**: Implement automated link-checking scripts (or periodic manual audits) to detect and fix broken external government URLs.
* **[ ] Community Contributions**: Open up the repository for pull requests, allowing community members to submit corrections for updated county portal links and phone numbers.
