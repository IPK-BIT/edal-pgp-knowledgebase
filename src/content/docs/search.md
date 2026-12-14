---
title: e!DAL-PGP Search
description: How to find datasets and files in the e!DAL-PGP repository with keywords, filters and the advanced search.
lastUpdated: 2026-12-14
---

On the e!DAL-PGP [search page](https://edal-pgp-web.ipk-gatersleben.de/search) you can find published datasets and the files they contain.

![The e!DAL-PGP search page with the search bar, the collapsed advanced search, the filters on the left and the dataset results on the right](@images/pgp-repository/search1.png)

## Keyword search

Type one or more words into the search bar (e.g. `barley`) and press **Search** or the enter key.

- Each word becomes its own keyword, and a result has to match **all** of them.
- To search for an exact phrase, put it in double quotes, e.g. `"gene annotation"`.
- Keywords are searched in all metadata fields (title, creator, contributor, subject, description, …).

Every keyword, filter and condition you add is shown as a chip below the search bar, e.g. `Keyword: barley`. Click the **✕** on a chip to remove it, or **Clear all** to start over.

![A keyword search for "barley mascher": both words appear as keyword chips below the search bar and the results are narrowed to 33 datasets](@images/pgp-repository/search2.png)

## Datasets and files

Use the tabs above the results to choose what you want to find:

- **Datasets** shows published datasets with their title, year, type and DOI.
- **Files** shows single files with their name, file type, size and year, and the dataset they belong to. The **File page** link opens the file directly. A file search can take a few seconds; you can stop it with **Cancel**.

Next to **Search in** you can choose where the keywords are searched:

- **Metadata** (default) searches the metadata of the datasets.
- **Content** searches inside the files. It is only available on the **Files** tab, and only a few files have indexed content, so expect few hits. For each file found, a short text excerpt with the matching words highlighted is shown.

![The Files tab with a content search for "Morex": each file shows its name, type, size, year, a File page link, an excerpt with the highlighted match and the dataset it belongs to](@images/pgp-repository/search5.png)

## Filters

The **Filters** panel (left of the results; on small screens behind the **Filters** button) lists values from the current results, grouped by category:

- **Creator**, **Contributor** and **Subject** for datasets and files
- **Filetype** for files only
- **Title** and **Description** under **Advanced filters**

The number next to each value tells you how many results it has. Tick a value to add it as a filter. It then appears as a chip below the search bar, e.g. `Creator: Martin Mascher`. If you select several values, a result has to match all of them. Each list first shows the ten most frequent values; **Show more** reveals more of them, and long lists have a box to filter the values by name.

![The filters Subject "barley", Creator "Martin Mascher" and Contributor "Nils Stein" are selected and shown as chips below the search bar; 7 datasets match](@images/pgp-repository/search4.png)

## Advanced search

Open **Advanced search** above the results (on small screens, the **Advanced search** button) to narrow the search with conditions on single fields. These conditions apply in addition to the keywords and filters.

Click **Add row** for each condition (up to ten) and set:

- **Field**: *All fields*, *Title*, *Creator*, *Contributor*, *Subject*, *Description* or *Start year*. On the **Files** tab also *File type* and *Content*.
- **Match**:
  - *must match*: the result has to contain the term.
  - *must not match*: the result must not contain the term.
  - *any of*: all "any of" rows form one group, and at least one of them has to match.
- **Term**: a word, or several words for an exact phrase. `barl*` is a wildcard. For *Start year*, enter a year (`2020`) or a range (`2015-2020`).
- **Fuzzy**: also finds similar spellings. Not available for phrases, wildcards and years.

While you edit, the builder counts how many results the conditions would give and marks rows it cannot understand. Click **Apply** to run the search. Each condition then appears as a chip, e.g. `Title: Barley (fuzzy)` or `NOT Subject: wheat`.

![The advanced search with two rows, a fuzzy search for "Barley" in the title and "Mascher" as creator; the builder shows that 17 datasets would match](@images/pgp-repository/search3.png)

## Results

The line above the results shows how many datasets or files were found and which page you are on. Use **Per page** to show 10, 20, 50 or 100 results at a time, and the arrows or page numbers above and below the list to move between pages.

Click a DOI to open the dataset's landing page with its citation, files and metadata.

:::tip
The current search, including keywords, filters, conditions and page, is stored in the address of the page. You can bookmark it or send the link to colleagues.
:::
