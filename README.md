# 25 Years of Digital Government Research: dg.o Data and Collaboration Atlas (2000 to 2024)

Data, co-authorship networks and an interactive atlas for the editorial
"25 Years of Digital Government Research: Transforming Public Governance" (Government Information Quarterly, in revision).

- Live atlas: https://cred1747.github.io/dgo_research25/ (mirror: https://chrisreddish.com/dgo-atlas/)
- Repository: https://github.com/Cred1747/dgo_research25
- DOI: [added when the archive is published]
- Version: 1.0 (data frozen November 20, 2026)

## What this covers
811 papers from the International Conference on Digital Government Research (dg.o), 2000 to 2024, from the
DGRL v2.1 dg.o corpus. The DGRL lists 812 entries; one paper appears twice and is counted once.
Every paper has author affiliations and every author has a country.
The co-authorship network includes all 811 papers: 1,537 unique authors, 2,524 authorships and 3,465 co-author links.
Authors come from 59 countries (45 in 2020 to 2024) and 540 institutions.
Topics come from a BERTopic model with 10 topics.

## Folders
| Folder | Contents |
|---|---|
| `data/` | `papers.csv` (one row per paper), `authorships.csv` (one row per author per paper), and two summary tables: `key_numbers_by_phase.csv` and `papers_per_author_by_period.csv` |
| `networks/` | Co-authorship and country networks as GEXF (open in Gephi) and as node and edge CSV files |
| `index.html` | The interactive atlas (served as the live site; also opens from a download in any browser, loads D3 from a CDN) |
| `figures/` | Figure 1 in three versions: two periods; three phases as counts; three phases as a percent of each phase's authors |
| `provenance/` | Every manually collected affiliation with its source URL, source type, date and collector; run manifest |
| `code/` | Two Colab notebooks: `DGRL_Complete_Pipeline_Colab.ipynb`, the topic model run that produced the published topics, and `DGRL_Enrichment_Replication.ipynb`, which rebuilds every other file in this repository with Run all |

To rerun the pipeline, see [HOW_TO_RUN.md](HOW_TO_RUN.md).

## Codebook
Lists of countries, regions and institutions inside one cell are separated by `|`. Countries are ISO 3166-1 alpha-2 codes.

### data/papers.csv
| Column | Meaning |
|---|---|
| paper_id | Row id in the DGRL corpus; links all files |
| year | Conference year |
| title | Paper title (conference name removed where DGRL appended it; one title repeated around a colon corrected) |
| authors_dgrl | Author string as given in the DGRL corpus |
| doi | DOI, when one exists |
| topic_k10, topic_name_k10 | BERTopic topic number and label (10-topic model) |
| countries, n_countries, regions, institutions | Countries, regions and institutions of all authors |
| affiliation_source | Where the paper's affiliations came from: OpenAlex, Crossref + ROR, or a manual lookup (the text after "manual:" names the source) |

### data/authorships.csv
| Column | Meaning |
|---|---|
| author | Author name as listed on this paper |
| author_id | The author's ID: an OpenAlex ID (A...) or, for authors found only by name, `name:surname_initial`. Same as the node Id in the network files; count unique authors with this column, not with names |
| institution, country, country_code | Affiliation at the time of the paper |
| year, paper_title, doi, topic, paper_id | The paper |
| author_position | Order on the paper (1 = first author) |
| co_authors | Other authors on the same paper |
| location_source | Where this author's affiliation came from: OpenAlex, Crossref + ROR, or a manual lookup |

### data/key_numbers_by_phase.csv and data/papers_per_author_by_period.csv
Per historical phase: papers, countries, the share of internationally co-authored papers and regional shares
(fractional counting), all counted from author-level locations as in the paper. Per period: unique authors, papers per
author and authors per paper.

### networks/
- `coauthorship_network_2000_2024.gexf`, `coauthorship_nodes.csv`, `coauthorship_edges.csv`: full network. Nodes are authors
  (country, institution, papers, main_topic, first_year, last_year, first_phase, id_type); edges are co-authorship
  (weight = papers co-written, first_year, last_year). An author's country and institution are the most frequent ones across their papers.
- `coauthorship_network_2000_2005.gexf`, `coauthorship_network_2000_2012.gexf`: cumulative networks for those periods, with paper counts and weights recounted for the period.
- `country_network.gexf`, `country_nodes.csv`, `country_edges.csv`: countries linked when their authors co-wrote a paper. `Weight` = papers; `papers_2000-2005` etc. give counts by period; `same_place` marks same-country collaboration.

## Methods in brief
Topics: each paper's title and abstract were embedded with the sentence model `all-MiniLM-L6-v2` and grouped with BERTopic,
using UMAP and k-means. The elbow method and silhouette scores pointed to 8 to 15 topics; k = 10 was chosen after reading
the topics (see the paper's Methods). A 15-topic model was also fit for comparison and is not used in the results. The authors named each topic from its keywords and papers (Table 2 of the paper). The run that produced the published
topics is `code/DGRL_Complete_Pipeline_Colab.ipynb`, with its outputs; its saved topic files are inputs of the replication notebook.

Affiliations were matched in this order: OpenAlex (by DOI or title), Crossref with ROR matching, then manual
lookup in the ACM Digital Library or the paper's title page. Manual entries are logged in `provenance/` with their sources.
An author with two affiliations is coded by the first one listed. Every OpenAlex institution was compared with the affiliation
line printed in the paper; institutions OpenAlex matched wrongly (for example a misspelled Chinese university matched to a
university in Lebanon) are removed or corrected, and an international organization is placed in the country the paper gives.
Each correction is listed with its reason in the notebook's settings cell. One author listed only as an "Independent scholar" was
coded US because all co-authors were at a US university (noted in the provenance file).
Authors were matched across sources by first initial and full surname, and merged only with supporting evidence
(a shared institution, a shared co-author or a hyphenated surname). Counts use full counting: each author and each
country on a paper counts once, regardless of the number of co-authors.

Country counts follow the paper: each author counts once, at the first affiliation listed (59 countries). The atlas's
findings strip, map and summary numbers use these author-level locations. Only the atlas's region chart and topics by
region use paper-level affiliations, which also count second affiliations; the atlas explains this under
"How the numbers are counted".

## Sources
- DGRL v2.1 dg.o corpus (Digital Government Reference Library)
- OpenAlex (Priem, Piwowar and Orr, 2022)
- Crossref REST API
- Research Organization Registry (ROR) API v2
- DBLP (Ley, 2009)
- ACM Digital Library paper pages (manual lookups)
- Natural Earth 1:110m country outlines (public domain), release v5.1.2

## How to cite
[Authors, in the order the team agrees]. (2026). 25 Years of Digital Government Research: dg.o Data and
Collaboration Atlas (2000 to 2024) (Version 1.0) [Data set]. https://github.com/Cred1747/dgo_research25

## License
- Code (the notebooks in `code/` and the atlas page `index.html`): MIT License, see [LICENSE](LICENSE).
- Data (`data/`, `networks/`, `figures/`, `provenance/`): CC BY 4.0, see [DATA_LICENSE](DATA_LICENSE). Reuse is free with credit; please cite as above and also cite the DGRL.

The data hold bibliographic facts (titles, authors, years, DOIs, affiliations) and our own coding; no abstracts or full text.
