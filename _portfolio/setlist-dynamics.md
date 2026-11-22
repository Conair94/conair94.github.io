---
title: "Grateful Dead Setlist Dynamics"
collection: portfolio
date: 2026-11-18
excerpt: "A study of next-song prediction across 1,967 Grateful Dead concerts, accepted for presentation at the Southwest Popular/American Culture Association conference."
---

How much can knowing the previous song tell us about what the band plays next? In the training period, “Space” accounted for about 0.6% of next events overall, but followed “Drums” about 14% of the time. In later validation shows, that transition occurred in 71.5% of the recorded “Drums” cases. The change raises a question about repertoire and performance history that one score for the whole corpus would hide.

I built a song-transition graph from 1,967 concerts with recorded song order for research on graph neural networks (GNNs). My forecasting pipeline keeps concerts on the same date together and learns the song vocabulary from the training shows. A chronological pilot tested how well each model could predict the next song at 196 late-career concerts. [Read the pilot and replay the predictions](https://github.com/Conair94/Grateful-Dead-Setlist-Dynamics/blob/main/research/swpaca-setlist-generation/first-cpu-pilot.md).

In a second experiment, I trained a PyTorch transformer and compared it with a context-conditioned Markov model. Across 202 held-out concerts spanning six eras, the transformer reduced next-song log loss from 3.36 to 3.12. This work was accepted for presentation at the Southwest Popular/American Culture Association conference. [Read the model comparison](https://github.com/Conair94/Grateful-Dead-Setlist-Dynamics/blob/main/research/swpaca-setlist-generation/five-model-experiments.md).

[Source and model documentation](https://github.com/Conair94/Grateful-Dead-Setlist-Dynamics) · [Explore the concert records](https://conair94.github.io/Grateful-Dead-Setlist-Dynamics/explorer.html)
