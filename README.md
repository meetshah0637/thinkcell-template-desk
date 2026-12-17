# Template Project Desk (concept prototype)

A customer asks for their branding in think-cell. This desk turns the request into a clear brief, checks the finished template against it, and says whether it is ready to hand over.

**Live prototype:** https://meetshah0637.github.io/thinkcell-template-desk/

**Not an official think-cell product and not affiliated with think-cell.** Built from public information as a working sample for the Working Student Product application. The customer, colors and fonts are made up.

## Why this idea

The job posting for Working Student Product (Solution Consulting) lists turning branding guidelines and source materials into project briefs, and reviewing deliverables for visual consistency before release. Others already check brand compliance (UpSlide Slide Check, Templafy Check, empower, and Microsoft's template check for Copilot). This applies the same idea to the internal handover of a customer's think-cell style file and template.

## What it does

1. **Customer request.** Fill in what the customer gave you. It writes the project brief and lists what is still missing.
2. **Quality check.** Compare the finished template with the brief: brand colors, extra colors, fonts, text contrast (4.5 to 1), requested layouts, chart palette and theme consistency. Each result is Pass, Must fix or Suggestion.
3. **Handover.** Opens when nothing is left to fix. It writes a handover note and shows pain points from public reviews to pass on to Product.

## How it is built

One self contained `index.html`. No build step, no libraries, no API keys. The checks are fixed rules, not AI. In real life the checker would read the template file. Here you type in what you find.

Concept by Meet Shah.
