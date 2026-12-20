---
title: "Grateful Dead Setlist Dynamics"
collection: portfolio
date: 2026-11-18
excerpt: "I’ll present “Set Lists as an Algorithmic Language” at SWPACA 2027 in Albuquerque. I use graph-theoretic deep learning to understand deeper structures in the transitions between songs in Grateful Dead set lists."
---

How much can knowing the previous song tell us about what the band plays next? In the training period, “Space” accounted for about 0.6% of next events overall, but followed “Drums” about 14% of the time. In later validation shows, that transition occurred in 71.5% of the recorded “Drums” cases. The change raises a question about repertoire and performance history that one score for the whole corpus would hide.

I use graph-theoretic deep learning to understand deeper structures in the transitions between songs in Grateful Dead set lists. I built a song-transition graph from 1,967 concerts with recorded song order. My forecasting pipeline keeps concerts on the same date together and learns the song vocabulary from the training shows. A chronological pilot tested how well each model could predict the next song at 196 late-career concerts. [Read the pilot and replay the predictions](https://github.com/Conair94/Grateful-Dead-Setlist-Dynamics/blob/main/research/swpaca-setlist-generation/first-cpu-pilot.md).

In a second experiment, I trained a PyTorch transformer and compared it with a context-conditioned Markov model. Across 202 held-out concerts spanning six eras, the transformer reduced next-song log loss from 3.36 to 3.12. [Read the model comparison](https://github.com/Conair94/Grateful-Dead-Setlist-Dynamics/blob/main/research/swpaca-setlist-generation/five-model-experiments.md).

My paper, “[Set Lists as an Algorithmic Language](/publications/setlists-as-an-algorithmic-language/),” was accepted for presentation at the Southwest Popular/American Culture Association conference in Albuquerque. The [preliminary program](https://swpaca.org/conference-programs/) lists it in the February 18, 2027 panel “Hearing the Grateful Dead: Tapes, Sets, and the Ideal of Listening” (session 2120).

[Source and model documentation](https://github.com/Conair94/Grateful-Dead-Setlist-Dynamics) · [Explore the concert records](https://conair94.github.io/Grateful-Dead-Setlist-Dynamics/explorer.html)
