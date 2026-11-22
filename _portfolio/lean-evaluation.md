---
title: "Do language models understand misleading Lean theorems?"
collection: portfolio
date: 2026-06-15
excerpt: "A four-model experiment separating predictions about Lean compilation from explanations of mathematical meaning."
---

I adapted James Hanson’s collection of formally true but misleading Lean theorems into an evaluation for language models. Each model saw a snippet without explanatory comments in two independent conversations. One prompt asked whether the code compiled. The other asked what the theorem meant.

The first run produced 360 responses, including 180 explanations graded by hand. The tasks exposed different failure modes. One model frequently recognized the misleading mathematics while predicting that valid code would fail to compile.

[Study design, results and attribution](https://github.com/Conair94/junk-theorems-in-lean)
