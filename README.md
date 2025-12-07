# toroidal-attractor-share-and-plunder
Code and materials for "Toroidal Attractors from a Generalizable Share-and-Plunder Network Model".
toroidal-attractor-share-and-plunder/
│
├── README.md
├── LICENSE
├── environment.yml
├── setup_instructions.md
│
├── data/
│   ├── README.md
│   ├── raw/
│   └── processed/
│
├── src/
│   ├── __init__.py
│   ├── dynamics.py
│   ├── topology.py
│   ├── simulate_three_node_demo.py        # Fig 1
│   ├── simulate_two_sink_circle.py        # Fig 2
│   ├── simulate_competitive_ring.py       # Fig 3
│   ├── simulate_four_sink_torus.py        # Fig 4
│   ├── persistent_homology_analysis.py    # Fig 5
│   ├── plotting.py
│   ├── utils.py
│   └── run_all.py
│
├── notebooks/
│   ├── 01_three_node_demo.ipynb
│   ├── 02_two_sink_circle.ipynb
│   ├── 03_competitive_ring.ipynb
│   ├── 04_four_sink_torus.ipynb
│   └── 05_persistent_homology.ipynb
│
├── results/
│   ├── figures/
│   └── tda/
│
└── supplementary/
    ├── notes/
    └── README.md
