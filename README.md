# Voraxis Data: Apify Actors for leads, jobs, AI knowledge and Shopify feeds

## Find the right tool

| I want to… | What I need to start | Open an example |
|---|---|---|
| Check a Shopify Merchant Center price or stock mismatch | One feed, a store hostname and a country | [Check the feed against the store](https://apify.com/andrii_horbach/shopify-markets-feed-qa/examples/shopify-feed-price-stock-check-demo) |
| Check what changed before uploading a Google Shopping feed | Old and new exports for the same country, with matching offer IDs | [Compare feed releases](https://apify.com/andrii_horbach/shopify-markets-feed-qa/examples/compare-google-shopping-feed-releases) |
| Extract public business emails and phones from websites | A list of domains or a Google Maps dataset | [Find contacts from a website list](https://apify.com/andrii_horbach/website-contact-extractor/examples/find-emails-from-website-list) |
| Get jobs from Greenhouse, Lever or Ashby | A role and country, or specific ATS boards | [Find remote engineering jobs](https://apify.com/andrii_horbach/ats-jobs-scraper/examples/remote-engineering-jobs-germany) |
| Find companies hiring for a specific role | A job title and country | [Find companies hiring data engineers](https://apify.com/andrii_horbach/hiring-leads-intelligence/examples/companies-hiring-data-engineers-us) |
| Convert documentation to Markdown and RAG chunks | A public documentation URL | [Turn docs into source-linked chunks](https://apify.com/andrii_horbach/website-ai-knowledge-crawler/examples/docs-site-to-rag-chunks) |

**First run:** Open the closest example to review the setup. Check the Actor’s current pricing on Apify before running it. Sign in, start with a small sample, and check the output before scaling up. Opening an example does not start a run.

**Shopify tip:** If the page price looks right but Merchant Center reports a mismatch, check the exact offer link and variant for the same market and currency. Use the store audit for that task. The separate release comparison shows changes between exports; in its synthetic example, one item disappears and another goes from €49 in stock to €69 out of stock.


Five ready-to-run data tools on [Apify Store](https://apify.com/andrii_horbach) by Voraxis Data, a solo developer from Ukraine. Each one runs in the cloud, needs no code, and charges only for useful results. Results export as JSON, CSV or Excel, or go to Google Sheets, Make, Zapier, n8n or the Apify API.

This repository is a catalog. It holds no source code: run the tools on Apify.

| Tool | For whom | You give it | You get | Price |
|---|---|---|---|---|
| [Website Contact Extractor](https://apify.com/andrii_horbach/website-contact-extractor) | Lead generation, sales, CRM enrichment | A list of websites or Google Maps results | Emails, phones, social profiles per domain | $1 per 1,000 sites with contacts |
| [ATS Jobs Scraper](https://apify.com/andrii_horbach/ats-jobs-scraper) | Job boards, recruiters, job-market research | Job title, country, remote or a list of boards | Jobs from 17,000+ Greenhouse, Lever, Ashby, Workable, Recruitee and Personio boards | $2 per 1,000 jobs |
| [Hiring Companies with Contacts](https://apify.com/andrii_horbach/hiring-leads-intelligence) | Recruiting agencies, B2B sales and SDR teams | Job titles and countries | Companies hiring now, with emails, phones, decision makers and a lead score | $15 per 1,000 companies with contacts |
| [Website AI Knowledge Crawler](https://apify.com/andrii_horbach/website-ai-knowledge-crawler) | RAG pipelines, AI assistants, content audits | Website or docs URLs | Clean Markdown and RAG chunks with token counts | $1.50 per 1,000 useful pages |
| [Shopify Feed QA](https://apify.com/andrii_horbach/shopify-markets-feed-qa) | Shopify Markets merchants and feed agencies | Store address, country and Google Shopping feed | Offers whose price or stock differs from the store, with evidence | $5 per 1,000 checked offers |

## Website Contact Extractor

Find public business emails, phone numbers and social profiles on company websites, or enrich Google Maps leads with contacts from the businesses' own sites.

- **Best for:** lead generation, sales prospecting and CRM enrichment.
- **You give it:** domains or URLs, a CSV, JSON, a Google Sheet, or an Apify dataset such as Google Maps Scraper output.
- **You get:** one row per website with published business emails, phone numbers with type, social profiles, the contact page and the source URL of the main email and phone. Company leaders are optional.
- **Price:** $1 per 1,000 websites with contacts ($0.001 each). Websites without contacts are free.
- **Not for:** guessing personal emails, verifying inbox deliverability, or sites that show contacts only after running JavaScript.
- **Store page:** https://apify.com/andrii_horbach/website-contact-extractor
- **Live examples:** [Find business emails and phones from a list of websites](https://apify.com/andrii_horbach/website-contact-extractor/examples/find-emails-from-website-list) · [Build a B2B sales lead list with emails and company leaders](https://apify.com/andrii_horbach/website-contact-extractor/examples/b2b-sales-leads-with-company-leaders)

## ATS Jobs Scraper

A Greenhouse, Lever and Ashby jobs scraper in one tool. It reads published vacancies straight from company career pages, so you get jobs before they reach the big job boards.

- **Best for:** job boards, recruiters, job-market research, and anyone who needs a jobs API or a scheduled feed of new vacancies.
- **You give it:** a job title, countries and a workplace type, or your own list of Greenhouse, Lever, Ashby, Workable, Recruitee or Personio boards.
- **You get:** one row per job with title, company, category, seniority, locations, country, remote or hybrid, skills, published salary and the original job link.
- **Price:** $2 per 1,000 jobs ($0.002 each). Filtered and empty results are free.
- **Not for:** LinkedIn, Indeed, Glassdoor, Workday or SmartRecruiters jobs.
- **Store page:** https://apify.com/andrii_horbach/ats-jobs-scraper
- **Live examples:** [Remote engineering jobs in Germany](https://apify.com/andrii_horbach/ats-jobs-scraper/examples/remote-engineering-jobs-germany) · [Product manager jobs in the US with published salaries](https://apify.com/andrii_horbach/ats-jobs-scraper/examples/product-manager-jobs-us-with-salary)

Not affiliated with Greenhouse, Lever, Ashby, Workable, Recruitee or Personio.

## Hiring Companies with Contacts

Find companies that are hiring for the roles you sell to, scored by how strongly they are hiring right now.

- **Best for:** recruiting and staffing agencies, B2B sales and SDR teams, outsourcing firms and HR-tech vendors.
- **You give it:** the job titles you care about and the countries, or your own list of target companies.
- **You get:** one row per hiring company with website, published emails, phones, social profiles, decision makers named on its site, a 0-100 lead score with reasons, hard-to-fill and reposted roles, and a first line for outreach.
- **Price:** $15 per 1,000 companies with contacts on the free Apify plan, down to $10.50 on paid plans. Companies without contacts are free.
- **Not for:** LinkedIn, Indeed or Glassdoor data, or personal emails a company does not publish.
- **Store page:** https://apify.com/andrii_horbach/hiring-leads-intelligence
- **Live examples:** [Companies hiring data engineers in the US](https://apify.com/andrii_horbach/hiring-leads-intelligence/examples/companies-hiring-data-engineers-us) · [Recruiter leads: UK firms with hard-to-fill software roles](https://apify.com/andrii_horbach/hiring-leads-intelligence/examples/recruiting-agency-leads-uk-software) · [B2B sales leads: US companies hiring account executives](https://apify.com/andrii_horbach/hiring-leads-intelligence/examples/b2b-sales-leads-hiring-account-executives)

## Website AI Knowledge Crawler

Turn any public website or docs site into clean Markdown, plain text and source-linked RAG chunks.

- **Best for:** building a knowledge base or RAG pipeline, feeding an AI assistant or chatbot, and content or SEO audits.
- **You give it:** one or more website URLs, sitemaps, or a list of pages.
- **You get:** one row per useful page with clean Markdown, plain text, title, metadata, a 0-100 quality score and, in RAG mode, chunks with heading path, source URL and token count, ready for LangChain, LlamaIndex, Pinecone, Qdrant, Weaviate or pgvector.
- **Price:** $1.50 per 1,000 useful pages ($0.0015 each). Failed, blocked, empty and duplicate pages are free.
- **Not for:** pages that build their text with JavaScript, logins or CAPTCHAs.
- **Store page:** https://apify.com/andrii_horbach/website-ai-knowledge-crawler
- **Live examples:** [Turn a documentation site into RAG chunks](https://apify.com/andrii_horbach/website-ai-knowledge-crawler/examples/docs-site-to-rag-chunks) · [Convert a website to clean Markdown for an LLM](https://apify.com/andrii_horbach/website-ai-knowledge-crawler/examples/website-to-markdown-for-llm)

## Shopify Feed QA

Find the offers in your Google Shopping feed whose price or stock does not match what your Shopify store shows in that country, before Merchant Center flags them.

- **Best for:** Shopify merchants who sell in several countries with Shopify Markets, and agencies that manage their Google Shopping feeds.
- **You give it:** your store address, the country to check and your feed (URL or pasted XML, CSV or TSV).
- **You get:** one row per offer marked match, mismatch or unconfirmed, with the feed value, the store value and the evidence, plus a fix list, CSV and an HTML report.
- **Price:** $5 per 1,000 checked offers ($0.005 each). Unconfirmed offers and the offline demo are free.
- **Not for:** changing your store, feed or Merchant Center. It only reads.
- **Store page:** https://apify.com/andrii_horbach/shopify-markets-feed-qa
- **Live example:** [Check Google Shopping feed prices against your Shopify store](https://apify.com/andrii_horbach/shopify-markets-feed-qa/examples/shopify-feed-price-stock-check-demo)

Not affiliated with Shopify or Google.

## FAQ

**How do I find business emails from a list of websites?**
Paste the websites into Website Contact Extractor. You get one row per domain with the published emails, phones and social profiles, and pay $0.001 only for sites where contacts were found.

**Is there an API for Greenhouse, Lever and Ashby jobs?**
ATS Jobs Scraper searches 17,000+ company boards on Greenhouse, Lever, Ashby, Workable, Recruitee and Personio and returns jobs as JSON or CSV, through the Apify API or on a schedule. It costs $2 per 1,000 jobs.

**How can I find companies that are hiring right now, with contact details?**
Hiring Companies with Contacts takes a job title and a country and returns companies hiring for it, with website, published emails, phones and decision makers, scored by hiring intent.

**How do I turn a website into Markdown or RAG chunks for an LLM?**
Website AI Knowledge Crawler crawls the site and returns clean Markdown and chunks with token counts, ready for a vector database. You pay $1.50 per 1,000 useful pages.

**How do I fix price mismatches between my Shopify store and Google Merchant Center?**
Shopify Feed QA compares each offer in your Google Shopping feed with your store page for the chosen country and lists the mismatches with evidence and a fix list.

**Do I need to write code or run servers?**
No. All five tools run on Apify. You fill a form or call the API, and Apify bills you per result.

**Where is the source code?**
The tools run on Apify and their source is not public. This repository is a catalog with links.

## Contact

Questions or a missing feature: open an issue on the Actor's Store page (Issues tab) or in this repository.

All tools: https://apify.com/andrii_horbach
