# Reinforcement Learning Proof of Concepts (POC-01 → POC-08)

This repository presents a structured series of Reinforcement Learning (RL) Proof of Concepts, progressing from fundamental RL principles to advanced policy optimization and convergence analysis.

The project demonstrates how reinforcement learning systems can model real-world decision making problems across domains such as:
* retail marketing optimization
* revenue-driven product recommendation
* financial trading strategy learning
* real-time fraud detection
* Each POC builds incrementally on the previous one, forming a complete learning and implementation pipeline for RL systems.


### Project Vision

The objective of this project is to progressively build reinforcement learning systems while maintaining strong theoretical grounding.

**Key goals include:**
* Understanding RL fundamentals through the Markov Decision Process framework
* Implementing trial-and-error learning systems
* Developing policy-based reinforcement learning methods
* Scaling from simple policies to neural network policies
* Implementing stable policy optimization using PPO
* Evaluating training stability and convergence behavior
* Mapping reinforcement learning algorithms to practical business decision problems
* Each Proof of Concept introduces a new concept that expands the previous implementation.
-------------------------------------------------------------------------------------------------------------------------------------------------------

## POC-01 — Introduction to Reinforcement Learning

**Objective**

Understand the basic RL interaction loop between an agent and an environment.

**RL Interaction Cycle**

The learning process follows a repeated cycle:

1. Agent observes state
2. Agent chooses action
3. Environment returns reward
4. Environment transitions to next state

**State Transition**

In reinforcement learning, the environment evolves according to:
    
$$
s_{t+1} = P(s_t, a_t)
$$

Where:

- $s_t$ : current state
- $a_t$ : action taken by the agent
- $s_{t+1}$ : next state
- $P(\cdot)$ : transition function

This equation represents how the environment evolves over time.

**Reward Signal**

The agent receives a reward:

$$
r_t = R(s_t, a_t)
$$

Where:

* $r_t$ = reward received at time step $t$
* $R$ = reward function
* $s_t$ = current state
* $a_t$ = chosen action

The reward measures how good or bad an action was in a given state.

* Positive reward → desirable outcome
* Negative reward → undesirable outcome

**Learning Objective**

The agent learns a policy that maximizes cumulative reward over time.

-------------------------------------------------------------------------------------------------------------------------------------------------------

## POC-02 — Trial-and-Error Optimization

**Objective**

Demonstrate how an agent improves performance across episodes through trial-and-error learning.

**Cumulative Reward**

The key learning signal is the Return.

$$
G_t = r_t + \gamma r_{t+1} + \gamma^2 r_{t+2} + ...
$$

Return represents the total future reward an agent expects to receive.

Where:

* $G_t$ = total return from time step $t$
* $r_t$ = reward at time step $t$
* $\gamma$ = discount factor

The discount factor satisfies:

$$0 \leq \gamma \leq 1
$$

Future rewards are discounted because immediate rewards are usually more valuable.

$\gamma \approx 0$ → agent focuses on immediate reward

$\gamma \approx 1$ → agent focuses on long-term cumulative reward

Learning Through Episodes

The agent repeatedly interacts with the environment:

Episode → experience → update behavior.

Over time:

Average reward increases as the agent improves its strategy.

-------------------------------------------------------------------------------------------------------------------------------------------------------

## POC-03 — Markov Decision Process (MDP)

**Objective**

Formally model reinforcement learning problems using the Markov Decision Process framework.

**MDP Definition**

An MDP is defined as the tuple:

$$
(S, A, P, R, \gamma)
$$

**Components of MDP**

* State ($S$) represents the current situation of the environment.
* Action ($A$) represents the decisions the agent can take.
* Transition Probability ($P$) determines how the environment moves from one state to another.
* Reward Function ($R$) provides feedback after an action is taken.
* Discount Factor ($\gamma$) controls how much future rewards influence current decisions.


**Markov Property**

The Markov Property states that the future state depends only on the current state and action, not on the entire past history.

**Mathematically:**

$$P(s_{t+1} \mid s_t, a_t)
$$

* $s_t$ → current state
* $a_t$ → action taken at time $t$
* $s_{t+1}$ → next state

This equation represents the probability of transitioning to the next state given the current state and action.

**Key Insight**

> The past history does not directly influence the future state.
> Instead, the environment assumes that all necessary information about the past is already captured in the current state.
> This assumption simplifies Reinforcement Learning algorithms because the agent only needs to consider:
> * the current state
> * the chosen action

> when making decisions.

-------------------------------------------------------------------------------------------------------------------------------------------------------

## POC-04 — Retail Coupon Optimization using Policy Gradient (REINFORCE)

**Overview**

> This Proof of Concept models a retail marketing decision system where an agent must decide whether to offer a discount coupon to a customer.
> The goal is to maximize long-term profit, not just immediate conversions.
> The RL agent learns a strategy by interacting with a simulated retail environment and observing the resulting rewards.

**Business Motivation**
* Retail platforms frequently use coupons to increase purchases.
* However, excessive coupon distribution can lead to coupon addiction, where customers:
* wait for discounts before purchasing
  > * reduce full-price purchases
  > *  lower long-term profitability

Therefore, the business must determine:

> When should a coupon be offered and when should it not?

> This POC demonstrates how Reinforcement Learning can learn this policy automatically.


**Reinforcement Learning Formulation**

The problem is modeled as a Markov Decision Process (MDP):

$$
(S, A, P, R, \gamma)
$$

**Components of MDP**

* State ($S$) represents the current situation of the environment.
* Action ($A$) represents the decisions the agent can take.
* Transition Probability ($P$) determines how the environment moves from one state to another.
* Reward Function ($R$) provides feedback after an action is taken.
* Discount Factor ($\gamma$) controls how much future rewards influence current decisions.

**Environment Design (RetailEnv)**

> The custom environment simulates customer behavior dynamics.

> Each step represents an interaction between the retailer and a customer.

> The agent observes the customer state and decides whether to issue a coupon.

**Customer States**

We define three customer types.

* Neutral       -- Customer has no strong coupon preference
* CouponAddict  -- Customer tends to buy only when coupons are offered
* NormalBuyer   --  Customer buys even without coupons

**Actions**

The agent has two possible actions.

* NoCoupon - Do not offer a discount
* GiveCoupon - Offer a discount coupon

**Purchase Probability Model**

The probability that a customer makes a purchase depends on:
> * their current state
> * whether a coupon is offered

Example

| State | Action | Purchase Probability |
|------|------|------|
| Neutral | NoCoupon | 0.20 |
| Neutral | GiveCoupon | 0.45 |
| CouponAddict | NoCoupon | 0.05 |
| CouponAddict | GiveCoupon | 0.60 |
| NormalBuyer | NoCoupon | 0.65 |
| NormalBuyer | GiveCoupon | 0.70 |

**Interpretation**

> Coupons increase purchase probability, but their effect depends on customer type.

> For example:

> Coupon addicts rarely buy without discounts.

Reward Function

The reward represents retail profit.

If a purchase occurs:

_**Reward = Margin - CouponCost**_

If no coupon is used:

_**Reward = Margin**_

If no purchase occurs:

_**Reward = 0**_

Example:

Margin = 10
Coupon cost = 3

Therefore:

| Scenario | Reward |
|---------|--------|
| Purchase without coupon | 10 |
| Purchase with coupon | 7 |
| No purchase | 0 |

This models the long-term effect of marketing decisions on customer behavior.


**Customer State Transitions**

Customer behavior evolves over time depending on marketing actions.

**Transition probability:**

$$
P(s_{t+1} \mid s_t, a_t)
$$

Where:

* $s_t$ : Current state
* $a_t$ : Action taken at time $t$
* $s_{t+1}$ : Next state
* $P$ : Transition probability

**Policy Representation**

The policy defines the probability of selecting an action given a state.

$$
\pi_\theta(a \mid s)
$$

Where:

* $s$ = state
* $a$ = action
* $\theta$ = policy parameters

In the implementation:

$$
\theta \in \mathbb{R}^{|A| \times |S|}
$$

Where:

* $\theta$ : Policy parameter matrix
* $\mathbb{R}$ : Real number space

**Softmax Policy**

The policy uses the Softmax function to convert parameters into probabilities.

$$
\pi_\theta(a \mid s) =
\frac{e^{\theta_{a,s}}}{\sum_{a'} e^{\theta_{a',s}}}
$$

Where:

* $\pi_\theta(a \mid s)$ : Probability of choosing action $a$ in state $s$
* $\theta_{a,s}$ : Policy parameter associated with action $a$ and state $s$
* $e$ : Exponential function
* $\sum_{a'}$ : Sum over all possible actions
* $a'$ : Index representing each possible action

**Practical Meaning**

* $a=0$ : Do not give coupon
* $a=1$ : Give coupon

The softmax policy determines how likely the agent is to choose each action in a given customer state.

Example

**Policy Action Probabilities**

The learned policy determines the probability of selecting each action for a given state.

| State | P(No Coupon) | P(Give Coupon) |
|------|--------------|----------------|
| Neutral | 0.45 | 0.55 |
| Coupon Addict | 0.80 | 0.20 |
| Normal Buyer | 0.70 | 0.30 |

**Discounted Return**

The long-term reward is measured using discounted return.

$$
G_t = r_t + \gamma r_{t+1} + \gamma^2 r_{t+2} + \dots
$$

where: 

| Symbol | Meaning |
|------|------|
| $G_t$ | Total discounted return starting at time $t$ |
| $r_t$ | Reward received at time step $t$ |
| $\gamma$ | Discount factor (0 ≤ γ ≤ 1) |
| $r_{t+1}, r_{t+2}$ | Future rewards |

> The discount factor $\gamma$ reduces the importance of rewards that occur further in the future.

> This ensures the agent balances **short-term rewards** and **long-term rewards** when learning an optimal policy.

> The discount factor used in training is $\gamma = 0.95$.

> The discount factor controls how much the agent values **future rewards** compared to **immediate rewards**.

A value close to **1** means the agent cares about **long-term outcomes**, while a value close to **0** makes the agent focus only on **immediate rewards**.

**REINFORCE Gradient**

$$
\nabla_{\theta} J(\theta) =
\mathbb{E}\left[
\nabla_{\theta} \log \pi_{\theta}(a|s) \; G_t
\right]
$$

where: 

| Symbol | Meaning |
|------|------|
| $\nabla_{\theta}$ | Gradient with respect to policy parameters |
| $J(\theta)$ | Expected cumulative reward (objective function) |
| $\pi_{\theta}(a \mid s)$ | Policy probability of taking action $a$ in state $s$ |
| $\log \pi_{\theta}(a \mid s)$ | Log probability of the selected action |
| $G_t$ | Discounted return from time step $t$ |
| $\mathbb{E}$ | Expectation over trajectories |

Interpretation:

Actions that produce higher returns become more likely.

**Gradient Update in the Implementation**

$$
\nabla = \text{OneHot}(a) - \pi_{\theta}(a \mid s)
$$

where:

* ∇ (Nabla) : Gradient operator used to compute how the policy parameters should be updated during training
* OneHot(a) : One-hot encoded vector representing the selected action
* πθ(a | s) : Probability of taking action a given state s under policy parameter θ
* s : Current state observed by the agent

Interpretation

The gradient measures the difference between:

the actual action taken

the policy’s predicted probability distribution

If an action should occur more often, the gradient increases its probability.

If an action should occur less often, the gradient decreases its probability.


**Gradient Update**

Implementation computes:

_gradient = one_hot(action)-policy_probabilities_

Then updates parameters:

$$
\theta = \theta + \alpha \cdot G_t \cdot \text{gradient}
$$

where:

* $\theta$ : Policy parameter matrix that the model learns
* $\alpha$ : Learning rate controlling how big the update step is
* $G_t$ : Discounted return from time step t
* gradient : Direction in which the policy parameters should change

**Training Process**

Training consists of repeated episodes of customer interactions.

Steps:

1. Reset environment to initial state
2. Agent selects action using policy
3. Environment returns reward and next state
4. Episode trajectory is stored
5. Policy updated using REINFORCE

Training configuration:

| Parameter | Value |
|----------|------|
| Episodes | 3000 |
| Steps per episode | 50 |

**Strategy Evaluation**

After training, the learned policy is compared with two baseline strategies.

Strategy 1 — Always Give Coupon

> Coupons are issued every time.

Strategy 2 — Never Give Coupon

> Coupons are never issued.

Strategy 3 — RL Optimized Policy

> Agent decides based on learned policy.

The performance metric is:

$$
\text{AverageProfit} = \frac{\text{TotalProfit}}{\text{Steps}}
$$

Where

| Symbol | Meaning |
|------|------|
| **TotalProfit** | Total reward accumulated during evaluation |
| **Steps** | Number of environment steps during evaluation |
| **AverageProfit** | Profit earned per step |

**Explanation**

During evaluation, the agent interacts with the environment for a fixed number of steps.

At each step the agent may earn a reward depending on:
- Whether the customer purchases
- Whether a coupon was issued

The total profit accumulated across all steps is then divided by the number of steps to compute the **average profit per interaction**.

This allows fair comparison between different strategies such as:

- RL optimized policy
- Always give coupon
- Never give coupon

**Learned Decision Policy**

Example policy learned by the agent:

| Customer State | Action |
|----------------|--------|
| Neutral | GiveCoupon |
| CouponAddict | GiveCoupon |
| NormalBuyer | NoCoupon |

Insights

* For Neutral customers, the agent learns that issuing a coupon increases conversion probability.
* For CouponAddict customers, coupons are necessary to trigger purchases.
* For NormalBuyer customers, coupons are unnecessary and reduce profit margin, so the agent avoids giving them.

This demonstrates how RL learns profit-maximizing decisions rather than blindly issuing coupons.

-------------------------------------------------------------------------------------------------------------------------------------------------------

## POC-05: Product Recommendation using Epsilon-Greedy (Revenue Optimization)

**Objective**

This proof-of-concept demonstrates how Reinforcement Learning (Multi-Armed Bandit) can be used to learn which product to recommend to maximize expected revenue.

Instead of optimizing clicks, the agent learns to optimize revenue per recommendation.

Key idea:

Expected Revenue = Click Through Rate × Product Price

The agent gradually learns which product generates the highest revenue per recommendation.

**Retail Scenario**

> A retail platform recommends one product to a customer.

> The system observes whether the customer clicks and purchases.

Each product has:
* A click probability (CTR)
* A price
* A resulting expected revenue

The agent must **learn which product maximizes revenue**.

**Product Catalog**

| Product      | Price (₹) | True CTR | Expected Revenue |
|--------------|-----------|----------|------------------|
| Electronics  | 8000      | 0.45     | 3600             |
| Clothing     | 2500      | 0.30     | 750              |
| Books        | 500       | 0.20     | 100              |
| Sports       | 5000      | 0.35     | 1750             |
| Home Decor   | 9000      | 0.25     | 2250             |

Where:

CTR = probability that a customer clicks and purchases

Expected Revenue = CTR × Price

Example:

Expected revenue for Electronics:

**E[R] = 0.45 × 8000 = 3600**

The optimal product is the one with maximum expected revenue.

**Multi-Armed Bandit Formulation**

The problem can be formulated as a K-armed bandit.

At each step *t*:
- Agent selects a product \(a_t\)
- Customer either clicks or does not click
- Revenue is observed
- Agent updates its estimate

Goal:

Maximize total revenue over time

**Reward Function**

The reward at time step \(t\) is defined as:

$$
R_t = \text{Price}(a_t)$ if customer clicks, otherwise $0
$$

Where:

- \(R_t\) = reward at step \(t\)  
- \(a_t\) = recommended product

**Expected Revenue**

For each product \(a\):

$$
E[R_a] = CTR_a \times Price_a
$$

Where:

- \(CTR_a\) = click probability of product \(a\)  
- \(Price_a\) = price of product \(a\)

**Optimal Product Selection**

The optimal product is the one that maximizes expected revenue:

$$
a^* = \arg\max_{a} E[R_a]
$$

**Epsilon-Greedy Policy**

The agent follows the **ε-greedy strategy**.

At each step:

- With probability **ε** → **Explore** (choose a random product)
- With probability **1 − ε** → **Exploit** (choose the best product)

**Mathematical Formulation**

$$
a_t = 
\text{random product with probability } \epsilon,
\ \text{otherwise } \arg\max_a Q(a)
$$

Where:

- \(a_t\) = product selected at step \(t\)  
- \(Q(a)\) = estimated revenue for product \(a\)

**Revenue Estimation (Incremental Mean)**

The agent estimates the **expected revenue per product**.

After each recommendation, the estimated value is updated using the **incremental mean formula**:

$$
Q_{n+1}(a) = Q_n(a) + \frac{1}{N(a)} \left(R - Q_n(a)\right)
$$

Where:

- \(Q(a)\) = estimated revenue for product \(a\)  
- \(N(a)\) = number of times product \(a\) has been recommended  
- \(R\) = observed revenue from the recommendation  

**Convergence**

Over time, the estimate converges to the true expected revenue:

$$
Q(a) \rightarrow CTR_a \times Price_a
$$

Thus, the agent eventually learns the **true expected revenue of each product**.

**Exploration Strategies**

Three exploration strategies are tested.

**1. Fixed Epsilon**

The exploration rate remains constant.

$$
\epsilon = 0.10
$$

Meaning the agent explores **10% of the time throughout training**.

**2. Linear Epsilon Decay**

Exploration gradually decreases over time.

$$
\epsilon_t =
\max\left(
\epsilon_{min},
\epsilon_{start} - \frac{t}{T}(\epsilon_{start} - \epsilon_{min})
\right)
$$

Where:

- \(t\) = current step  
- \(T\) = total training steps  
- \(\epsilon_{start}\) = initial exploration rate  
- \(\epsilon_{min}\) = minimum exploration rate  

---

**3. Exponential Decay**

Exploration decreases exponentially over time.

$$
\epsilon_t =
\max\left(
\epsilon_{min},
\epsilon_{start} \times decay^{t}
\right)
$$

Example:

epsilon_start = 1.0
decay = 0.995

This allows **rapid early exploration followed by strong exploitation**.

**Regret Calculation**

Regret measures the lost revenue caused by selecting sub-optimal products instead of the optimal one.

**Instantaneous Regret**

The regret at time step ''t'' is defined as:

$$
Regret_t = \mathbb{E}[R_{optimal}] - R_t
$$

Where:
* $E[R_{optimal}]$ is the expected reward (revenue) from the optimal product.
* $R_t$ is the reward received at time step ''t''.

**Cumulative Regret**

Total regret accumulated over ''T'' time steps is given by:

$$
Regret_{total} = \sum_{t=1}^{T} (E[R_{optimal}] - R_t)
$$

A lower cumulative regret indicates that the agent quickly learns to select the optimal product and avoids sub-optimal decisions.

**Environment Simulation**

The environment simulates customer behavior when products are shown to users.

**Click Generation**

For each product, a click event is generated using a Bernoulli distribution:

$Click \sim Bernoulli(CTR)$

This means that the probability of a user clicking the product is equal to its click-through rate (CTR):

$P(click) = CTR$

**Revenue Generation**

If the user clicks the product:

$Revenue = Price$

If the user does not click the product:

$Revenue = 0$

Thus, revenue is only generated when a click occurs.

**Metrics Tracked**
* During training we track:
* Recommended product
* Click event
* Revenue per step
* Cumulative revenue
* Total clicks
* Cumulative regret
* Exploration vs exploitation

**Training Setup**

Training runs for:

Total steps = 5000

Three strategies are compared:
* Fixed ε
* Linear decay
* Exponential decay

The agent learns which product maximizes expected revenue.

**Key Insights**

**1 Revenue vs Click Optimization**

Many recommender systems optimize clicks, but this POC shows that optimizing revenue leads to different decisions.

Example

Consider two example products:

{| class="wikitable"
|-
! Product !! CTR !! Price
|-
| Books || High || Low
|-
| Electronics || Moderate || High
|}

Although books have a higher click-through rate (CTR), electronics have a much higher price.  
The agent therefore learns to prefer electronics because the expected revenue depends on both CTR and price.

**Expected Revenue**

The expected revenue of a product is calculated as:

$$
Revenue = CTR \times Price
$$

Since electronics have a higher price, the product may generate greater expected revenue even with a lower CTR.


**2 Exploration is Necessary**

Without exploration the agent may never discover the optimal product.

**3 Decaying Exploration Works Better**

Decay strategies often perform better because:

* Early stage → exploration
* Later stage → exploitation

Final Learning Outcome

After sufficient training, the estimated action-value function converges toward the expected revenue of each product.

$$
Q(a) \approx CTR_a \times Price_a
$$

Where:
* $CTR_a$ is the click-through rate of product *a*.
* $Price_a$ is the price of product *a*.

As learning progresses, the agent updates its value estimates based on observed rewards.  
Eventually, the estimated value <math>Q(a)</math> approaches the true expected revenue for each product.

As a result, the agent correctly identifies and consistently selects the product that generates the highest expected revenue.

**Key takeaway**

Optimizing expected revenue instead of clicks allows the recommender system to make more profitable recommendations.

-------------------------------------------------------------------------------------------------------------------------------------------------------

## POC-06: Stock Trading using Policy Gradient (REINFORCE + Value Baseline)

**Overview**

This Proof-of-Concept demonstrates how Reinforcement Learning can learn trading behaviour in a simulated stock market.

The agent learns:
* When to BUY
* When to SELL
* When to HOLD

using continuous market indicators and policy gradient learning.

Unlike value-based methods (like Q-Learning), this model directly learns a policy:

$\pi(a \mid s)$

which outputs probabilities of trading actions.

**Problem**

**Goal**

Maximize portfolio value over time by learning profitable trading decisions.

The agent interacts with a simulated trending market generated using Geometric Brownian Motion (GBM).

Actions available:

{| class="wikitable"
! Action !! Meaning
|-
| 0 || HOLD
|-
| 1 || BUY
|-
| 2 || SELL
|}

Reinforcement Learning Formulation

The trading problem follows the standard Markov Decision Process (MDP) framework.

State

$s_t = [\text{return}, \text{RSI}, \text{MA ratio}, \text{position}, \text{unrealized PnL}]$

The agent observes 5 continuous indicators:

{| class="wikitable"
! Feature !! Meaning
|-
| Price return || Short-term momentum
|-
| RSI || Overbought / oversold signal
|-
| MA ratio || Trend indicator
|-
| Position || Whether stock is held
|-
| Unrealized PnL || Current profit or loss
|}

Because these values are continuous, a Q-table becomes infeasible.

Example:

10^5 possible states × 3 actions

Therefore we use a Neural Network Policy.

**Market Simulation (Trending GBM)**

The market price follows a Geometric Brownian Motion model with trend regimes.

The price evolves as:

$P_{t+1} = P_t \times e^{r_t}$

| Term | Meaning |
|-----|--------|
| $P_t$ | **Current price** of the asset at time step $t$ |
| $P_{t+1}$ | **Next price** of the asset at time step $t+1$ |
| $r_t$ | **Log return** (continuously compounded return) at time $t$ |
| $e$ | **Euler's number (~2.718)**, used because returns are modeled exponentially |
| $e^{r_t}$ | **Growth factor** that determines how much the price changes |

Where the return is:

$r_t = \mu - \frac{1}{2}\sigma^2 + \sigma \epsilon_t$

| Symbol | Meaning |
|------|---------|
| $\mu$ | Drift (overall trend of the return) |
| $\sigma$ | Volatility (standard deviation of returns) |
| $\epsilon_t \sim N(0,1)$ | Random noise drawn from a standard normal distribution |

This creates realistic stochastic price movement.

Momentum Indicator: RSI

The Relative Strength Index (RSI) measures momentum.

$$
RSI = 1 - \frac{1}{1 + RS}
$$

where

$$
RS = \frac{\text{Average Gain}}{\text{Average Loss}}
$$

Interpretation:

| RSI Value | Meaning |
|----------|---------|
| $RSI > 0.7$ | Overbought |
| $RSI < 0.3$ | Oversold |

**Trend Indicator: Moving Average Ratio**

The agent also observes the distance from the 20-day moving average.

$$
MA\ Ratio = \frac{MA_{20}}{Price} - 1
$$

Example

| Price | MA20 | Ratio |
|------|------|-------|
| 105 | 100 | +5% (uptrend) |
| 95 | 100 | −5% (downtrend) |

**Policy Network (Actor)**

The agent uses a Neural Network policy:

$$
\pi(a \mid s; \theta)
$$

Architecture:

State (5)
   ↓
Dense Layer (128)
   ↓
Dense Layer (128)
   ↓
Action logits (3)

The logits are converted to probabilities via Softmax.

**Softmax Policy**

The probability of selecting action 
𝑎
a is:

$$
P(a \mid s) = \frac{e^{z_a}}{\sum_j e^{z_j}}
$$

Where:

- $z_a$ = Network output (logit) for action $a$
- $P(a \mid s)$ = Probability of selecting action $a$ given state $s$
- $\sum_j e^{z_j}$ = Sum of exponentials of logits for all actions
- The resulting probabilities sum to $1$

Example:

| Action | Probability |
|-------|-------------|
| HOLD  | 0.55 |
| BUY   | 0.30 |
| SELL  | 0.15 |

The agent samples from this distribution during training.

Policy Gradient (REINFORCE)

The policy parameters 
𝜃
θ are updated using policy gradient.

The objective is to maximize expected return:

$$
J(\theta) = \mathbb{E}_{\pi_\theta}[G_t]
$$

The gradient of the objective is:

$$
\nabla J(\theta) = \mathbb{E}[\nabla \log \pi_\theta(a_t \mid s_t) \, G_t]
$$

This means:

* If an action produced high reward, increase its probability.
* If an action produced low reward, decrease its probability.

**Discounted Return**

Future rewards are discounted:

$$
G_t = r_t + \gamma r_{t+1} + \gamma^2 r_{t+2}
$$

Where:

- **$G_t$** = Return starting at time step $t$  
- **$r_t$** = Reward at time step $t$  
- **$\gamma$** = Discount factor $(0 \leq \gamma \leq 1)$  
- **$\gamma^2 r_{t+2}$** = Future reward discounted twice
- $\gamma = 0.99$ — Discount factor

Example

Rewards = [1, 0, 2]

Return at t=0

G0 = 1 + 0.99*0 + 0.99²*2

**Variance Reduction using Baseline**

Policy gradients suffer from high variance.

To reduce variance, we subtract a baseline value function.

Advantage function:

$$
A_t = G_t - V(s_t)
$$

Where:

- **$A_t$** = Advantage at time step $t$  
- **$G_t$** = Observed return  
- **$V(s_t)$** = Predicted value of state $s_t$

If:

A > 0 → action was better than expected

A < 0 → action was worse than expected

This stabilizes training.

**Actor-Critic Structure**

| Component        | Role  |
|------------------|-------|
| Policy Network   | Actor |
| Value Network    | Critic |

**Critic (Value Function)**

The critic estimates the value function:

$$
V(s) = \mathbb{E}[G_t \mid s_t = s]
$$

Where:

- **$V(s)$** = Estimated value of state $s$  
- **$\mathbb{E}$** = Expected value  
- **$G_t$** = Observed return from time step $t$  
- **$s_t$** = State at time step $t$

---

**Critic Training**

The critic is trained using **Mean Squared Error (MSE)** between the predicted value and the observed return.

$$
Loss = (V(s) - G_t)^2
$$

Where:

- **$Loss$** = Training loss for the critic  
- **$V(s)$** = Predicted value of state $s$  
- **$G_t$** = Observed return

**Reward Design**

Trading rewards are carefully shaped.

**SELL reward**

Reward equals realized profit.

Example

Buy price = $100

Sell price = $110

PnL = +10%

Reward also includes duration bonus.

$$
Reward = PnL \times DurationBonus
$$

Where:

- **$Reward$** = Final reward given to the agent  
- **$PnL$** = Profit and Loss from the trade  
- **$DurationBonus$** = Bonus factor based on how long the trade was held

This encourages holding profitable positions longer.

**HOLD reward**

When holding a position:

Reward = price change

Example

| Price | Next Price | Reward |
|------|------------|--------|
| 100  | 101        | +0.01  |
| 100  | 99         | −0.01  |

**Loss Penalty**

If unrealized loss exceeds 2%, the agent receives a penalty.

This teaches the agent to:

cut losing trades quickly

**Exploration using Entropy Bonus**

To avoid premature convergence, an entropy bonus is added.

$$
Loss = -\log \pi(a \mid s) \, A + \beta H(\pi)
$$

Where:

- **$\pi(a \mid s)$** = Policy probability of taking action $a$ in state $s$  
- **$A$** = Advantage value  
- **$H(\pi)$** = Entropy of the policy (encourages exploration)  
- **$\beta = 0.03$** = Entropy regularization coefficient

High entropy encourages exploration of actions.

Action Masking

Invalid actions are prevented.

Examples:

| State            | Allowed Actions |
|------------------|-----------------|
| No position      | HOLD, BUY       |
| Holding stock    | HOLD, SELL      |
| Cooldown active  | HOLD only       |

This prevents illegal trades.

**Cooldown Constraint**

After every trade:

cooldown = 10 steps

This prevents high-frequency over-trading.

**Training Configuration**

| Parameter           | Value |
|---------------------|-------|
| Episodes            | 300   |
| Steps per episode   | 120   |
| Discount factor     | 0.99  |
| Policy LR           | 3e-4  |
| Value LR            | 8e-4  |

Each episode simulates 120 trading days.

**Evaluation Strategy**

During training:

Action ~ π(a|s)

During evaluation:

Action = argmax π(a|s)

This produces a deterministic trading strategy.

**Benchmark: Buy and Hold**

Performance is compared to a Buy & Hold strategy.

Buy & Hold return:

$$
Return = \frac{P_{final} - P_{initial}}{P_{initial}}
$$

Alpha is:

$$
\alpha = Return_{RL} - Return_{BuyHold}
$$

Example Trading Output

Example evaluation log:

Step 32 | BUY @ $103.25

Step 54 | SELL @ $110.70 | held 22 steps

Example results:

Policy NN : $12,400 (+24%)

Buy & Hold: $11,100 (+11%)

Alpha: +13%

The RL policy learns to time entries and exits.

**Key Takeaways**

* Policy gradient methods scale better than Q-tables for continuous states
* Reward design is critical in financial RL
* Baseline value functions reduce variance
* Action masking prevents unrealistic trading

-------------------------------------------------------------------------------------------------------------------------------------------------------

## POC-07: Fraud Detection using PPO with Bernoulli Policy

**Overview**

> This Proof-of-Concept demonstrates how Reinforcement Learning can solve a fraud detection problem using Proximal Policy Optimization (PPO).

> Instead of treating fraud detection as a traditional classification task, we frame it as a sequential decision-making problem.

For each transaction the RL agent must decide:

| Action | Meaning            |
|--------|--------------------|
| 0      | Allow transaction  |
| 1      | Block transaction  |

The agent learns a policy that maximizes expected reward, where the reward reflects the cost of fraud vs customer friction.

Problem Definition

Goal

Detect fraudulent transactions while minimizing false alarms.

The agent observes transaction features and decides whether to allow or block the transaction.

State representation:

s = [amount, time_of_day, velocity, geo_risk, device_trust]

These features simulate realistic fraud signals.

**Reinforcement Learning Formulation**

The fraud detection problem follows the Markov Decision Process (MDP) structure.

**State**

The state at time step *t* is represented as:

s_t ∈ R^5

This means the state vector contains **5 numerical features** describing the current transaction.

**Where:**

| Symbol | Meaning |
|-------|--------|
| s_t | State vector at time step *t* |
| R^5 | Five-dimensional real-valued feature space |

Each state consists of the following features:

| Feature | Meaning |
|--------|--------|
| Amount | Transaction amount |
| Time of day | Transaction time |
| Velocity | Transaction frequency |
| Geo risk | Geographic anomaly |
| Device trust | Device reliability |

**Action**

Binary action:

a ∈ {0,1}

| Action | Meaning |
|-------|---------|
| 0 | Allow |
| 1 | Block |


**Bernoulli Policy**

Because the action space is binary, the policy follows a Bernoulli distribution.

Probability of blocking a transaction:

$$
\pi_\theta(a \mid s) = \text{Bernoulli}(p)
$$

Where:

$$
p = \sigma(z)
$$

- **p** – Probability of taking action 1 (Block).  
- **σ(·)** – Sigmoid activation function.  
- **z** – Output (logit) produced by the neural network.

The sigmoid function converts the neural network **logits** into a probability value between **0 and 1**.

Sigmoid Function

$$
y = \frac{1}{1 + e^{-x}}
$$

This function maps any real number to the range [0,1], which represents the probability of blocking the transaction.

Example:

| Logit | Probability |
|------|-------------|
| -2   | 0.12        |
| 0    | 0.50        |
| 2    | 0.88        |

Actor-Critic Architecture

The PPO agent consists of two neural networks.

| Network | Role |
|--------|------|
| Actor  | Outputs action probability |
| Critic | Estimates value function |

**Actor Network**

The actor represents the policy:

$\pi_{\theta}(a \mid s)$

Architecture:

State (5 features)
      ↓
Dense Layer (64)
      ↓
Tanh
      ↓
Dense Layer (64)
      ↓
Tanh
      ↓
Output Logit
      ↓
Sigmoid → Bernoulli Policy


Output:

P(Block | state)

**Critic Network**

The critic estimates the state value function:

$V(s)$

**Definition**

$V(s) = E[G_t \mid s_t = s]$

This predicts the expected future reward from a given state.


**Reward Function**

Fraud detection is a cost-sensitive problem, so rewards are asymmetric.

|| Outcome || Reward || Explanation ||
| True Positive (fraud blocked) | +2.0 | Correctly stopped fraud |
| True Negative (legit allowed) | +0.5 | Correct transaction |
| False Negative (fraud allowed) | −2.0 | Most costly mistake |
| False Positive (legit blocked) | −0.8 | Customer friction |

Reward lookup:

Reward = R(is_fraud, action)

Future rewards are discounted using factor $\gamma$.

The discounted return at time step $t$ is:

$$
G_t = r_t + \gamma r_{t+1} + \gamma^2 r_{t+2}
$$

Where:

- **$G_t$** = Return starting at time step $t$  
- **$r_t$** = Reward at time step $t$  
- **$\gamma$** = Discount factor (0 ≤ γ ≤ 1)  
- **$r_{t+1}, r_{t+2}$** = Future rewards discounted by γ and γ²

Typical value:

γ = 0.99

This encourages the agent to consider long-term effects of decisions.

**Generalised Advantage Estimation (GAE)**

PPO uses Generalised Advantage Estimation to compute advantages.

TD Error and Advantage Calculation

**Step 1: Compute the TD Error**

$$
\delta_t = r_t + \gamma V(s_{t+1}) - V(s_t)
$$

Where:

- **$\delta_t$** = Temporal Difference (TD) error at time step $t$  
- **$r_t$** = Reward at time step $t$  
- **$V(s_t)$** = Estimated value of current state $s_t$  
- **$V(s_{t+1})$** = Estimated value of next state $s_{t+1}$  
- **$\gamma$** = Discount factor


**Step 2: Compute Advantage Recursively**

$$
A_t = \delta_t + \gamma \lambda A_{t+1}
$$

Where:

- **$A_t$** = Advantage at time step $t$  
- **$\lambda$** = GAE smoothing factor (0 ≤ λ ≤ 1)  
- **$A_{t+1}$** = Advantage at next time step

Where:

| Parameter | Meaning                     |
|-----------|-----------------------------|
| γ         | Discount factor             |
| λ         | Bias-variance trade-off     |

Typical values:

γ = 0.99

λ = 0.95

GAE reduces variance in policy gradients.

**PPO Policy Update**

PPO improves training stability by limiting how much the policy can change per update.

Define the importance sampling ratio:

$$
r_t(\theta) = \frac{\pi_{\theta}(a_t \mid s_t)}{\pi_{\theta_{old}}(a_t \mid s_t)}
$$

Where:

- **$r_t(\theta)$** = Probability ratio at time step $t$  
- **$\pi_{\theta}(a_t \mid s_t)$** = Current policy probability of action $a_t$ given state $s_t$  
- **$\pi_{\theta_{old}}(a_t \mid s_t)$** = Old policy probability of the same action


**The clipped PPO objective is defined as:**

$$
L_{clip}(\theta) = \mathbb{E} \Big[ \min \big( r_t(\theta) A_t, \, \text{clip}(r_t(\theta), 1-\epsilon, 1+\epsilon) A_t \big) \Big]
$$

Where:

- **$L_{clip}(\theta)$** = Clipped PPO loss  
- **$r_t(\theta)$** = Probability ratio $\frac{\pi_{\theta}(a_t \mid s_t)}{\pi_{\theta_{old}}(a_t \mid s_t)}$  
- **$A_t$** = Advantage at time step $t$  
- **$\epsilon$** = Clipping parameter (typically small, e.g., 0.1–0.3)  
- **clip(x, 1-\epsilon, 1+\epsilon)** = Clips $x$ to be within $[1-\epsilon, 1+\epsilon]$

Where:

ε = 0.2

Clipping prevents large policy updates.

**Value Function Loss**

The critic is trained using Mean Squared Error.

$$
LVF = (V(s) - R)^2
$$

Where:

- **$LVF$** = Loss for the value function (critic)  
- **$V(s)$** = Predicted value of state $s$  
- **$R$** = Observed return

This helps the critic accurately estimate expected returns.


**Entropy Bonus**

To encourage exploration, PPO adds an entropy bonus.

$$
L_{entropy} = H(\pi)
$$

Where:

- **$L_{entropy}$** = Entropy loss  
- **$H(\pi)$** = Entropy of the policy $\pi$ (encourages exploration)

Where entropy is:

$$
H(p) = -p \log p - (1 - p) \log (1 - p)
$$

Where:

- **$H(p)$** = Entropy of the Bernoulli distribution  
- **$p$** = Probability of action 1

Higher entropy means the agent is less certain about actions, encouraging exploration.

**Total PPO Loss**

The full training objective is:

$$
L = -L_{clip} + c_1 L_{VF} - c_2 H(\pi)
$$

Where:

- **$L$** = Total loss for PPO  
- **$L_{clip}$** = Clipped policy loss  
- **$L_{VF}$** = Value function loss  
- **$H(\pi)$** = Policy entropy  
- **$c_1, c_2$** = Coefficients balancing value and entropy terms

| Parameter | Meaning           |
|-----------|-----------------|
| $c_1$     | Value loss weight |
| $c_2$     | Entropy weight    |

Typical values:

value loss coef = 0.5

entropy coef = 0.03

**Neural Network Initialization**

The model uses orthogonal initialization.

Benefits:

* Stabilizes gradient flow
* Reduces training variance
* Improves convergence speed

**Gradient Clipping**

To prevent unstable updates, gradients are clipped.

$$
\|g\| \leq 0.5
$$

Where:

- **$g$** = Gradient vector  
- The norm of the gradient is clipped to **0.5** to stabilize training.

This prevents exploding gradients.

**Training Configuration**

| Parameter      | Value  |
|----------------|--------|
| Episodes       | 400    |
| Batch size     | 512    |
| PPO epochs     | 5      |
| Mini batch     | 128    |
| Actor LR       | 3e-4   |
| Critic LR      | 1e-3   |
| Discount γ     | 0.99   |
| GAE λ          | 0.95   |

**Threshold Tuning**

The policy outputs a probability of blocking:

P(block | state)

Instead of using a fixed threshold of 0.5, we tune it to maximize F1 score.

Classification rule:

Block if probability ≥ threshold

Threshold is chosen using validation data.


**Evaluation Metrics**

Performance is measured using:

| Metric    | Meaning                                           |
|-----------|---------------------------------------------------|
| Precision | How many blocked transactions were truly fraud    |
| Recall    | How many fraud transactions were detected         |
| F1 Score  | Balance of precision and recall                   |
| Accuracy  | Overall classification accuracy                   |

F1 score formula:

$$
F1 = \frac{2 \cdot P \cdot R}{P + R}
$$

Where:

- **$P$** = Precision  
- **$R$** = Recall

Where:

P = Precision
R = Recall

**Example Inference Output**

Example prediction:

Amount: $2400

Time: 02:15

Velocity: High

Geo Risk: High

Device Trust: Low


P(Block) = 0.91

Action = BLOCK

Correct decision → fraud prevented.

This experiment shows how RL can be applied to fraud detection systems.

Key capabilities:

* Learning probabilistic fraud policies
* Handling imbalanced datasets
* Optimizing business cost functions
* Using PPO for stable policy learning

**Key Takeaways**

1. PPO is highly stable for policy optimization
2. Bernoulli policies are ideal for binary decisions
3. GAE improves policy gradient efficiency
4. Reward design is critical in fraud detection

-------------------------------------------------------------------------------------------------------------------------------------------------------

## POC-08: Reward Curve Visualization & Evaluation — Fraud Detection using PPO

**Overview**

This POC demonstrates the application of Proximal Policy Optimization (PPO) for fraud detection. Unlike traditional classifiers that minimize cross-entropy loss, PPO formulates fraud detection as a reinforcement learning problem, where the agent learns to take actions that maximize business-aligned rewards.

Key objectives:

* Detect fraud with priority.
* Visualize **reward convergence**.
* Evaluate policy performance using precision, recall, F1, and accuracy.

A synthetic fraud dataset is used to enable controlled experimentation and avoid privacy concerns.

**Characteristics:**
* Samples: 6,000
* Features: 20
* Informative features: 12 (carry predictive signal)
* Redundant features: 4 (correlated noise)
* Fraud rate: 8% (to mimic realistic class imbalance)

Key point: Using a synthetic dataset allows us to define the fraud imbalance explicitly, which is critical for evaluating reward-sensitive RL models.

**PPO Policy Network**

The policy network outputs a probability distribution over actions (fraud or legitimate) instead of deterministic class labels.

Architecture:

* Input layer: 20 features
* Dense hidden layers: 64 → 32 neurons with ReLU activations
* Output layer: 2 neurons with Softmax (produces probabilities)

Why Softmax?

To generate a stochastic policy, which PPO requires.

Each output represents the probability of selecting each class (legitimate or fraud).

**Reward Function**

PPO uses business-aligned rewards to train the agent. The reward is designed to penalize missing fraud more than false alarms.

| Prediction      | Actual | Reward |
|-----------------|--------|--------|
| True Positive   | Fraud  | +6     |
| True Negative   | Legit  | +2     |
| False Positive  | Legit  | -4     |
| False Negative  | Fraud  | -10    |

Mathematical Representation:

$$
R(a, y) =
\begin{cases}
+6, & \text{if } a=1 \wedge y=1 \ (\text{True Positive}) \\
+2, & \text{if } a=0 \wedge y=0 \ (\text{True Negative}) \\
-4, & \text{if } a=1 \wedge y=0 \ (\text{False Positive}) \\
-10, & \text{if } a=0 \wedge y=1 \ (\text{False Negative})
\end{cases}
$$

Where:

- **$a$** = Action taken by the agent (1 = Block, 0 = Allow)  
- **$y$** = Actual label (1 = Fraud, 0 = Legit)  
- **$R(a,y)$** = Reward received

Interpretation:

* True positives are highly rewarded → catches fraud.
* False negatives are heavily penalized → missing fraud is costly.
* True negatives and false positives are secondary, reflecting real-world business trade-offs.

**PPO Algorithm**

It improves stability by clipping the policy update.

Core concepts:
1. Stochastic Policy: Agent samples actions based on probabilities.
2. Advantage Function: Measures how much better an action is than the baseline:

$$
A(s, a) = R(s, a) - \text{baseline}
$$

Where:

- **$A(s, a)$** = Advantage of taking action $a$ in state $s$  
- **$R(s, a)$** = Reward for taking action $a$ in state $s$  
- **baseline** = Reference value (e.g., average reward or value function) used to reduce variance

> * Here, baseline = mean reward (no critic used).
> * Advantages are normalized to stabilize learning.

3. Clipped Surrogate Objective: Prevents large policy updates:

$$
L_{CLIP} = \mathbb{E} \Big[ \min \big( r(\theta) A, \, \text{clip}(r(\theta), 1-\epsilon, 1+\epsilon) A \big) \Big]
$$

Where:

- **$L_{CLIP}$** = Clipped policy loss  
- **$r(\theta)$** = Probability ratio $\frac{\pi_{\theta}(a \mid s)}{\pi_{\theta_{old}}(a \mid s)}$  
- **$A$** = Advantage  

$$
r(\theta) = \frac{\pi_{\theta}(a \mid s)}{\pi_{\text{old}}(a \mid s)}
$$

Where:

- **$r(\theta)$** = Probability ratio at current time step  
- **$\pi_{\theta}(a \mid s)$** = Current policy probability of action $a$ given state $s$  
- **$\pi_{\text{old}}(a \mid s)$** = Previous (old) policy probability of the same action

**Effect:**

* Rewards stable updates
* Avoids destructive large gradient steps

**Reward Curve & Convergence**

**Reward Tracking:**

* Each episode produces a mean reward, reflecting overall policy performance.
* A moving average smooths fluctuations to visualize trends.

**Convergence Criteria:**

* Compute standard deviation of rewards in last 20 episodes
* If std < threshold (e.g., 5), the model is considered stable

**Visualization Insights:**

* Increasing moving average → learning is progressing
* Plateau → convergence reached
* High variance → unstable learning

**Evaluation Metrics**

After training, the policy is evaluated deterministically (argmax of probabilities).

Metrics used:

* Precision: How many detected frauds are actually fraud
* Recall: How many real frauds are detected
* F1-score: Harmonic mean of precision & recall
* Accuracy: Overall correct predictions

Example Results (Synthetic Dataset):

| Metric    | Value |
|-----------|-------|
| Precision | 0.88  |
| Recall    | 0.75  |
| F1        | 0.81  |
| Accuracy  | 0.92  |

**Insight:**

* High precision → fewer false alarms
* Recall < precision → model prioritizes avoiding costly missed frauds

**Key Learnings**

* PPO effectively handles imbalanced datasets using reward shaping.
* Business-aligned rewards ensure the model optimizes for financial impact, not just accuracy.
* Reward curve analysis provides a diagnostic tool to monitor training stability.
* Even without a critic network, PPO can learn robust policies in highly imbalanced scenarios.

-------------------------------------------------------------------------------------------------------------------------------------------------------




