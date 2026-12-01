# HVAC Repair Lubbock Texas

A static, responsive HVAC referral website for **hvacrepairlubbocktexas.com**. No build tools, asset folders, dependencies, or server are needed. The site is a referral resource, not an HVAC contractor.

## Publish on GitHub Pages
1. Create a GitHub repository. A public repository is appropriate for free GitHub Pages hosting; do not upload private lead data or secrets.
2. Extract the ZIP and upload **the contents** to the root of the repository (not the containing folder). All files are at the repository root. Keep `config.js`, `CNAME`, and `.nojekyll`.
3. In Settings → Pages, choose Deploy from a branch, select `main` and `/ (root)`, then Save.
4. Verify ownership of your domain in your GitHub account's Pages settings. In repository Settings → Pages, set the custom domain to `hvacrepairlubbocktexas.com`. The CNAME file is already included.
5. At your DNS provider, follow the official GitHub instructions to point the apex domain to GitHub Pages. For the `www` hostname, use a CNAME pointing to your actual `USERNAME.github.io` or organization hostname. Preserve unrelated DNS records such as mail records. Enable Enforce HTTPS after DNS and certificate setup.

Official instructions: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site

## Campaign launch checklist
- Call-only website: no online lead form or SMS functionality. The demo number (555) 555 5555 links to referral information, not a telephone line. Replace `phone` in `config.js` only with the campaign-approved tracking number. Verify that live calls route correctly.
- The campaign's target call, minimum call duration, payout, hours and GEO are dynamic based on the RTB response. No call/concurrency cap is stated. Campaign time zone: EST as supplied; confirm the network's exact daylight-saving handling. This static site does not implement RTB, availability checks, payout logic or call tracking. Obtain the network's approved integration instructions (API or hosted routing) and use a secure backend if required. Never expose secrets in GitHub Pages.
- The campaign accepts Paid Search, SEO and Social, prohibits FB Marketplace and SMS, and restricts brand bidding. Do not publish fake reviews, superlatives or claims of free/discounted contractor work. The required referral disclaimer is the sole consumer-facing use of the word free. No same-day or 24/7 service claims are made. Preserve these rules across ads and landing pages.
- Qualified callers must be homeowners who can decide on new HVAC or air conditioning work within the eligible service area. Do not direct existing customer service, billing or appointment inquiries to the referral line.
- Recommended paid traffic states: AZ, CA, FL, NV, NJ. Texas is not on that recommendation list; confirm actual Lubbock ZIP eligibility and routing through the network before sending traffic. Do not assume that Texas is excluded or approved. Calls can be refused under the merchant's duplicate/duration tracking rules.
- Confirm real provider relationships, coverage, call routing and lead handling. Update the privacy page with actual operator/contact details, call vendor, recording practices if applicable, sharing and retention disclosures, and required consent notices before launch. The supplied privacy text is a starter, not legal advice.
- Verify the network permits this domain and landing page. No live integration, approvals or revenue are promised. The illustration is original SVG artwork, not a photo of a real contractor.

## Files
- `index.html` — homepage
- `ac-repair.html`, `heating-repair.html`, `hvac-installation.html`, `hvac-maintenance.html` — service pages
- `contact.html`, `privacy.html`, `404.html` — referral options, starter privacy information and error page
- `config.js` — shared tracking number configuration; every HTML page includes its own styling, artwork and navigation script. If configuration is absent, the demo number remains displayed.
- `sitemap.xml`, `robots.txt`, `CNAME`, `.nojekyll` — publishing and search setup

To preview locally, open `index.html` in a browser or run `python -m http.server 8000` in this directory, then visit http://localhost:8000. After the custom domain is live, submit `https://hvacrepairlubbocktexas.com/sitemap.xml` in Google Search Console. No search rankings are promised.

Texas licensing resource: https://www.tdlr.texas.gov/verify.htm
