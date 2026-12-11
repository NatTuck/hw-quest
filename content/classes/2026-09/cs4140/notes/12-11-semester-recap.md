---
title: "cs4140 Notes: 12-11 Semester Recap"
date: "2026-12-09"
---

## Presentations

- Next Wednesday at 2pm.

## This Semester, You Built A Game

- Is it the best game? Debatable.
- But it does have all the functional components of not only a game but any
multi-user web application.

## Game Design

- Games need a game loop.
- If this were really GD4000, I'm not you've got an A project on your hands.
- Also, licensing and assets matter. But that matters for any app.

## Agile Methodology

Agile Manifesto, four points:

- Individuals and interactions over processes and tools
- Working software over comprehensive documentation
- Customer collaboration over contract negotiation
- Responding to change over following a plan

Scrum-type process:

- Sprints
- Assigned tasks
- Kill blockers fast
- Meetings

## Standard Github Workflow

- Issue
- Assign issue
- Feature branch
- Pull Request
- Review (by someone else)
- Merge

## Testing and CI

- Tests should come first
- Can't merge a PR if tests fail

## Continuous Deployment

- As soon as you push to main, the app is deployed to two servers.
- That means any live testing gets the latest version, and that
the repo can't just sit broken without anyone noticing.
- Maybe for a more serous project, it'd be useful to have production
servers in addition to test servers...

## User Stories

- When you're dealing with actual customers, it's useful to have them explain
features in a non-technical way.
- It's also useful to write down what the program is supposed to do.
- So we can can write down concrete workflows in a way that lets us tell if
we've implemented them.
- That last part is important, we need clear acceptance criteria.

## Software Design Stuff

The programming sequence here:

- Intro to programming focuses on simple programs that fit in one source file.
- Intermediate programming teaches multiple files, a build system, 
- Systems Programming / Operating Systems are about low level dev.
- So this is the class where we deal with *big* programs and a decent sized
team.
- And we get to build a network app.

The biggest issue that really gets exposed in larger programs and distributed
programs compared to smaller / single machine ones is state issues.

Four kinds of state in a web app:

- Persistent server state
- Transient server state
- Persistent browser state
- Transient browser state

Do we store chat messages in the database?

More broadly:

- Persistent state means you want a data store.
  - By default, that should be an SQL database.
  - In some cases, you want a NoSQL distributed data store.
- Distributed state means you need to deal with disagreements.
  - Single source of truth / caches.
  - Browser is untrusted
  - Might need some sort of distributed agreement system

Security:

- Security from *users*
- Security from *attackers*
- Security from *the people who develop our dependencies*
- Security from *the people who issue our TLS cert*

Performance and scaling:

- Simple performance:
  - Profile and optimize page load / network.
  - Profile and optimize browser / server code.
- Scaling:
  - When do we need two servers for perf.

Reliability and redundancy 

- When do we need two servers for failover

Elixir and Typescript

- LLM assisted development means that knowing the language is not needed
to start a project.
- This makes Rust, Elixir, TypeScript, and Go better than they used to be,
because these languages have concrete technical advantages that are only
offset by developer learning effort (= "ease of hiring" for businesses).







