# ThesisProgress
## End-June
- [x] Reach out to External Professors

## July
- [x] Confirmation of all ECTS credits
- [x] Verbal Agreement with External Professor
- [x] Reach out to Internal Professors
- [x] Verbal Agreement with Internal Professor
- [x] Green Light from ETHZ Studiensekretariat INFK
## August

## September

## October

## November

## December

### Weekly meeting 02/12/2026 - 09/12/2026
> [!Note]
> Our belief of which cards they have should be, to an extent, conditioned on how good they play (Their strategy / Oponent modeling).
> Perhaps we could have a metric of how high impact a card is and sample it more or place more weight on it. Risk-aware planning. Allocate sampling resources toward strategically important hidden states.
> How can we allocate limited computational resources toward hidden information that matters most for our decisions?

Most promising approach: Neural belief search (Ataraxos-style Magnetic Mirror Descent).

- [x] Train PPO v3 using self-play in YGO-Bench (2,000 games just in case benchmark)
- [x] Evaluate PPO v3 against Random and PPO v2
- [x] Research belief modeling in imperfect-information games
  - [x] Read Papers on the topic
    - [x] [Modeling Uncertainty: Constraint-Based Belief States in Imperfect-Information Games](https://arxiv.org/abs/2507.19263)
    - [x] [Combining Deep Reinforcement Learning and Search for Imperfect-Information Games](https://arxiv.org/abs/2007.13544)
    - [x] [Student of Games: A unified learning algorithm for both perfect and imperfect information games](https://arxiv.org/abs/2112.03178)
    - [x] [Learned Belief Search: Efficiently Improving Policies in Partially Observable Settings](https://arxiv.org/abs/2106.09086)
    - [x] For Mirrorforce [Scalable decision-making for games of imperfect information](https://www.nature.com/articles/s41586-026-11036-y)
    - [x] [Value-Directed Sampling Methods for POMDPs](https://research.google/pubs/value-directed-sampling-methods-for-pomdps-2)
  - [x] Study Bayesian belief updates and learned belief models.
  - [x] Learn how belief is modeled and implemented.
- [ ] Research Planners for imperfect-information games/TCGS
      
| Planner | Description | Research / Application |
|---|---|---|
| PIMC | Sample hidden states, search independently, aggregate results. | Magic, LOCM |
| MCTS | Explore promising action sequences through simulations. | Hearthstone, Magic |
| ISMCTS | Perform MCTS over information sets. | Imperfect-information games |
| Beam Search | Retain the best K action sequences at each depth. | LOCM |
| Minimax / Alpha-Beta | Search against an adversarial opponent. | Determinized games |
| Expectimax | Search while accounting for probabilistic outcomes. | Stochastic games |
| RHEA | Optimize action sequences using evolutionary algorithms. | Hearthstone |
| PDDL | Plan using explicit rules, preconditions and goals. | Magic (ENHSP) |
| CFR / MCCFR | Minimize counterfactual regret across information sets. | Poker |
| Continual Re-solving | Recompute a local strategy at each decision. | DeepStack, Libratus |
| Public Belief Search | Search over both players' possible private information. | ReBeL |
| Growing-Tree CFR | Progressively expand and solve the game tree. | Student of Games |
| POMCP | Combine particle beliefs with MCTS. | POMDPs |
| DESPOT | Search over sampled future scenarios. | POMDPs |
| PBVI / SARSOP | Approximate value functions over representative beliefs. | POMDPs |
| Learned Belief Search | Sample learned beliefs and perform policy-guided rollouts. | Hanabi |
| Neural Rollout Search + MMD | Estimate action values through neural rollouts and improve the policy using Magnetic Mirror Descent. | Ataraxos, MirrorForce (experimental) |

