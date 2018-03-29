# WarGames Project Proposal
* Bliss Chapman (nbchapm2)
* Varsha Subrahmanyam (varsha2)
* Hongru Yang (hyang87)
* Linzi Meng (lmeng10)
* Karen Zhang (nzhang29)

## Problem Formulation
We propose the use of reinforcement learning as a model of behavior for a rational agent operating in a partially observed environment. Note that the environment often includes other agents. We then vary the properties of the environment and agent models and study the resulting interaction through statistical simulation.

## Experiments
1) **Shoot Out** - Agent A and Agent B live in a nxn grid world with a single overlapping path to a goal state. Agent A and Agent B can either 1) stay still 2) move in any of the 4 cardinal directions or 3) _attack_ in any of the 4 cardinal directions. Only one agent can stay in the goal square. Will Agent A and Agent B learn to attack one another to maximize their individual reward?
2) **Pas de Deux** - Agent A and Agent B again live in a nxn grid world. This time a reward is only achieved if both agents occupy squares that are mirror images of each other. Over time, the reward derived from staying in a goal state decreases and a rational agent would move to another square. Will Agent A and Agent B learn to mirror each other's actions to achieve maximal reward?
3) **Prisoner's Dilemma** - Agent A and Agent B live in a simple world that simulates the conditions of [Prisoner's Dilemma](https://en.wikipedia.org/wiki/Prisoner%27s_dilemma). Will Agent A and Agent B learn to cooperate in a single iteration of Prisoner's Dilemma? What if we increase the number of iterations of Prisoner's Dilemma? What if the number of total iterations of Prisoner's Dilemma is known by the agents?
4) **One Night Werewolf** - Repeat experiment 3 but allowing each agent to signal an intent to the other agents. Each agent can choose to either lie or not to lie. How does this change the outcome of iterated Prisoner's Dilemma? What if we add a third Agent C? What if each agent has a predefined level of trustworthiness that is known by them alone and allows them to lie about their intent only a certain fraction of the time?
5) **Alien Invasion** - Agent A, Agent B, and SuperAgent C live in a nxn grid world with obstacles. The goal state for Agent A and Agent B is to 'capture' SuperAgent C. SuperAgent C has complete knowledge of the environment and the locations of Agent A and B. Will Agent A and B learn to cooperate to capture the more technologically advanced Agent C?

### Applied Statistical Methods
* (Group 1) Monte Carlo tree search
* (Group 2) Markov Chain Monte Carlo, resampling methods, and optimization

## Project Plan
1. Start Thursday, March 29th
2. Build experiments 1-5 by Saturday, April 7th
3. Finish Part 2 Project Proposal by Sunday, April 8th
4. Finish by Sunday, April 15th
5. Presentation is on Wednesday, April 18th
6. Finish written project report by Sunday, April 29th
7. Written project report due Wednesday, May 4th

**Implementation Assignments**

* Experiment 0 (Demo): Bliss Chapman
* Experiment 1: Varsha Subrahmanyam
* Experiment 2: 
* Experiment 3: 
* Experiment 4: 
* Experiment 5: 

**Meeting Time**

Mondays 5-7pm - 4/2, 4/9, & 4/16
