# Theorink roadmap

We’re building an AI-native iPad notebook for people who work through technical problems. The starting point is a familiar notes app. You can write by hand, sketch a system, or work through a PDF. We want the AI to help with what comes next, whether that’s explaining the system to a teammate, testing an idea in code, or figuring out where you got stuck.

These are development priorities. The [public demo](README.md#try-a-one-minute-worksheet) illustrates the tutoring experience with one scripted exercise. The AI workflows below are planned, and we haven’t set release dates.

## From a conversation to a diagram

Imagine a design review for a greenhouse controller. Someone explains when the pump should turn on. Ten minutes later, a teammate points out what should happen if the moisture sensor fails.

We want you to be able to record that discussion with everyone’s permission and have Theorink bring related ideas together, even when they came up far apart.

- Group spoken notes by topic and pull out decisions, constraints and open questions.
- Turn a sequence of decisions into a flowchart or draw an engineering diagram showing how components connect.
- Let you review the draft against the conversation and correct it. If nobody decided what to do when the sensor fails, the diagram should leave that question open.

## From notebook to terminal

Once the team agrees on the controller logic, a programmer should be able to use a command-line interface (CLI) to open the relevant notes from their development environment.

We want to start with a small task. Select a note or flowchart, ask for a first pass at the logic, and review the resulting pseudocode and test cases. For the greenhouse, one test might ask what happens when the soil is dry but the water tank is empty. The programmer decides what goes into the project.

## A tutor that leaves room to think

We want students to open a PDF or homework packet, point to a problem and get a useful first question quickly. A student working on an inclined plane might see the following prompts, one at a time.

1. **Recall** — Which forces act on the block? Draw them before moving on.
2. **Hint** — Choose one axis along the ramp. Which part of gravity points along that axis?
3. **Self-check** — Imagine lowering the ramp until it’s flat. What should happen to the force pulling the block along the surface?

The design draws on retrieval practice and self-explanation. Students try to recall an idea, apply it and explain why their result makes sense. We’d like to test whether they can then solve a similar problem without hints. That’s how we’ll judge whether the guidance helped them learn.

## What else belongs here?

The roadmap will evolve as we learn how people use their notebooks. If you have an idea, [open an issue](https://github.com/ArgoRahman/Theorink-Demo/issues/new) describing what you were working on, where you got stuck and what you wanted to do next. A made-up example is fine. Please keep private notes and recordings out of public issues.
