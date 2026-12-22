# Contributing to Awesome NSW Open Data

Thanks for helping make NSW data easier to find and use.

## Fix a link or a detail

Government links break often, so fixes are especially useful. Open a pull request, or open an issue with:

- the broken link and the section it is in
- what is wrong
- a replacement link, if you found one

## Add a dataset

1. Fork the repo and create a branch.
2. Add a row to the section of `README.md` that fits best.
3. Open a pull request that says what the dataset contains and why it is useful.

Every dataset table uses the same four columns:

```markdown
| Dataset | What you get | Format | Updates |
|---|---|---|---|
| [Dataset name](https://example.nsw.gov.au/dataset) | What each record tells you, and the period covered | CSV | Monthly |
```

Add a label where it applies:

| Label | Where it goes | Meaning |
|---|---|---|
| 🔑 | After the format | Needs a free API key |
| 🌐 | After the format | View or search online only, with no bulk download |
| ⚠️ | After the name | Old, partial or restricted. Explain why in the description |

If the data is only published as a PDF, add it to "Stuck in PDFs" instead.

## What belongs here

- Data from NSW Government agencies, councils, statutory authorities and independent bodies
- National datasets that are useful for NSW, such as ABS regional data
- Community projects that make NSW Government data easier to use

## What doesn't

- Paid or subscription-only sources
- Data that needs ethics approval or a formal agreement to access
- Opinions on government policy

## Style

- Use Australian English and plain words.
- Say what the data is, not how exciting it is.
- Keep each description to one or two short sentences.
- Explain acronyms the first time you use them.
- Link to the dataset's own page rather than a search result or home page.
- Open the link before you submit it. Some portals send a renamed dataset to a general listing page instead of showing an error.

## Code of conduct

Be respectful and constructive. This is a data catalogue, not a political forum.
