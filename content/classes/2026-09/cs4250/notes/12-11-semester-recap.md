---
title: "cs4250 Notes: 12-11 Semester Recap"
date: "2026-12-09"
---

## Upcoming Stuff

- Assignments are complete except the final project.
- Presentations are during exam block: Next Friday, we are starting at **9am**.
- Read the three final project / presentation assignments on Inkfish.

## Semester Recap

Two major threads:

- Project with a dev board.
- Conventional comp arch content.

## Dev Board

First thing, everyone bought what should have been a $10 dev board. The Milk-V
Duo S is really nice, and completely sold out at any reasonable price.

That gave us all kinds of fun with hardware shortages, supply chains, etc.

Luckily, Pine64 did their usual thing of shipping a board with absolutely
no software support, so we could get those.

Our dev board has:

- Just enough resources to run real Linux - 512 MB of RAM
- A single core RISC-V processor + a dedicated second realtime RISC-V processor
  that can run Arduino sketches, a RTOS, or just a single process
- Ethernet, USB, and WiFi
- Some GPIO, with support for normal stuff like I2C, PWM, etc.

Our dev board didn't have:

- Working Linux images. That was fun.


## We got to use our boards for labs to learn about

- GPIO pins
- Networking when network drivers hate you
- Driving an LED display with I2C

## Project

- We started early on a semester project.
- I only messed you up moderately with dev-board requiring mid-semester labs.
- Hopefully these projects will all be great!

## Hardware Model of a Computer

- Model 1: CPU, RAM, IO, devices everything hooked to CPU
- Model 2: CPU, RAM, IO, devices, everything on one memory bus
  - This captures a key thing: One shared physical address space
  - And another key thing: Devices on the bus can operate without the CPU,
    and DMA is critical to reasonable performance.
- More complicated: Extra busses
  - Still typically one shared physical address space, although
    things like GPUs may have their own.

Remember:

- Talking to a device is frequently accessing a special physical memory address.
- Normal, user-space programs on a full OS (including phone OSes) can't access
physical addresses directly - they need to make system calls to the kernel.

## Instruction Set Archetecture

- Modern CPUs primarily differ in what instructions they execute.
- We had some early fun with RISC-V Assembly Programming
- That also implies register names, number formats, interrupts/traps, address
space, alignment rules, memory consistency model, etc.
- Typically an ISA spec also includes calling convention / ABI specs.
- Any modern instruction set can do any typical computation, so the details
usually aren't that important if you're programming at the C level or higher.
- Sometimes they are important:
  - Before ~2000, big-endian integers were popular.
  - Intel decided to do little-endian integers.
  - Now *every* integer is byte shuffled before getting sent over the network
  for many protocols.

## How our Dev Boards Boot

- CPU starts executing code from a fixed address which is hard-wired to an
onboard ROM.
- Stuff happens.
- Linux runs PID 1.

## How a CPU Works

- Talked a bit about electronic components, including transistors.
- Load / Decode / Execute / Mem / Write Back
- Those can be pipeline stages
- Multiple levels of cache
- Separate I/D L1
- Cache mapping. "Ways", etc.

Pipelining is fun:

- Need to deal with pipeline stalls
- The most important case, load stalls, isn't really a pipeline problem.
- Can solve some with re-ordering.
- Branch prediction is a pure win.

## Security Issues

- Spectre/Meltdown
- Rowhammer
- And friends!

## Overflow

Let's go do HW03 and see if we can remember any assembly.





