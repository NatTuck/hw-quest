---
title: "cs2010 Notes: 11-23 Coding Project"
date: "2026-11-19"
---

## Upcoming Project

Over the next several weeks you'll start work on a programming project. But we
haven't covered programming and we have covered vibe coding, so you'll
presumptively vibe code something.

- You'll work with a partner.
- You'll come up with a concept for a non-trivial computer program.
- You'll build it.
- You'll follow the github workflow.
- It needs to be legal.
- You need to be able to do an in-class demo (probably Dec 09)

Proposal + git concepts worksheet due today.

## We're going to walk through the process specifically

I'm doing some stuff.

Required:

- Using github
- Creating PRs, merging them.
- Ending up with one shared repo version for your team.

Not required:

- A web app hosted on Github Pages
- A web app hosted on an Azure Linux VM (although that is required later)

## Simple TODO

https://nattuck.github.io/simple-todo/

Basic OpenCode Plan-Mode prompt: We're building a simple TODO list to be hosted
on Github Pages with PouchDB to store data in the user's browser. We should use
react / vite / and a clean and elegant tailwind-based theme. Plan?

On Github: Created a repo, pushed app, in settings / pages for the app enabled
deployment with Github Actions.

Problem: This won't work for multiple users on multiple machines.

- We could just let anyone access it.
- We could have usernames, passwords, and sharing.
- We could just have random links and sharing.
  - Why can this be secure?

Let's implement this with a Microsoft Azure Student VM running Ubuntu 24.04

## Some Project Ideas

- A game
  - A top tier GTA clone. I suggest 2D with babylon.js
- Some sort of tracker (assignments, books, food, pets, birthdays, etc)
  - ntfy exists
- Something that makes good use of an API
  - I dunno.
- A harness for generative AI: careful with security *or* find a free
service.
  - Free text chose your own adventure illustrated kids book


