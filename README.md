# 370
# CS 370 Current/Emerging Trends in Computer Science: Pirate Intelligent Agent

**Author:** John Glody Kubikula Ve Mambu
**School:** Southern New Hampshire University

This folder holds my Project Two notebook for CS 370, `John-Glody_Kubikula_ProjectTwo.ipynb`. In this treasure hunt game, a pirate agent uses deep Q-learning to find the treasure in an 8 × 8 maze. My finished agent reached a 100% win rate and passed the completion check at epoch 236. This means it can reach the treasure from every free cell in the maze.

## Reflection

### The work I did on this project

**Code I was given:**
- `TreasureMaze.py`, which defines the maze environment, the rewards, and the moves the pirate can make.
- `GameExperience.py`, which stores past moves in a replay memory and prepares training data.
- The notebook itself, with the maze, the hyperparameters, and these helper functions:
  - `show()` draws the maze.
  - `play_game()` plays one game with the trained model.
  - `completion_check()` tests the model from every starting cell.
  - `build_model()` builds the neural network: two hidden layers with PReLU, the Adam optimizer, and mean squared error loss.
  - `train_step()` runs one training update.
- The setup part of `qtrain()`, including the target network.

**Code I wrote:** the deep Q-learning loop inside `qtrain()`. For each epoch, my code:
1. Resets the pirate at a random free cell and gets the starting state.
2. Picks each move with an **epsilon-greedy** strategy: a random valid move when exploring, or the move with the highest predicted Q-value when exploiting.
3. Applies the move, records wins and losses, and stores each move in the replay memory.
4. Trains the network on random batches from the replay memory. Training starts only after the memory has enough moves stored, and it runs every few moves instead of after every single move. I made this change after feedback from my instructor, and it made training more stable.
5. Copies the main network's weights to the target network at a regular interval, and lowers epsilon as the pirate gets better.
6. Stops when the win rate reaches 100% **and** the model passes `completion_check()`, so a lucky streak cannot end training early.

### What do computer scientists do and why does it matter?

Computer scientists turn real problems into problems that a computer can solve. Then they build, test, and improve the solutions. This matters because software now runs almost every part of life, including banking, healthcare, transportation, and communication. A field like AI makes this even more important. In this project, I did not write rules telling the pirate where to go. I designed a way for it to learn from experience. The same idea is used in robotics, recommendation systems, and self-driving cars. Computer scientists make these systems possible, and they are also responsible for making them reliable and safe.

### How do I approach a problem as a computer scientist?

First, I make sure I understand the problem and the tools I have. Before writing `qtrain()`, I read `TreasureMaze.py` and `GameExperience.py` to see what each method does. Then I break the problem into small steps. The pseudocode helped me map each step (reset, choose a move, act, remember, train) to a few lines of code. After that, I test and measure. I watched the loss and the win rate on each epoch, changed the hyperparameters, and used feedback to improve my training loop. Finally, I validate the result with a strong test, not only the easy one. A 100% win rate alone was not enough, so I also required the completion check to pass.

### What are my ethical responsibilities to the end user and the organization?

To the end user, I am responsible for building systems that are safe, fair, and honest about what they can and cannot do. An AI agent learns from its rewards and its data. If those are badly designed or biased, the agent can learn harmful behavior. That is why I must test a model in many situations before anyone depends on it, just as I tested the pirate from every starting cell. I must also protect users' privacy and their data, which is especially important to me because I plan to specialize in cybersecurity.

To the organization, I am responsible for writing code that is clear, documented, and maintainable. I must report results truthfully, including limits and failures, and follow security best practices so the system does not create legal or reputational risk. When AI makes decisions that affect people, the organization must be able to explain how those decisions are made. As a developer, I need to make that possible.
