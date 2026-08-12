# A Programmer's Self-Rescue Guide in the AI Era

> [English](./README.en.md) | [简体中文](./README.md)

> One day, the programming ability of every programmer in the world suddenly dropped a hundredfold — but mine stayed exactly the same.
>
> Doesn't that make me the world's top programmer, overnight?
>
> Excited, I turned off the AI, opened my editor, and got ready to hand-write a project to prove myself.
>
> Five minutes later, I was staring at a blank file, lost in thought:
>
> **Wait… what was it I actually knew how to do?**

This is not a project about "beating AI."

Quite the opposite: we will keep using AI — we just don't plan to outsource our understanding, judgment, and fundamentals along with it.

## What Is This Project?

This is an open-source programming tutorial built primarily around notes and experiments, aimed at people who are learning to program as well as those who already use AI-assisted development.

It won't just tell you that some code "should be written this way"; it keeps asking the questions behind it:

- What exactly are variables, objects, and functions in a program?
- Why do data types exist?
- How do the stack, heap, references, pointers, and memory addresses relate to one another?
- How is a piece of source code compiled, interpreted, and executed?
- What problem is JavaScript's event loop really solving?
- What do processes, threads, asynchrony, and concurrency actually mean?
- What work do browsers, Node.js, databases, and operating systems do behind the scenes?
- When AI-generated code looks like it runs, how do we judge whether it is correct?

What this project wants to record is not just "how to write code," but "why code runs the way it does."

## Why This Project?

AI has dramatically lowered the barrier to programming. It can explain errors, complete code, generate tests, and even implement most of a feature. That is a good thing.

But convenience can also create an illusion:

> I can make AI write it, so I already understand it.

"Reading the answer" and "getting the code to run" are not the same as truly mastering it.

When we get used to handing every syntax error, every function implementation, and every technical decision straight to AI, some abilities may quietly weaken:

- Being unable to write basic code without a prompt;
- Being able to read a line of code, but unable to explain the full execution flow;
- Not knowing where to start locating an unfamiliar error;
- AI's answers look plausible, but we have no way to verify them;
- Projects keep getting generated, but our own control over the system grows weaker.

So this project does not argue for rejecting AI; it tries to answer a different question:

> **In an era when AI can write a lot of code for us, which abilities should we still keep in our own hands?**

## What Abilities Do We Want to Keep?

This project aims to help readers gradually build the following abilities:

1. **Independent implementation**: still able to complete basic programs and common features without AI.
2. **Understanding execution**: knowing what happens between input and output.
3. **Reading and debugging**: able to read unfamiliar code, analyze errors, and locate problems.
4. **Verifying answers**: not trusting an answer just because it comes from AI, a tutorial, or a "best practice."
5. **Using AI wisely**: letting AI extend your abilities rather than gradually replace your thinking.

## What Will the Tutorial Cover?

The project is planned as a series of modules progressing from basics to advanced:

| Module | Main topics |
| --- | --- |
| Language basics | Variables, expressions, functions, scope, closures, type systems, error handling |
| Data and memory | Binary, encoding, stack and heap, values vs. references, pointers, object layout, garbage collection |
| Program execution | Compilers, interpreters, ASTs, bytecode, machine instructions, call stacks |
| Operating systems | Processes, threads, file systems, permissions, system calls, inter-process communication |
| Asynchrony and concurrency | Event loops, async I/O, task scheduling, concurrency, parallelism, thread safety |
| Networking and databases | DNS, TCP, HTTP, HTTPS, indexing, transactions, connection pools, caching |
| Software engineering | Git, modularity, testing, debugging, logging, linting, CI/CD, code review |
| AI-assisted programming | Asking questions, decomposing tasks, reviewing generated code, verifying conclusions, preventing skill decay |

Initial examples will focus on JavaScript, TypeScript, and Node.js; when covering memory, compilation, and operating systems, we will also use lower-level languages such as C for comparison.

## How Is Each Note Structured?

To keep the tutorial from becoming a collection of conclusions, each topic will include as much as possible:

- A core question to answer;
- An intuitive explanation of the terms involved;
- A minimal runnable example;
- Further explanation of the underlying execution;
- Common but imprecise claims;
- Handwritten exercises without AI;
- Ways to verify conclusions using debuggers, logs, or experiments;
- Exercises in reviewing AI's answers.

We don't expect readers to memorize every detail, but we do want them to know how to think, how to experiment, and where to find reliable answers when they run into problems.

## Suggested Way of Learning

When reading this project, try following this order:

1. First answer the opening question of each article with your own understanding.
2. Read the explanation, but don't copy the example right away.
3. Close the article and try writing it yourself from scratch.
4. Change the inputs and conditions, and observe whether the program still behaves as expected.
5. Verify uncertain conclusions with documentation, a debugger, or a small experiment.
6. Finally, ask AI and compare its answer with your own understanding.

AI can take part in the learning process, but it doesn't have to speak first.

## This Is Not a Crash Course From Zero to Mastery

This project promises no mastery in seven days and pretends no one can grasp the internals of computers by reading a few articles.

The computing world is built on layers of abstraction: frameworks below applications, runtimes below frameworks, operating systems below runtimes, and hardware below operating systems. We don't need to remember every detail at once, but we can peel open the black boxes one layer at a time.

If an article moves you from "I remember it should be written this way" to "I roughly know why it's written this way, and I know how to verify it," it has done its job.

## How to Contribute?

This is an open-source project under continuous improvement. Issues and pull requests are welcome.

Before adding or modifying content, please read the [Content Structure and Conventions](./CONTENT-STRUCTURE.md), which defines the repository's directory organization, file naming, and bilingual conventions.

- Point out errors, imprecise statements, or wording that is easy to misunderstand;
- Add clearer examples and experiments;
- Propose fundamental concepts worth explaining;
- Share ability gaps you've hit while programming with AI;
- Add exercises, tests, or multilingual counterparts to existing articles.

Rather than "sounding impressive," this project cares about whether content can be verified. When submitting new content, please include runnable examples, official references, or explicit derivations whenever possible.

## In the End

Future programmers probably won't stop using AI, just as today's programmers haven't given up compilers, search engines, or high-level languages.

What's really worth watching out for isn't that tools are getting stronger, but that we gradually stop knowing what the tools are doing on our behalf.

So keep using AI.

And occasionally turn it off, open a blank file, and see what you can still do.

> **AI can generate code for you, but it can't truly understand code for you.**

## License

This repository uses separate licenses for educational content and source code:

- Tutorials, documentation, exercises, and original illustrations are licensed
  under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- Source code and runnable examples are licensed under the
  [MIT License](./LICENSE-CODE).
- Third-party materials remain subject to their respective licenses.
