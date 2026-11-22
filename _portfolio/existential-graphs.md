---
title: "Searching for finite triangle-free graphs"
excerpt: "A C enumeration pipeline and a BigQuery catalog for finding small graphs with prescribed extension properties."
collection: portfolio
date: 2025-12-31
---

I study finite graphs that share local properties with the infinite generic triangle-free graph. In one search, a candidate must supply a vertex with a prescribed pattern of neighbors and non-neighbors among a small set of existing vertices, while remaining triangle-free.

I implemented graph generation and exhaustive search in C, ran the search on Google Cloud, and cataloged results in BigQuery. The experiments investigate which small examples satisfy the extension conditions and can be compared with known families.

[Search code and mathematical background](https://github.com/Conair94/Triangle-free-finite-random-graphs)
