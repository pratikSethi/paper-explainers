# Paper Explainers

Visual, interactive explainers for influential systems papers, published at [pratiksethi.dev/paper-explainers](https://pratiksethi.dev/paper-explainers/).

Each paper is a self-contained static site. There is no framework, build step, analytics, or runtime network dependency.

## Structure

```text
index.html          Landing page
.nojekyll           Serve files directly through GitHub Pages
dremel/
  index.html        Dremel interactive playground
  sources.md        Paper and related-format references
dremel-decade/
  index.html        Dremel retrospective playground
  sources.md        Retrospective paper references
mapreduce/
  index.html        MapReduce execution playground
  sources.md        Paper references
```

## Preview locally

```bash
python3 -m http.server 8080 --bind 127.0.0.1 --directory .
```

Then open `http://127.0.0.1:8080/` in a browser.

## Publishing

The repository is intended for GitHub Pages using **Deploy from a branch**, with `main` and `/ (root)` selected. The site is a project site under the custom domain configured for `pratikSethi.github.io`, so no separate DNS record is required.

## Adding a paper

1. Create a directory named after the paper.
2. Add a self-contained `index.html`.
3. Add a card to the root `index.html`.
4. Record the original paper and any related specifications in `sources.md`.

Keep third-party PDFs out of the public repository unless their license permits redistribution. Link to the publisher's canonical copy instead. Original explanations and code can be licensed separately from the papers they describe.

## Current explainers

- [Dremel: Interactive Analysis of Web-Scale Datasets](https://pratiksethi.dev/paper-explainers/dremel/) — nested columnar storage, repetition and definition levels, record assembly, distributed query execution, and the connection to Apache Parquet.
- [Dremel: A Decade of Interactive SQL Analysis at Web Scale](https://pratiksethi.dev/paper-explainers/dremel-decade/) — the retrospective: disaggregated storage and memory, in situ analysis, serverless execution, Capacitor, and interactive latency. Prototype currently covers disaggregation.
- [MapReduce: Simplified Data Processing on Large Clusters](https://pratiksethi.dev/paper-explainers/mapreduce/): the programming model, execution overview, shuffle, fault tolerance, and backup tasks. Prototype currently covers one word-count execution lab.