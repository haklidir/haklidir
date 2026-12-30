## Mehmet Haklıdır

I’m the founding director of the Artificial Intelligence Institute at TÜBİTAK BİLGEM. I study how autonomous systems make decisions with incomplete information and how to evaluate the safety of AI agents.

### Reinforcement learning

What can a policy learn from a teacher that sees more than it will see at deployment?

In [Guided SAC](https://github.com/haklidir/guided-sac), the teacher has access to the full state during training. The deployed policy acts on partial observations. The repository includes a PyTorch implementation and MuJoCo experiments.

In [Belief-Aware Guided SAC](https://github.com/haklidir/ba-gsac-driving), I tested whether a simulated driver benefits from adjusting how much it relies on the teacher. The experiments show how severe occlusion can leave the model confident even when crucial information is missing.

### Geothermal energy

With Füsun S. Tut Haklıdır, I use water chemistry measurements to estimate [reservoir temperature](https://github.com/haklidir/rgc-dnn-ngboost-geothermal-temperature) and [dissolved lithium concentrations](https://github.com/haklidir/geothermal-lithium-ml). The lithium repository includes the dataset and scripts for reproducing the paper’s figures and tables.

### Research tools

[refcheck](https://github.com/haklidir/refcheck) is a Colab notebook that extracts references from a PDF and checks them against four bibliographic databases. It flags entries worth reviewing by hand.

[Personal website](https://haklidir.github.io/) · [Google Scholar](https://scholar.google.com/citations?user=sEOFMPoAAAAJ) · [ORCID](https://orcid.org/0000-0003-4985-1116) · [LinkedIn](https://www.linkedin.com/in/mehmet-haklidir/)
