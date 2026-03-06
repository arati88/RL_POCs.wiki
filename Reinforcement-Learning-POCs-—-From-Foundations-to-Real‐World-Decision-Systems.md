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
    
$s_{t+1} = P(s_t, a_t)$

Where:

- $s_t$ : current state
- $a_t$ : action taken by the agent
- $s_{t+1}$ : next state
- $P(\cdot)$ : transition function

This equation represents how the environment evolves over time.

**Reward Signal**

The agent receives a reward:

$r_t = R(s_t, a_t)$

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

$G_t = r_t + \gamma r_{t+1} + \gamma^2 r_{t+2} + ...$

Return represents the total future reward an agent expects to receive.

Where:

* $G_t$ = total return from time step $t$
* $r_t$ = reward at time step $t$
* $\gamma$ = discount factor

The discount factor satisfies:

$0 \leq \gamma \leq 1$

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

$(S, A, P, R, \gamma)$

**Components of MDP**

* State ($S$) represents the current situation of the environment.
* Action ($A$) represents the decisions the agent can take.
* Transition Probability ($P$) determines how the environment moves from one state to another.
* Reward Function ($R$) provides feedback after an action is taken.
* Discount Factor ($\gamma$) controls how much future rewards influence current decisions.


**Markov Property**

The Markov Property states that the future state depends only on the current state and action, not on the entire past history.

**Mathematically:**

$P(s_{t+1} \mid s_t, a_t)$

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

$(S, A, P, R, \gamma)$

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

**State  ||           Action    ||    Purchase Probability**

Neutral ||         NoCoupon  ||           0.20

Neutral ||         GiveCoupon ||          0.45

CouponAddict  ||   NoCoupon       ||      0.05

CouponAddict  ||   GiveCoupon     ||      0.60

NormalBuyer   ||   NoCoupon     ||        0.65

NormalBuyer   ||   GiveCoupon     ||      0.70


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

**Scenario || Reward**

Purchase without coupon || 10

Purchase with coupon || 7

No purchase || 0

This models the long-term effect of marketing decisions on customer behavior.


**Customer State Transitions**

Customer behavior evolves over time depending on marketing actions.

Transition probability:

$P(s_{t+1} \mid s_t, a_t)$

Where:

* $s_t$ : Current state
* $a_t$ : Action taken at time $t$
* $s_{t+1}$ : Next state
* $P$ : Transition probability

