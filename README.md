# AI Supply Chain Dataset

The data behind the documentary **“From Dirt to Intelligence”** by Abdita Rerum
([youtube.com/@AbditaRerum](https://www.youtube.com/@AbditaRerum)): a hand-curated map of the physical supply
chain behind AI, from mines to models.

- **284 companies** in 16 segments: mining and materials, fab equipment, foundries, memory, packaging,
  networking, servers, power and cooling, data centers, clouds, AI labs.
- **525 supplier relationships** between them. Every one carries a label that says how well it can be proven.
- **13 chokepoints**: places where one company, one country or one material decides whether the machine runs.
- **Every key number the film shows on screen**, with its label and its source.
- **Credits** for the music, sounds, photos and map data the film uses under licences that ask for attribution.

It is a snapshot of late 2026, and it is a list we could map by hand, not a census.

## Files

| File | Contents |
|---|---|
| [`dataset/AI_supply_chain_dataset_v1.0.pdf`](dataset/AI_supply_chain_dataset_v1.0.pdf) | The whole dataset as a readable document (36 pages): chokepoints, numbers on screen, companies, relationships, credits |
| [`dataset/AI_supply_chain_dataset_v1.0.xlsx`](dataset/AI_supply_chain_dataset_v1.0.xlsx) | The same tables as a spreadsheet, plus the wider atlas (about 1,200 companies, a sample, labelled ESTIMATE throughout) |

An interactive version of the map is in preparation and will be published in this repository.

## The labels

| Label | Relationships | Meaning |
|---|---:|---|
| **VERIFIED** | 124 | A primary source names the pair: a company report, filing, press release, official supplier list or government document. |
| **REPORTS** | 82 | The press or an analyst names the pair. |
| **ESTIMATE** | 319 | Analysis, not a document. 77 rest on industry-level evidence (the supplier makes this input and the customer is known to buy it); 242 are inferred from the roles of both companies. No pair-level source was found for either kind. |

So 206 of the 525 relationships are documented pair by pair, and 319 are our reading of how the industry works.
Numbers shown in the film use the same labels, plus **COMPUTED** for our own arithmetic.

## What it is not

- **Not a census.** The true number of companies in this chain is unknown. Follow every supplier's supplier and
  you pass ten thousand; ASML alone lists about 5,100 suppliers.
- **Not money.** A relationship's weight (1–3) is how much the chain leans on it structurally. That ZEISS supplies
  optics to ASML is documented; what each optic costs is not.
- **Not plants.** Locations are mostly company headquarters, which are often far from where the work is done.
- **Not current after its date.** Listings, owners and names change quickly. Each listing shows the month it was
  last checked.

## Licence

The dataset (companies, relationships, labels, chokepoints and the tables of numbers) is published under
**CC BY 4.0**, see [`LICENSE-DATA.md`](LICENSE-DATA.md). If you reuse a relationship, keep its label.

The film itself, and the third-party music, footage and images credited in the document, are not covered by
this licence.

## Corrections

If something is wrong, please open an issue and include a source. Useful corrections look like this:

- a relationship that a primary source documents, so that its label can move up;
- a relationship that has ended, or never existed;
- a company that was renamed, acquired or listed;
- a number on screen with a better source.

Corrections are versioned in [`CHANGELOG.md`](CHANGELOG.md).
