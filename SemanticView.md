# Semantic View

```yaml
site:
  name: "Open Gov Directory"
  tagline: "Official U.S. Public Records Hub"
  description: "Direct links to official Assessor, Recorder, and Treasurer offices nationwide."
  baseurl: ""
  url: "https://open-gov-directory.pages.dev"
  author: "Open Gov Directory Team"
  license: "MIT"
  tech_stack:
    generator: "Jekyll"
    hosting: "Cloudflare Pages"

navigation:
  main_menu:
    - title: "Home"
      url: "/"
    - title: "States"
      url: "/states/"
    - title: "About"
      url: "/about/"
    - title: "Privacy Policy"
      url: "/privacy/"
  footer_menu:
    - title: "Disclaimer"
      url: "/disclaimer/"
    - title: "Terms of Service"
      url: "/terms/"
    - title: "Contact"
      url: "/contact/"

ad_monetization:
  enabled: true
  provider: "Google AdSense"
  slots:
    header_banner: "ad-slot-header-728x90"
    sidebar_box: "ad-slot-sidebar-300x250"
    footer_banner: "ad-slot-footer-728x90"

semantic_data_model:
  states_directory:
    - state_name: "California"
      state_slug: "ca"
      abbreviation: "CA"
      total_counties: 58
      counties:
        - county_name: "Los Angeles County"
          county_slug: "los-angeles"
          last_verified: "2026-10-05"
          departments:
            assessor:
              name: "LA County Assessor"
              url: "https://assessor.lacounty.gov/"
              description: "Property valuation and assessment data"
            recorder:
              name: "LA County Registrar-Recorder/County Clerk"
              url: "https://www.lavote.net/"
              description: "Deeds, liens, and land records"
            treasurer:
              name: "LA County Tax Collector"
              url: "https://ttc.lacounty.gov/"
              description: "Property tax payments"
          contact_info:
            phone: "(213) 974-3211"
            address: "500 W Temple St, Los Angeles, CA 90012"

        - county_name: "Orange County"
          county_slug: "orange"
          last_verified: "2026-10-01"
          departments:
            assessor:
              name: "Orange County Assessor"
              url: "https://www.ocgov.com/gov/assessor/"
              description: "Assessment records and parcel mapping"
            recorder:
              name: "Orange County Clerk-Recorder"
              url: "https://www.ocrecorder.com/"
              description: "Real estate deeds and historical filings"
            treasurer:
              name: "Orange County Tax Collector"
              url: "https://www.ttc.ocgov.com/"
              description: "Tax collections and payment history"
          contact_info:
            phone: "(714) 834-2500"
            address: "601 N Ross St, Santa Ana, CA 92701"

    - state_name: "Texas"
      state_slug: "tx"
      abbreviation: "TX"
      total_counties: 254
      counties:
        - county_name: "Harris County"
          county_slug: "harris"
          last_verified: "2026-09-28"
          departments:
            assessor:
              name: "Harris Central Appraisal District (HCAD)"
              url: "https://www.hcad.org/"
              description: "Appraisal records and market values"
            recorder:
              name: "Harris County Clerk"
              url: "https://www.cclerk.hctx.net/"
              description: "Official public records and property deeds"
            treasurer:
              name: "Harris County Tax Assessor-Collector"
              url: "https://www.hctax.net/"
              description: "Property tax accounts and collection"
          contact_info:
            phone: "(713) 274-8000"
            address: "1001 Preston St, Houston, TX 77002"
```