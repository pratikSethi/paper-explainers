# MapReduce sources

## Primary paper

Jeffrey Dean and Sanjay Ghemawat. **MapReduce: Simplified Data Processing on Large Clusters.** Sixth Symposium on Operating System Design and Implementation (OSDI), San Francisco, CA, 2004, pp. 137–150.

- [Google publication page](https://research.google/pubs/mapreduce-simplified-data-processing-on-large-clusters/)
- [Original PDF hosted by Google](https://research.google.com/archive/mapreduce-osdi04.pdf)

The explainer links to Google's PDF rather than redistributing it.

## Prototype coverage

The prototype covers the programming-model example in §2.1–2.2 and the execution overview in §3.1. It also previews fault tolerance and backup tasks from §3.3 and §3.5–3.6.

The lab uses a small invented corpus to make the paper's word-count example visible. It is not a benchmark or a reproduction of the paper's measurements. Its partition function is the sum of a word's character codes modulo two, chosen because it is deterministic and easy to inspect. The paper's default example is `hash(key) mod R`.

Measured claims are attributed to the paper's authors. Conceptual diagrams and simulations are labeled separately.