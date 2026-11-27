---
layout: page
title: Artifact 2 - Data Structures and Algorithms
---

# Pirate Intelligent Agent
**Enhancement Category:** Data Structures and Algorithms
**Technologies Used:** Jupyter Notebook, Python

### Repository & Live Links
* **[View Original Code (Before Enhancements)](https://github.com/saicganti/CS370-sai-g/tree/main)**
* **[View Enhanced Code (After Enhancements)](https://github.com/saicganti/CS370-sai-g/tree/enhanced)**

---


## Artifact Narrative

### 1. Artifact Description
The artifact is a Jupyter Notebook (Gantimahapatruni_Saicharan_MilestoneTwo.ipynb) from the CS370-sai-g GitHub repository, which is an agent built using the concept of deep Q-learning, a type of reinforcement learning used to navigate an 8 by 8 matrix Maze (TreasureMaze) to find the treasure goal. This project initially came up during my CS 370 coursework.

### 2. Justification & Skills Demonstrated
This artifact is featured within the ePortfolio as it illustrates reinforcement learning in action and decision-making process of sequential algorithms in an interactive grid. It goes beyond pre-written scripts by using iteration of neural network training and policy checking in practice. The important parts that show my knowledge of algorithms and data structures are experience replay buffer (GameExperience) which keeps and samples state-action-reward-next-state tuples, epsilon-greedy exploration and exploitation policy based on valid actions in a maze, cloning of target network weights (target_model) for stabilization of Q-value targets, and full validation of state with completion_check function.


For improvement of the artifact, I modified the qtrain training routine in four different ways: the requirement of contiguous float32 NumPy array before running train_step to accelerate tensor operations, the synchronization of target_model weights to stabilize learning process, the adaptive epsilon decay depending on current win rate and loss, and a high threshold of win rate in combination with full-board completion check to perform early stopping only when the whole maze is solved, not a one run.


The improvements were successful in meeting the outcomes that were expected for the course, specifically the third and fourth outcomes with respect to algorithms and industry-standard tools. Through weighing the trade-off between memory cost and improved stability and efficiency, this project has proven its ability to use algorithms while making appropriate compromises. 


Additionally, through the use of TensorFlow, Keras, and NumPy to take a reinforcement learning framework and convert it to an effective and validated training process, the project shows how well-founded approaches can be used to provide computing solutions. There were no changes necessary in the outline of the outcome coverage for this project, although the code walk-through and maze output visualization have helped with technical communication.

### 3. Reflection on the Enhancement Process
Considering the experience of tweaking and improving the artifact made me appreciate how dependent reinforcement learning convergence becomes on such things as data representation, memory structure, stabilizing of the target network, and exploration scheduling. Refining the code made me understand the importance of an automated test over all valid starting cells because only a high rolling win rate does not imply that we have found the general solution to the problem. The main problems I faced while improving the algorithm included tuning the exploration/exploitation ratio in order to avoid local minima and never-ending loops, optimizing batch tensor operations to ensure reasonable training speed on CPU, and controlling early stopping events.
