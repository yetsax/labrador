# Labrador

**A virtual world for studying how independent AI agents learn, survive and build knowledge together.**

![Labrador Studio: a valley with a river, trees and ten agents, with lists and a timeline around it](assets/studio.jpg)

Labrador is a multi-agent simulation and experiment platform. Each agent starts with needs, abilities and limited knowledge. It explores, learns by trial and error, watches others, talks and remembers. You can run the same world twice, change one condition and compare.

> This repository is the project page. The source code is private. The page describes version 1 (December 2026). I am still developing the project.

## The question behind it

How do individuals with limited knowledge and different abilities learn, develop and create shared knowledge in one common world?

## What it can be used for

- **AI research:** compare how agents decide, remember and adapt.
- **Cognitive science:** compare learning by trying with learning by watching.
- **Social simulation:** see how knowledge spreads and what scarcity does to a group.
- **Robotics:** try out exploration and coordination. Real robots would also need realistic sensors and physics.
- **Games:** characters and communities that develop without the player.

## How it works

- **Every world can be repeated.** The same starting number and settings always give the same world, so two runs differ only in what was changed on purpose.
- **Time can be split.** Stop at any moment, change something and compare the two futures.
- **Everything can be inspected.** Every agent, design and event can be opened, down to why a device failed its test.
- **You can walk in.** Explore the same valley on foot, survive in it, or build freely with beams, disks and joints.
- **It runs in the browser**, without a server or an account.

![Free mode: two beams and a metal disk, joined by hinges](assets/free.jpg)

## Experiment 1: learning by watching

![The first version: a forest with five agents, next to a table that compares two worlds](assets/first.jpg)

The first version of Labrador is a forest with five agents. In 1,000 pairs of worlds, survival after three days fell from 61 % to 54 % when nobody could learn by watching others (difference 7.4 points, 95 % interval 6.0 to 8.8). Without speech it was 60 %, too close to call.

## Experiment 2: learning from experience

**First, the agents did not learn.** In 400 worlds, choosing from memory was no better than choosing by chance. The reasons:

- They forgot every test that gave no clear result, almost half of them.
- They chased the biggest effect instead of the best chance to pass.
- They kept their results to themselves.
- They compared different shapes, but always from the same few materials.

I changed these four things and measured again, in 400 worlds that I had not used while working on the method. Ten agents, four days. Every condition starts from the same worlds, and "by chance" picks from the same options.

| Devices per world | Passed the maker's own test | More than by chance, 95 % interval | Passed the common test | More than by chance, 95 % interval |
| --- | ---: | ---: | ---: | ---: |
| By chance | 8.5 | | 6.2 | |
| Learning alone | 11.9 | +3.4 (3.0 to 3.8) | 8.3 | +2.1 (1.7 to 2.4) |
| Learning together | 13.9 | +5.4 (5.0 to 5.8) | 8.9 | +2.6 (2.3 to 3.0) |

Learning together was ahead of chance in 358 worlds, equal in 14 and behind in 28.

The maker's own test uses the goal the agent chose. The common test is the same for every device: does the wind push it further than its first part alone, here and in three other winds?

## Experiment 3: how far does a discovery travel?

I followed every device that passed its test on day 1 for three more days, again in 400 new worlds.

| | People ask before they build | People tell each other at every meeting |
| --- | ---: | ---: |
| Others who heard of it after one day | 0.8 | 1.6 |
| Others who heard of it after three days | 1.5 | 2.4 |
| Discoveries that nobody else heard of | 31 % | 19 % |
| Discoveries that reached at least half of the others | 4 % | 17 % |
| Devices per world that passed | 13.5 | 13.7 |

There are about nine others in each world. Talking more often carries a discovery further, but it hardly adds successful devices (+0.16 per world, 95 % interval −0.01 to 0.32). Most discoveries stay in a small circle, probably because people only talk to those who are near them.

![The path of one discovery on the map](assets/spread.jpg)

## More experiments to run

Intelligence, scarce food, no speech, a larger population, a cold climate, agents who start far apart, and one history that splits into two futures. They all run in the lab. Apart from speech, I have not measured them systematically yet.

## Where it is going

I want a general platform for studying artificial societies, with many more agents and different AI models in the same experiments. These are goals, not results:

- Can division of labour, leadership or different cultures appear on their own?
- Can knowledge grow from one generation to the next?
- Can a group know more than its smartest member?

## Limits

- Conclusions about the real world would need separate validation.
- The results describe this model, not real people.
- The physics is simplified. A passed test does not mean a device would work outside the simulation.
- The agents learn quickly at the start. After that their lead over chance stays about the same, it does not keep growing.
- Part of the gain comes from avoiding designs whose test gives no clear result.

TypeScript, Three.js, Rapier. 288 automated tests.
