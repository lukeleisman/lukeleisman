> "…devoted to making [people] brave and dignified and good in a time when they were poor and frightened…"
> <br>&emsp;&nbsp; — John Steinbeck, *East of Eden*

# Dr. Luke Leisman

Hello! I'm an **astronomer, storyteller, and builder, interested in what data and code can do to help us make the world a braver, better, more dignified place.** 
My work ranges from academic professor to non-profit associate director to startup cofounder, but in all these jobs I end up working to turn large amounts of messy and biased data into meaningful results, and then translating complex technical work for non-technical audiences. 

This account holds production code from a company I co-founded, a growing set of Chicago civic-data analyses, and eventually should have years of astronomy pipelines. I always want to know not just what the data is, but the story it's telling, both the lies we need to correct for, and the truth hiding there. 

---

## What's here

**Production code – [blanketbox_public](https://github.com/lukeleisman/blanketbox_public)**
The public slice of ~13k lines running [Blanket Box](https://blanketboxvending.com/): supplier price scraping, a customer-facing price app rebuilt every 30 minutes through GitHub Actions, scheduled restock and sales reports, and a verification script that reconciles vendor exports against our own inventory history. The financial pipeline - receipt OCR across seven supplier formats, bank-feed integration, sales and inventory reports – lives in a private repo (reach out if you'd like to discuss/ collaborate on it).
`Python · GitHub Actions · GitHub Pages · JS`

**Civic data – a line of work I'm building**
Two Chicago transit analyses so far, both on public data, both asking whether an intervention actually did what it was announced to do:

- [chicago-divvy](https://github.com/lukeleisman/chicago-divvy) – Did CTA's $5 Ventra–Divvy credit move bike trips to 'L' stations? Still a work in progress. What I have so far doesn't show a detectable effect, but this is a really small signal to be digging for. This repo should soon have interesting Divvy maps, usage by region, and other breakdowns.
- [cta-buses](https://github.com/lukeleisman/cta-buses) – A work in progress looking at the 2025 Frequent Network rollout. It's tricky to figure out the proper normalization, but certainly very interesting. Initial analysis suggests increased frequency is at least helping ridership on the weekends, but there's lots to do yet.

**Astronomy – not up yet**
Years of Python and IDL: HI survey pipelines, source extraction, custom photometry on ~300 almost-dark galaxies. Cleaning it up for release.

---

## Repositories

**Public**

| Repo | What it is |
|---|---|
| [blanketbox_public](https://github.com/lukeleisman/blanketbox_public) | Public pipelines and live price app for Blanket Box Vending |
| [chicago-divvy](https://github.com/lukeleisman/chicago-divvy) | Divvy × CTA analysis: station-adjacent bike trips, the Ventra pilot, bike infrastructure |
| [cta-buses](https://github.com/lukeleisman/cta-buses) | CTA bus ridership and route analysis, starting with the Frequent Network rollout |
| [lukeleisman.github.io](https://github.com/lukeleisman/lukeleisman.github.io) | My tutoring site, moving to lukeleisman.com – to be replaced here with a data journalism site |
| [github-help](https://github.com/lukeleisman/github-help) | Personal reference notes on git and GitHub workflows |

**Private**

`blanketbox` – the full backend for Blanket Box Vending, and the largest thing I've built. Receipt intake and parsing across supplier formats, bank-feed reconciliation through Plaid, profit-margin and cash-flow analysis, supplier catalog scraping and matching, partnership tax prep, and an automated monthly PDF sales report that drives what we stock and where the machines go. Closed because it runs on live financial and vendor data – happy to walk through the code or the architecture with anyone interested.
`Python · Jupyter · pandas · Plaid · GitHub Actions`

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
- **[lukeleisman.com](https://lukeleisman.com)** – talks, workshops, and teaching.
- **Streets and transit** – Better Streets Chicago, Active Transportation Alliance, and neighborhood organizing in West Humboldt Park for crosswalks and traffic calming on Grand Ave.

I want systems that work for everyone, and a little more dignity and hope in this beautiful and terrifying universe.

---

## Reach out

If you have questions or feedback about any analysis here, or if you'd like to collaborate or use something from a private repo, please reach out! We are better in community. Message me on LinkedIn, or email me at <a href="mailto:&#104;&#101;&#108;&#108;&#111;&#64;&#108;&#117;&#107;&#101;&#108;&#101;&#105;&#115;&#109;&#97;&#110;&#46;&#99;&#111;&#109;">&#104;&#101;&#108;&#108;&#111;&#64;&#108;&#117;&#107;&#101;&#108;&#101;&#105;&#115;&#109;&#97;&#110;&#46;&#99;&#111;&#109;</a>, and I'll get back to you.

[LinkedIn](https://linkedin.com/in/lukeleisman) · [lukeleisman.com](https://lukeleisman.com) · [Galaxy Glasses](https://lukeleisman.substack.com)
