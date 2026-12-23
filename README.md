# Labrador

**A world simulation in which agents learn by trying things and by watching each other.**

![Labrador: how does knowledge spread?](assets/cover.jpg)

Labrador is a virtual world lab. It started under the Turkish name *Sanal Dünya* ("virtual world"), which the interface still shows. The agents start with basic needs and almost no knowledge. They have to find out what is edible, which materials can be combined and whom to copy. The question behind it: how does knowledge appear, and how does it spread?

> This repository is the project page. The source code is private.

## What it does

- **Learning without a script.** Agents discover through their own attempts, by observation and by being told.
- **Experiments.** Run two conditions over the same random seeds and compare them, including confidence intervals.
- **Timeline.** Go back to any point, change one thing and continue in a separate branch.
- **Choice of mind.** Rule-based agents, or language models running locally through Ollama.
- **3D studio.** Edit terrain, inspect agents and follow events in the browser.

![The studio: a valley with agents, their needs and a timeline](assets/studio.jpg)

<sub>The studio. The interface is in Turkish.</sub>

## An example experiment

*What changes when agents cannot learn by watching?* Five agents, 20 seeds per condition.

| Per agent, difference without observation | Mean | About 95 % interval |
| --- | ---: | --- |
| Learned by watching | −0.73 | −0.93 to −0.53 |
| Learned by being told | +0.17 | 0 to 0.34 |
| New knowledge in total | −0.28 | −0.56 to 0.001 |
| Survival | 0 | −0.03 to 0.03 |

Without observation, agents seem to talk a little more, but this does not clearly make up for the loss. The effect on total knowledge is borderline, and survival did not change. The sample is small, so this is a hint and not a proof.

## How it is built

- **Deterministic core.** The same seed and inputs always produce the same world. Random numbers and clocks from the system are forbidden in the core by a lint rule.
- **Event log as the truth.** The state can be rebuilt from the log at any time.
- **Model answers are inputs.** They are recorded, so a replay never calls the model again. If a model fails or answers nonsense, the rules take over.
- **Tests.** 90 automated tests for the simulation core, including determinism and replay.

TypeScript, Three.js, Rapier, Vitest, Ollama.

## Limits

Results hold inside the simulation only. The agents have not invented anything new to humans, and the self-learning experiment showed no clear advantage so far. The interface is in Turkish.
