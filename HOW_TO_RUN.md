# How to run the dg.o pipeline

This guide is for workshop participants. It takes about 15 minutes, most of it waiting for Colab.

## What you need
- A Google account (for Google Colab and Google Drive).
- The project folder `DGO_25_Years_Data` in your Google Drive, with its `inputs/` folder and the saved
  API responses (`api_cache.json`, `ror_affiliation_cache.json`, `dblp/dblp_dgo_records.json`). Your instructor shares it.
  The notebook's first cell lists every input file and where it came from.
- No API key. A replication run reads the saved API responses, so it gives the same results as the published run.

## Run it
1. Open `code/DGRL_Enrichment_Replication.ipynb` in Google Colab (File > Upload notebook, or open it from GitHub).
2. In the **Settings** cell:
   - set `EMAIL` to your own email address (it is sent to Crossref and OpenAlex as a polite contact);
   - if the project folder is not at `MyDrive/DGO_25_Years_Data`, change `REV` to where it is.
   Leave `REFRESH_API = False`.
3. Choose Runtime > Run all. When asked, allow access to Google Drive.
4. Wait until the last cell, **Final check**, prints "All checks passed".

## What you get
Every output is written to the project folder on Drive:
- `dgrl_master.csv` and `authorships.csv`: the enriched papers and one row per author per paper;
- `gephi/`: the co-authorship, country and institution networks (open the `.gexf` files in Gephi), the world maps and the atlas
  (`country_collaboration_map.html`, open it in any browser);
- `figures/`: Figure 1, Table 1 and the summary tables;
- `repo_export/`: the files published on GitHub, in the same folders;
- `run_manifest.json`: package versions, checksums and headline numbers of your run.

## Reading the notebook
Each step starts with a short note: **What** it does and **Why**. A few things worth knowing:
- All file names are in the Settings cell (`FILES`); cells use `fpath('name')` to find them.
- All human judgments (corrected titles, author pairs merged by hand, the historical phases) are in the Settings cell, with reasons.
- Functions used by several steps (regions, phase labels, name matching) are in the **Shared helpers** cell.
- Run the cells in order. If you change something, run all the cells after it too.

## If something goes wrong
- **"... not found" in Step 5b:** Drive has not finished syncing a file. Choose Runtime > Disconnect and delete runtime, then Run all again.
- **"Note: pandas ... is installed; the published results were made with ...":** Colab has newer packages than the published run. Usually harmless; the Final check tells you whether any number changed.
- **"... API requests were not in the saved cache and were fetched live":** a request was missing from the saved responses and was fetched from the live API. Results can then differ. Set `ON_CACHE_MISS = 'stop'` in Settings to find which request it was.
- **The Final check fails:** its table shows which number changed. Do not use the outputs until you know why; ask your instructor.

## Going further
- `REFRESH_API = True` fetches fresh data from OpenAlex, Crossref, ROR and Semantic Scholar. It needs an OpenAlex API key in Colab
  secrets (key icon in the left bar, name `OPENALEX_API_KEY`; never paste a key into a cell), takes much longer, and will not
  reproduce the published numbers, because the sources keep changing.
- To try a different rule, change it in Settings or in a step, run all, and read the Final check to see what moved.

## Doing a study like this with your own papers
This notebook and the atlas are built for the dg.o corpus and are not meant to take other data. The way the data is
organized does carry over to any study of who writes with whom. If you collect your own papers, these habits will save you
most of the trouble we had.

1. **Keep two tables.** One row per paper (year, title, DOI, topic) and one row per author per paper (author, position,
   institution, country). Everything else, including networks, maps and counts, can be built from these two.
   See `data/papers.csv` and `data/authorships.csv`.
2. **Give every author a stable ID, and count IDs, not names.** The same person appears as "Luis F. Luna-Reyes" and
   "L. Luna-Reyes", and two different people can share a name. Use a database ID where one exists (OpenAlex, ORCID) and a
   clear rule where it does not. Merge two names only with evidence, such as a shared institution or co-author, and keep a
   list of every merge. See the `author_id` column and Step 10.
3. **Record the affiliation at the time of the paper,** not where the author works today, with one institution and one
   country per author per paper. Decide in advance what to do with two affiliations (we use the first one listed).
4. **Record where every value came from:** which API, which manual lookup (with the URL and date), or which decision.
   See `provenance/`. Write each judgment down where it is made, with its reason, as the Settings cell does.
5. **Save the raw API responses.** Sources change over time; with the responses saved, anyone can rerun your work and get
   the same numbers.
6. **Check your published numbers automatically.** End the analysis with a cell that recomputes every number you report
   and compares it with the published value, like our Final check.
7. **Say how you count.** For example, full counting (each author and country on a paper counts once) or fractional
   counting (a paper's credit is split among its authors). The two give different answers.

To explore your own networks, save them as GEXF or as node and edge CSV files and open them in
[Gephi](https://gephi.org); you do not need this atlas for that.
