# Dremel sources

## Primary paper

Sergey Melnik, Andrey Gubarev, Jing Jing Long, Geoffrey Romer, Shiva Shivakumar, Matt Tolton, and Theo Vassilakis. **Dremel: Interactive Analysis of Web-Scale Datasets.** Proceedings of the VLDB Endowment, 3(1), 2010.

- [Google publication page](https://research.google/pubs/dremel-interactive-analysis-of-web-scale-datasets/)
- [Original PDF hosted by Google](https://research.google/pubs/archive/36632.pdf)

The public explainer links to Google's PDF rather than redistributing it. The paper's copyright notice restricts republishing outside the stated personal and classroom permissions.

## Apache Parquet connection

- [Apache parquet-format repository](https://github.com/apache/parquet-format)

Parquet's README states that it uses the record shredding and assembly algorithm described in the Dremel paper. Its format documentation describes definition levels, repetition levels, row groups, column chunks, and pages.

## Coverage

The explainer covers Sections 1–10, acknowledgements, references, and Appendices A–D. Interactive labs use the paper's own sample records and query examples. Experiment results are identified as the authors' measurements. Conceptual diagrams and simulations are labeled separately from measured results.