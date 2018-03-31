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
4) **One Night Werewolf** - Repeat experiment 3 but allowing each agent to signal an intent to the other agents. Each agent can choose to either lie or not to lie. How does this change the outcome of iterated Prisoner's Dilemma? What if we add a third Agent C? What if each agent has a predefined level of trustworthiness that is known by them alone and allows them to lie about their intent only a certain fraction of the time? What if some percentage of the time an agent's intended signal is distorted (i.e. the communication mode is lossy as is true of the English language)?
5) **Alien Invasion** - Agent A, Agent B, and SuperAgent C live in a nxn grid world with obstacles. The goal state for Agent A and Agent B is to 'capture' SuperAgent C. SuperAgent C has complete knowledge of the environment and the locations of Agent A and B. Will Agent A and B learn to cooperate to capture the more technologically advanced Agent C?

### Applied Statistical Methods
* (Group 1) Monte Carlo tree search
* (Group 2) Markov Chain Monte Carlo, resampling methods, and optimization

## Project Plan
**Meeting Time**: Mondays 5-7pm - 4/2, 4/9, & 4/16

1. Thursday, March 29th - Start
2. Saturday, April 7th - Build experiments 1-5
3. Sunday, April 8th - Finish Part 2 Project Proposal
4. Sunday, April 15th - Finish
5. Wednesday, April 18th - Present
6. Sunday, April 29th - Finish written project report
7. Wednesday, May 4th - Written project report deadline

**Implementation Assignments**

* Experiment 0 (Demo): Bliss Chapman
* Experiment 1: Varsha Subrahmanyam
* Experiment 2: Karen Zhang
* Experiment 3: Varsha Subrahmanyam
* Experiment 4: Linzi Meng
* Experiment 5: Hongru Yang