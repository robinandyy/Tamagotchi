Meagan Mann 20mmm27@queensu.ca
Robin Andersen 19risa@queensu.ca

# Tamagotchi PDDL Model

This project models a simple **Tamagotchi-style virtual pet**.  
The Tamagotchi has **hunger**, **sleepiness**, and **unhappiness** levels that change over time depending on what mode it is in. The goal is to keep it alive and balanced long enough to meet healthy thresholds and finish the game.

---

##  Concept

The Tamagotchi switches between:
- **Feed Mode** (reduces hunger, reduces unhappiness, increases sleepiness)
- **Sleep Mode** (reduces sleepiness, reduces unhappiness, increases hunger)

Modes automatically change when a **global countdown timer** hits zero.

The pet also has:
- A **location**: `kitchen` (to eat) or `bed` (to sleep)
- A condition for **finishing** the task when hunger, sleepiness, and unhappiness are all low.

---

**Command:**

```bash
enhsp-2020 --domain tamagotchi_domain.pddl --problem tamagotchi_problem.pddl -sp plan.out
