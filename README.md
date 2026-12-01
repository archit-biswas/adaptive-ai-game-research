# A Comparative Study of Adaptive AI Techniques for Dynamic and Narrative Adaptation in Video Games

MSc Computer Science (Augmented and Virtual Reality) dissertation, Trinity College Dublin, December 2025.

**Author:** Archit Biswas
**Supervisor:** Prof. Michael Manzke

This repository holds the dissertation and the code behind its experiments. Five adaptive AI techniques (Fuzzy Logic, Heuristic Profiling, Bayesian Networks, Q-Learning and Deep Reinforcement Learning with PPO) are each plugged into the same text-adventure game and compared under identical conditions.

## Research question

How well do representative adaptive AI algorithms perform at dynamic difficulty balance and at supporting diverse, coherent narrative outcomes, and what do they cost in data, compute and interpretability?

Two hypotheses guided the work:

1. **Adaptability vs performance:** algorithms that learn on their own (Q-Learning, DRL) should outperform designer-authored ones (heuristics, fuzzy logic) on adaptation and narrative diversity.
2. **Practicality vs interpretability:** simpler methods should win on transparency and computational cost, while the best-performing methods should be the most expensive and hardest to interpret.

## The test environment

All five modules run in the same text-adventure world, **Elarion**:

- A main quest to collect three Elemental Keystones (Spirit, Fire, Aether) and defeat the Blight Lord.
- Eight regions, four NPCs, five bosses, three player roles (Shadowblade, Battle Mage, Warden).
- Shared world state flags (for example `druid_quest_accepted`, `grove_cleansed`, `citadel_unlocked`) that gate progress.
- Simulated players (bots) of different skill and behaviour types, so no human participants are needed.
- 10,000 simulated sessions per module, with an 80/20 train/test split where the module learns or is tuned.

## Modules and results

| Module | Technique | Main finding |
|---|---|---|
| Fuzzy Logic | Fuzzy controller mapping player health and action aggression to difficulty, plus a fuzzy command parser | Stable and interpretable, but brittle. A goal-driven "smart" bot got stuck and was out-explored by a random bot (narrative diversity 3.59 vs 6.25) |
| Heuristic (ICE AI) | In-Context Exploiter that profiles recent player outcomes and shifts difficulty (helpful, neutral, adversarial) | Fast and predictable, but limited narrative variation and poor recovery when players leave the expected path |
| Bayesian Network | `pgmpy` network over player choice, skill, quest outcome, reward and engagement | Best overall balance of stability, interpretability and robustness to unseen behaviour |
| Q-Learning | Tabular Q-learning engine choosing difficulty actions (tougher enemy, easier enemy, helpful item, nothing) | Optimised the wrong objective. Mean reward -30.55, narrative diversity 2.43, 0% win rate |
| Deep RL (PPO) | Stable-Baselines3 PPO agent in a custom Gymnasium environment, with a difficulty manager and imitation episodes | Learned to stall and survive rather than finish quests. 0% win rate under the available compute |

**Overall conclusion:** no single technique covers every need. The Bayesian model was the most practical under realistic constraints. Q-Learning and PPO showed reward misalignment and were limited by hardware and training budget. The recommended direction is a hybrid: simple rule-based systems for real-time balancing, with probabilistic models handling larger narrative shifts.

## Metrics

Every module reports the same set of metrics where applicable: narrative diversity, reward accumulation, choice impactfulness, robustness to unseen behaviour, player engagement score, steps to completion, and (for the learning modules) sample efficiency and adaptation responsiveness.

## Repository structure

> Update the file names below to match what you commit.

```
.
├── README.md
├── dissertation/
│   └── A_Comparative_Study_of_Adaptive_AI_Techniques_for_Dynamic_and_Narrative_Adaptation_in_Video_Games.pdf
├── fuzzy-logic/
│   └── fuzzy-game
├── heuristic-ice-ai/
│   └── ice-ai-game
├── bayesian/
│   └── bayesian-game
├── q-learning/
│   └── qlearning-game
└── deep-rl-ppo/
    └── DRL-game
```

## Getting started

The scripts were written as Google Colab cells and each one is self-contained (it embeds the world data as JSON). The easiest way to run them is in Colab.

### Option 1: Google Colab

1. Open a new notebook at [colab.research.google.com](https://colab.research.google.com).
2. Paste a module's code into a cell and run it. The `!pip install` line at the top installs that module's dependencies.

### Option 2: Local

Python 3.10 or newer is recommended. Create a virtual environment, install the dependencies for the module you want, remove the `!pip install ...` line from the script, and run it.

```bash
python -m venv .venv
source .venv/bin/activate    # Windows: .venv\Scripts\activate
```

| Module | Dependencies |
|---|---|
| Fuzzy Logic | `scikit-fuzzy==0.4.2`, `thefuzz==0.22.1`, `python-levenshtein==0.25.1`, `numpy`, `pandas`, `matplotlib`, `seaborn` |
| Heuristic (ICE AI) | `numpy`, `pandas`, `matplotlib` |
| Bayesian Network | `pgmpy`, `numpy`, `matplotlib` |
| Q-Learning | `scikit-fuzzy==0.4.2`, `thefuzz==0.22.1`, `python-levenshtein==0.25.1`, `numpy`, `pandas`, `matplotlib`, `seaborn` |
| Deep RL (PPO) | `stable-baselines3[torch]`, `gymnasium`, `numpy`, `pandas`, `matplotlib`, `seaborn` |

Each script runs its full simulation and prints a performance report, then draws the plots (the ICE AI script saves its plot to `ice_ai_performance_summary.png`).

## Reproducibility notes

- The scripts do not set random seeds, so exact numbers will vary a little between runs. The overall patterns reported in the dissertation should hold.
- The Q-Learning and PPO modules are the most compute-sensitive. The dissertation experiments ran on an Intel Core i5-12450HX, an NVIDIA RTX 2050 (4 GB VRAM), 12 GB RAM, and free-tier Google Colab. Session timeouts and memory limits restricted training length, and the results should be read with that in mind.
- The full 10,000-session PPO run takes a long time. Lower `TOTAL_EPISODES` in the script for a quicker check.

## Limitations

- Experiments use a text adventure with scripted bots, not human players, so the results say nothing about perceived enjoyment.
- Q-Learning and PPO did not reach meaningful convergence under the available compute. Their results reflect that setup, not the ceiling of the methods.
- Reward design strongly shaped the learning modules, so conclusions about them are tied to the reward functions used here.

## Future work

- Hybrid pipelines where a Bayesian or heuristic layer constrains a DRL agent.
- Curriculum learning and intrinsic motivation (curiosity or visitation bonuses) for the RL modules.
- LLMs as narrative managers, state encoders and reward designers.
- Larger compute budgets and systematic reward ablations.

## Citing this work

```bibtex
@mastersthesis{biswas2025adaptive,
  author  = {Biswas, Archit},
  title   = {A Comparative Study of Adaptive AI Techniques for Dynamic and Narrative Adaptation in Video Games},
  school  = {University of Dublin, Trinity College},
  year    = {2025},
  month   = {December},
  type    = {MSc Dissertation}
}
```

## Acknowledgements

Thanks to Prof. Michael Manzke for supervision and guidance. AI tools (ChatGPT and Google Gemini) were used for help with debugging, concept explanation and grammar, as disclosed in the dissertation.

## Contact

Archit Biswas, [github.com/archit-biswas](https://github.com/archit-biswas)

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
