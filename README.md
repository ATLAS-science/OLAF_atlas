# OLAF Authors Atlas

**Open the atlas: https://atlas-science.github.io/OLAF_atlas/**

A map of the people of **OLAF, the International Workshop on Overlay Architectures for FPGAs**: a workshop on overlays: a second, simpler machine laid over an FPGA, so that programs can be loaded in seconds instead of hours.

- Every circle is a person who took part in OLAF.
- A line joins two people who wrote a paper together. A thicker line means more joint papers.

Click a circle to see what the person did at OLAF.
Type a name or a word of a title in the search box.

## A workshop with several hosts

OLAF has its own organizers. The first OLAF met on its own at the University of California, Berkeley, in 2013; the next two met with ISFPGA in 2016 and 2017.

| Host | Conference | Years |
|---|---|---|
| ISFPGA | The ACM/SIGDA International Symposium on Field-Programmable Gate Arrays | 2016, 2017 |

## Where the data come from

- The programme: the workshop pages (https://olaf.eecs.berkeley.edu/) and its proceedings on arXiv (https://arxiv.org/abs/1605.08149, https://arxiv.org/abs/1704.08802). Each file in `data/programs/` names its source.
- The people are matched with [dblp](https://dblp.org/), which gives every author an id of their own. A name that
  fits no single person in dblp is written as printed.
- **Not complete yet**: the programme of the first workshop (2013).

## Files

| File | What it is |
|---|---|
| `data/sources/editions.tsv` | one row per edition: year, own number, host, dates, place, page |
| `data/sources/items.tsv` | one row per paper or talk: year, kind, title, people (with their dblp ids), source |
| `data/programs/*.txt` | the programme of each year, written by `tools/import_items.py` |
| `data/workshops.yaml` | the list of editions, written by `tools/import_items.py` |
| `data/people.yaml` | our own decisions about people, and the dblp ids |
| `docs/` | the web page (GitHub Pages) |

Build: `python3 tools/import_items.py && python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
The tools and the page are the same in every conference atlas: see [CONFERENCE-ATLAS.md](CONFERENCE-ATLAS.md).

Corrections are welcome: use the button "Suggestions & corrections" on the atlas page.
