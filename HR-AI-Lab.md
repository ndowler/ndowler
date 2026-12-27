# HR AI Lab

I build tools for HR teams. Here I use fictional cases to explore three questions. What should we automate? When does a person need to take over? How would we know the system did the right thing?

**[Start with Check the Queue](https://ndowler.github.io/check-the-queue/)**. It takes three messages from a service-desk experiment and lets you compare the agent’s promises with the actual tool calls. No installation, login or API key.

## Follow a request

Imagine someone asks for every Thursday afternoon off. A time-off queue seems obvious until you hear the rest of their question. Do they have to tell their manager why?

These projects are independent examples. Pick the question closest to your work.

| Question | Project | First thing to try |
| --- | --- | --- |
| Should we automate this task? | [SCALES](https://github.com/ndowler/scales) | Compare [a weekly report](https://github.com/ndowler/scales/blob/main/examples/01-weekly-hiring-metrics.md) with [a leave request that should stop](https://github.com/ndowler/scales/blob/main/examples/04-leave-request-triage.md). |
| How do I turn a manual task into a workflow? | [The Automator](https://github.com/ndowler/the_automator) | Start with a repetitive task and work through the assessment before building. |
| What should the model see? | [HR PII Gate](https://github.com/ndowler/hr-pii-gate) | Inspect the sample employee CSV locally and see which columns block the file. |
| Who should read this message? | [Jev HR Router](https://github.com/ndowler/jev-hr-router) | Score the saved predictions with `python evaluate.py report 2`. Find the two sensitive messages that slipped through. |
| Did someone actually get the ticket? | [HR Agent Evals](https://github.com/ndowler/hr-agent-evals) | [Recount the tickets](https://github.com/ndowler/hr-agent-evals/blob/main/docs/36-passes-39-tickets.md) without calling a model. |
| Who checked the recommendation? | [Agent Decision Ledger](https://github.com/ndowler/agent-decision-ledger) | Trace the sample reorganization and find the review entered after the action. |

## Two ways to explain a pay decision

[FairRange](https://github.com/ndowler/fairrange) shows how a posted salary range was calculated. [Merit Allocator](https://github.com/ndowler/merit-allocator) starts with a fixed budget and explains which constraints shaped each award. Both use invented data. Try changing one input and seeing whether the explanation still makes sense.

## Read the field notes

- [How I decide what to automate](https://nickdowler.com/writing/the-scales-method/)
- [Working with employee data](https://nickdowler.com/writing/the-pii-problem/)
- [Where inbox routing goes wrong](https://nickdowler.com/writing/jev-for-hr/)
- [Why a decision needs a record](https://nickdowler.com/writing/not-for-employment-decisions-is-not-a-control/)

## Bring a case

A useful contribution is a made-up message with two plausible interpretations. Describe what a helpful response would say, which action should happen and which action would be a mistake. [See how to add an evaluation case](https://github.com/ndowler/hr-agent-evals/blob/main/CONTRIBUTING.md). Leave real messages, employee details and internal documents out.

These are personal experiments. They contain no employer code or data. Views are my own.

[Nick Dowler](https://github.com/ndowler) · [More writing](https://nickdowler.com/writing/)
