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
TODO
## September
TODO
## October
TODO
## November
TODO
## December
TODO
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
    - [x] [Unsound Search with Policy and Value Networks in Legends of Code and Magic](https://arxiv.org/abs/2609.06816)
  - [x] Study Bayesian belief updates and learned belief models.
  - [x] Learn how belief is modeled and implemented.
- [x] Research Planners for imperfect-information games/TCGS
      
| Planner | Description | Related research |
|---|---|---|
| PIMC | Sample possible hidden states and evaluate actions across them. | Magic, LOCM |
| ISMCTS | MCTS adapted to imperfect information. | Cowling et al. (2012) |
| POMCP | Particle-based belief sampling combined with MCTS. | Silver & Veness (2010) |
| Public Belief Search | Search over belief states using game-theoretic reasoning. | ReBeL, Student of Games |
| Learned Belief Search | Sample hidden states from a learned belief model and evaluate actions through rollouts. | LBS (2021) |
| Neural Rollout Search + MMD | Use policy-guided rollouts and value estimates to improve the current policy. | Ataraxos (2026), MirrorForce |

- [x] Prototype with Yugioh basic belief implementation
  - [x] Find good format that is supported by YGO-Bench (Goat).
  - [x] Find deck lists "relatively homogeneous" so we don't have many outliers.
  - [x] Train a simple model randomly selecting decks and using full information
  - [x] Train a simple model randomly selecting decks and using only private information
  - [x] Run them against each other to see how much information helps
  - 100/100 | Visible 44 (44.0%) | Full 56 (56.0%) | Draws 0 | Unfinished 0 | Invalid 0 (Not to be taken very seriously)

Problem: Compute power, too slow, random gameplay in both. Is it worth to train PPO just for this. Second problem: Random model, no insight in cards in hand. Simply based on cards drawn independent of gameplay.

Potential research question: How does increasing game complexity and hidden-state uncertainty affect the effectiveness and scalability of belief-based planning? Using an Ataraxos-inspired architecture, we aim to identify the computational limits of belief-based planning across different games, card pool sizes, and formats.

### Weekly meeting 09/12/2026 - 16/12/2026
- [x] Study https://www.nature.com/articles/s41586-026-11036-y
- [x] Study https://github.com/tommy85/MirrorForce
- [x] Study https://github.com/erwinmsmith/YGO-Bench
- [x] Setup a Github to start development 
- [x] Add a YGO environement to train on (afterwards other simpler games)
- [x] Implement simple self-play
- [x] Implement simple MMD with same setup
- [x] Compare, produce data and show results
- [x] Push to repo https://github.com/makfazlic/Imperfect-Info-Ataraxos-Memento/tree/main
<img width="893" height="149" alt="image" src="https://github.com/user-attachments/assets/1c626142-8b88-47c5-9318-a549237ccf82" />
<img width="889" height="141" alt="image" src="https://github.com/user-attachments/assets/7877f3d2-4c17-4016-87cc-185b229aacd2" />

> [!Note]
> PPO: faster initial learning.
> MMD: stronger later performance and better retention of playing strength.

### Weekly meeting 17/12/2026 - 24/12/2026
> [!Note]
> YGO-BENCH Changes: Master rule one, Deck shuffling.

Experimentation: How does the choice and adaptation of the magnet policy affect learning efficiency, stability and exploitability in imperfect-information games?

- [x] Analyze action probability distributions across all PPO and MMD checkpoints
  - [x] Compare policies on identical game states
  - [x] Analyze entropy, KL divergence and action preferences
  - [x] Investigate changes in policy and playing style throughout training
- [ ] Repeat experiments with multiple random seeds
<!-- 
- [ ] Research adaptive and learnable magnet policies (ρ)
  - [ ] Study moving magnets in the original MMD paper (Appendix H.5)
  - [ ] Study Configurable Mirror Descent (ICML 2024)
  - [ ] Investigate how to learn ρ instead of using a uniform distribution
-->
- [x] Extend the experimental framework to other games using OpenSpiel
  - [x] Leduc Poker
  - [x] Liar's Dice
  - [x] Goofspiel
  - [x] Files implemented for all games
    - **buffer.py** stores player decisions and computes advantages using Generalized Advantage Estimation (GAE).
      
      $$A_t = r_t + V_{t+1} - V_t + \lambda A_{t+1}$$
      
      Populates `advantage` and `return_`.
    
    - **environment.py** simulates self-play, handles chance events and samples actions from the policy.
      
      $$a_t \sim \pi_\theta(\cdot \mid I_t)$$
      
      Populates `encoded`, `action_index`, `old_logits` and `value`.
    - **encoder.py** converts OpenSpiel's already encoded information state and legal actions into PyTorch tensors.

      Returns `info` (float32) and `legal` (long). No additional feature engineering or compression is performed.
       

    - **model.py** defines an Actor-Critic neural network with two shared hidden layers of 128 neurons each and ReLU activations.

      The actor outputs logits for legal actions, while the critic estimates the expected payoff using a linear output layer.

      Returns `logits` and `value`.
       
    - **ppo.py** implements Proximal Policy Optimization (PPO), updating the actor and critic using experience collected in the rollout buffer.

      $$L = -\min(r_t A_t, \mathrm{clip}(r_t, 1-\epsilon, 1+\epsilon)A_t) + c_v(V_t-G_t)^2 - c_eH(\pi)$$

      $$r_t = \frac{\pi_\theta(a_t \mid I_t)}{\pi_{\mathrm{old}}(a_t \mid I_t)}$$

      Performs advantage normalization, minibatch optimization, backpropagation and gradient clipping. Updates network parameters using Adam and returns training metrics, including policy loss, value loss, entropy and KL divergence.
       
    - **mmd.py** implements Magnetic Mirror Descent (MMD) inspired PPO, replacing entropy regularization with a uniform magnet KL penalty and adding a behavior KL penalty.

      $$L = L_{\mathrm{clip}} + c_v(V_t-G_t)^2 + \alpha D_{KL}(\pi_\theta\|\rho) + \beta D_{KL}(\pi_\theta\|\pi_{\mathrm{old}})$$

      $$D_{KL}(\pi_\theta\|U) = \log|\mathcal{A}| - H(\pi_\theta)$$

      The uniform magnet encourages exploration, while the behavior KL penalizes excessive policy changes. Reuses PPO's optimization mechanics and returns additional regularization metrics.

    - **evaluate.py** evaluates the learned policy by recursively traversing the complete game tree, enumerating unique information sets and constructing a tabular policy from the neural network.

      $$\mathrm{Exploitability}(\pi) = \frac{1}{2}\left[\max_{\pi_1'}u_1(\pi_1',\pi_2) + \max_{\pi_2'}u_2(\pi_1,\pi_2')\right]$$

      Uses OpenSpiel to compute exact exploitability and expected payoff against a random opponent. Returns exploitability, average policy entropy and chips or reward against random.

    - **config.py** defines the training configuration, including the total number of games, games per update, evaluation frequency, GAE parameter and PPO hyperparameters.

      Both PPO and MMD share the same base configuration to ensure consistent experimental settings.

- [x] Compare PPO and MMD across different games
  <img width="2596" height="1430" alt="image" src="https://github.com/user-attachments/assets/dac975a1-9638-4dec-b71f-3a56f071aa2e" />
  <img width="2596" height="1430" alt="image" src="https://github.com/user-attachments/assets/9a8280cd-8ef4-47ae-8cc9-538e91134809" />
  <img width="2596" height="1430" alt="image" src="https://github.com/user-attachments/assets/55a399bd-5eeb-4d07-868f-2f0bd0295d95" />
  <img width="2596" height="1430" alt="image" src="https://github.com/user-attachments/assets/f093249b-8c75-4391-8583-65b544523f0a" />

- [x] Evaluate exploitability, convergence and learning stability
  <img width="2596" height="1430" alt="image" src="https://github.com/user-attachments/assets/e760d75e-c81e-4eff-a4e9-2ab715458cbc" />
  <img width="2596" height="1430" alt="image" src="https://github.com/user-attachments/assets/1024de1c-9a71-45d3-98ef-fff62140a64b" />
  <img width="2596" height="1430" alt="image" src="https://github.com/user-attachments/assets/4a8c7850-031f-458a-ab58-98812804e3dc" />
  <img width="2596" height="1430" alt="image" src="https://github.com/user-attachments/assets/715acca9-974f-4a76-9a12-6aedd09c967f" />
  <img width="2596" height="1430" alt="image" src="https://github.com/user-attachments/assets/2578ade6-de4c-40ff-8f8c-a5c56a7c5617" />
  <img width="2596" height="1430" alt="image" src="https://github.com/user-attachments/assets/97150fa8-282c-4bca-8bce-e345d76f23d9" />
  <img width="2596" height="1430" alt="image" src="https://github.com/user-attachments/assets/80535172-158b-4ed2-ae2f-5181a738d06c" />
  <img width="2596" height="1430" alt="image" src="https://github.com/user-attachments/assets/5bfb2e85-8e66-4855-96b4-81bd00648468" />
  <img width="2596" height="1430" alt="image" src="https://github.com/user-attachments/assets/9ccce3d1-79a8-4461-81f5-f591bf6e18fc" />
  <img width="2596" height="1430" alt="image" src="https://github.com/user-attachments/assets/33836d2e-dc22-47b9-8128-d8de342b108a" />
  <img width="2596" height="1430" alt="image" src="https://github.com/user-attachments/assets/e0237ddc-858d-4f54-ab97-14693dde97e5" />

- [x] Identify strengths and weakneses of MMD that could motivate a novel research contribution
  
  - PPO and MMD Magnet: Identical results because they have the same gradients.
  - PPO without entropy: Better against random opponents but easier to exploit.
  - MMD + KL: Smaller policy changes (14–49% reduction), making learning more conservative.
  - Leduc Poker: PPO and MMD + KL performed similarly in exploitability.
  - Liar’s Dice: MMD + KL achieved the lowest late-training exploitability.
  - GoofSpiel: All models became more exploitable despite beating random opponents.
  - Yu-Gi-Oh: MMD + KL learned faster against random and finished with a 100% win rate versus PPO’s 90%.
  - Limitation: Only one random seed was tested, so the results are preliminary.
      
  PPO and MMD Magnet produce identical gradients because the uniform magnet KL penalty is equivalent to entropy regularization up to a constant.

  $$D_{\mathrm{KL}}(\pi \| U) = \log |\mathcal{A}| - H(\pi)$$

  $$D_{\mathrm{KL}}(\pi\|U)=\sum_a\pi(a)\log\frac{\pi(a)}{1/|\mathcal{A}|}=\sum_a\pi(a)\log\pi(a)+\log|\mathcal{A}|\sum_a\pi(a)=\log|\mathcal{A}|-H(\pi)\implies\nabla_\theta L_{\mathrm{MMD}}=\nabla_\theta L_{\mathrm{PPO}}$$
  
  **PPO objective**
  
  $$L_{\mathrm{PPO}} = L_{\mathrm{clip}} + c_v(V_t-G_t)^2 - c_eH(\pi)$$
  
  **MMD PPO objective**
  
  $$L_{\mathrm{MMD}} = L_{\mathrm{clip}} + c_v(V_t-G_t)^2 + \alpha D_{\mathrm{KL}}(\pi \| \rho) + \beta D_{\mathrm{KL}}(\pi \| \pi_{\mathrm{old}})$$
  
  **Experimental hyperparameters**
  
  | Algorithm | Entropy $c_e$ | Magnet $\alpha$ | Behavior KL $\beta$ | Clip $\epsilon$ |
  |---|---:|---:|---:|---:|
  | PPO | 0.01 | 0 | 0 | 0.2 |
  | PPO without entropy | 0 | 0 | 0 | 0.2 |
  | MMD Magnet | 0 | 0.01 | 0 | 0.2 |
  | MMD Magnet + KL | 0 | 0.01 | 0.1 | 0.2 |
  
  - **Leduc Poker, Liar's Dice, GoofSpiel:** All four configurations, 500,000 games each.
  - **Yu-Gi-Oh:** PPO and MMD Magnet + KL, 2,000 duels each.
  - **Shared:** Learning rate 0.0003, $c_v=0.5$, $\lambda=0.95$, 4 epochs, minibatch size 64, seed 42.

### Weekly meeting 24/12/2026 - 31/12/2026
- [ ] Investigate Behaviour KL and its relationship with L clip. Are they similar?
- [ ] Investigate $$max_{pi, rho} E[r] st pi*(rho*) \approx \pi_h$$
- [ ] Run multiple seed experiments with different magnets
- [ ] Goofspiel — 4, 5, 6, 7, 8 cards
- [ ] Liar’s Dice — 1, 2, 3 dice per player
- [ ] Leduc Poker — standard configuration
- [ ] Yugioh — Yugi-Kaiba format, identical decks, self-play





