> "…devoted to making [people] brave and dignified and good in a time when they were poor and frightened…"
> <br>&emsp;&nbsp; — John Steinbeck, *East of Eden*

# Dr. Luke Leisman

Hello! I'm an **astronomer, storyteller, and builder, interested in using data and code to make the world a braver, better, more dignified place.** 

My work ranges from academic professor to non-profit associate director to startup cofounder, but in all these jobs I've worked to turn large amounts of messy and biased data into meaningful results, and then translating complex technical work for non-technical audiences. I always want to know not just what the data is, but the story it's telling, both the lies we need to correct for, and the truth hiding there. 

This account holds backend code from a company I co-founded, a live Chicago City Council dashboard and a growing set of Chicago civic-data analyses, and eventually should have years of astronomy pipelines. 

---

## What's here

**Production code – [blanketbox_public](https://github.com/lukeleisman/blanketbox_public)**
The public slice of ~13k lines running [Blanket Box](https://blanketboxvending.com/): supplier price scraping, a customer-facing price app rebuilt every 30 minutes through GitHub Actions, scheduled restock and sales reports, and a verification script that reconciles vendor exports against our own inventory history. The financial pipeline - receipt OCR across seven supplier formats, bank-feed integration, sales and inventory reports – lives in a private repo (reach out if you'd like to discuss/ collaborate on it).
`Python · GitHub Actions · GitHub Pages · JS`

**Civic data – [Chicago City Council dashboard](https://lukeleisman.com/chicago-city-council/)** ([chicago_council](https://github.com/lukeleisman/chicago_council))
An interactive map of the 2023–2027 council giving a view into each ward, alderperson, and how they vote. Pulling data from the City Clerk's eLMS API, it maps each alder's vote on split roll calls, alder information (including absences and time on council), and also includes ward overlays (e.g. community areas, schools, parks, L lines, etc.). It is refreshed automatically twice a week through GitHub Actions, and cross-checked against DataMade's council scrapers.
`Python · pandas · geopandas · JavaScript · GitHub Actions · GitHub Pages`

**Civic data – [Chicago 2027 candidates](https://lukeleisman.com/chicago-2027-candidates/)** ([election_candidate_info](https://github.com/lukeleisman/election_candidate_info))
Who's running in Chicago's February 2027 municipal election (Mayor, Clerk, Treasurer, all 50 wards, and the Police District Councils), built from the Board of Elections' filing reports. It tracks who is still on the ballot and where each campaign's money comes from, using Illinois State Board of Elections filings. Refreshed automatically through GitHub Actions.
`Python · pandas · JavaScript · GitHub Actions · GitHub Pages`

**Civic data – more Chicago analyses**
I'm currently working on two analyses of Chicago data, with hopefully more to come in the future.

- [cta-buses](https://github.com/lukeleisman/cta-buses) – This repository explores CTA bus ridership and service, understanding the available data and trends. More specifically, I would like to understand the extent to which the 2025 Frequent Network rollout lived up to its promises, and if it has had any impact on ridership. Establishing a causal relationship is likely impossible, but my hope is we can put some interesting constraints. Of course, it's tricky to figure out the proper normalization. A vibe coded initial analysis had some hints that increased frequency is at least helping ridership on the weekends, but we'll see if it stands to more rigorous analysis. **Status:** In progress. 
- [chicago-divvy](https://github.com/lukeleisman/chicago-divvy) – This repository explores what Divvy ridership look like in the city, and then attempts to answer a specific question: Did CTA's $5 Ventra–Divvy credit move bike trips to 'L' stations? Still a work in progress. What I have so far doesn't show a detectable effect, but this is a really small signal to be digging for. This repo should soon have interesting Divvy maps, usage by region, and other breakdowns. **Status:** In progress.


**Astronomy – not up yet**
Years of Python and IDL: HI survey pipelines, source extraction, custom photometry on ~300 almost-dark galaxies. Cleaning it up for release.

---

## Repositories

**Public**

| Repo | What it is |
|---|---|
| [blanketbox_public](https://github.com/lukeleisman/blanketbox_public) | Public pipelines and live price app for Blanket Box Vending |
| [chicago_council](https://github.com/lukeleisman/chicago_council) | Chicago City Council dashboard: ward map, alder info, and roll-call votes |
| [election_candidate_info](https://github.com/lukeleisman/election_candidate_info) | Chicago 2027 election: candidates, ballot status, and campaign funding |
| [chicago-divvy](https://github.com/lukeleisman/chicago-divvy) | Divvy × CTA analysis: station-adjacent bike trips, the Ventra pilot, bike infrastructure |
| [cta-buses](https://github.com/lukeleisman/cta-buses) | CTA bus ridership and route analysis, starting with the Frequent Network rollout |
| [lukeleisman.github.io](https://github.com/lukeleisman/lukeleisman.github.io) | My old tutoring site, now superseded by [lukeleisman.com](https://lukeleisman.com) |
| [github-help](https://github.com/lukeleisman/github-help) | Personal reference notes on git and GitHub workflows |

**Private**

`blanketbox` – the full backend for Blanket Box Vending, and the largest thing I've built. Receipt intake and parsing across supplier formats, bank-feed reconciliation through Plaid, profit-margin and cash-flow analysis, supplier catalog scraping and matching, partnership tax prep, and an automated monthly PDF sales report that drives what we stock and where the machines go. Closed because it runs on live financial and vendor data – happy to walk through the code or the architecture with anyone interested.
`Python · Jupyter · pandas · Plaid · GitHub Actions`

Other private repos include several works in progress, such as a rent-vs-buy housing model that runs different Chicago options across thousands of sampled economic futures. My private repos also contain the source for lukeleisman.com (which includes a Python site generator, custom templates and themes, and GitHub Actions deployment over FTPS to my web host, with a staging site for review).

---

## Toolkit

**Expert:** Python · pandas, numpy, scipy, matplotlib/seaborn · geopandas · scikit-learn, statsmodels · git, GitHub Actions

**Comfortable:** SQL · Jupyter · bash · REST APIs · Anthropic API and OCR pipelines · pytest

**Familiar:** JavaScript · R · IDL (astronomy specific language I learned first) · WordPress, PHP maintenance

---

## Beyond the code

I'm interested in understanding the world along with others, and love breaking down complexity so we all see a little better. In addition to significant teaching experience as a professor, I enjoy giving public talks – 40+ so far, in libraries, universities, correctional facilities, and elsewhere – and workshops. Some of my most active projects right now:

- **[Banjo Astro After Dark](https://banjoastroafterdark.com)** – songwriters and astronomers on the same Chicago stage, 50–70 people a night, plus songwriting workshops on wonder and meaning in the universe. I co-organize, present, and play.
- **[Galaxy Glasses](https://lukeleisman.substack.com)** – essays every other week on science and meaning, for people who don't read papers.
- **[lukeleisman.com](https://lukeleisman.com)** – recently rebuilt from scratch: talks and events, workshops and classes, writing, and the [Chicago City Council dashboard](https://lukeleisman.com/chicago-city-council/).
- **Streets and transit** – Better Streets Chicago, Active Transportation Alliance, and neighborhood organizing in West Humboldt Park for crosswalks and traffic calming on Grand Ave.

I want systems that work for everyone, and a little more dignity and hope in this beautiful and terrifying universe.

---

## Reach out

If you have questions or feedback about any analysis here, or if you'd like to collaborate or use something from a private repo, please reach out! We are better in community. Message me on LinkedIn, or email me at <a href="mailto:&#104;&#101;&#108;&#108;&#111;&#64;&#108;&#117;&#107;&#101;&#108;&#101;&#105;&#115;&#109;&#97;&#110;&#46;&#99;&#111;&#109;">&#104;&#101;&#108;&#108;&#111;&#64;&#108;&#117;&#107;&#101;&#108;&#101;&#105;&#115;&#109;&#97;&#110;&#46;&#99;&#111;&#109;</a>, and I'll get back to you.

[LinkedIn](https://linkedin.com/in/lukeleisman) · [lukeleisman.com](https://lukeleisman.com) · [Galaxy Glasses](https://lukeleisman.substack.com)
