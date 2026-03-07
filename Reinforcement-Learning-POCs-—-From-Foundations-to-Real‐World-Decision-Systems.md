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