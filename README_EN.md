# Brain Boom

> [简体中文](README.md)

💥 **Brain Boom — No standard answers, only paradigm shifts.**

An active-trigger creativity skill designed for your stuck moments. It fires unconventional ideas via lateral thinking, SCAMPER and TRIZ to ignite new possibilities.

---

Code is getting cheaper; creativity is getting more expensive.

Brain Boom doesn't believe you get stuck because you lack information. It believes you get stuck because you have **too few perspectives**. When your mind is going in circles, it won't hand you a glass of water—it will kick open a door you never even noticed.

## What It Is

Brain Boom is not a search engine, not a best-practices checklist, and not your obedient assistant.

It is a **creativity engine**—designed to actively throw 2-3 concrete, slightly absurd ideas at you when you're stalled, directionless, or looping the same thought. It forces you to see new possibilities.

Core creed: **Seize the moment before being asked; no standard answers, only broken paradigms.**

## When to Use

- You describe the situation but don't say what you want do.
- You explicitly say "I'm stuck" or "I don't know what else to do."
- You call it directly: "brain-boom, give me an idea."

It keeps quiet during casual chats or when a task is running smoothly.

## Installation

This is a pure Markdown Agent skill. The installation method depends on your Agent platform, but the core principle is the same: place `SKILL.md` in the skills directory your platform recognizes.

A common directory structure looks like this:

```bash
mkdir -p .agents/skills/brain-boom
cp SKILL.md .agents/skills/brain-boom/
```

## Output Example

```markdown
💥 **Boom**: Turn code review into an RPG battle

Every PR is no longer scrutinized by a reviewer for errors. Instead, the author plays an adventurer submitting loot, and the reviewer acts as a dungeon master deciding whether the gear (code) can enter the backpack (main branch).
```

By default, it throws **2-3** ideas at a time. They must point in different directions and cannot be minor variations of the same thought.

## Design Philosophy

Brain Boom's "igniters" aren't pulled out of thin air. It integrates proven creative techniques such as **Lateral Thinking**, **SCAMPER**, **TRIZ**, **analogy**, and **forced association**, compressing them into 12 actionable commands.

It differs from ordinary brainstorming in a few essential ways:

- **Constraints first**: The red lines are clear. No "but that's hard," no standard answers.
- **Reject anchoring**: Ideas must not be tethered to the current repo's topic, even as a warm-up.
- **Absurd experiments**: Every idea should come with a "minimum version you can try tonight."
- **Forced perspective dispersion**: Igniters are chosen randomly like rolling dice, ensuring the output isn't just repetition.
