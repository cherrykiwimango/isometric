# Plan — Frontend for Stateful Room Assets

A 2D pixel-art clone of my room that mirrors the real room live. A vision model watches the room and a backend sends state commands (fridge open/closed, laundry empty/mid/full, …); the frontend animates the matching objects.

This doc covers *how we'll build the frontend*, step by step, and how we'll work together. Nothing is decided yet: no framework, no renderer, no backend stack.

## The goal (frontend only, for now)

A 2D scene that renders a pixel-art clone of the room, where every object (fridge, laundry bag, lamp, …) is a **self-contained module** that:

- has a fixed set of **states** (fridge: `open` / `closed`; laundry: `empty` / `mid` / `full`)
- **animates** when it moves between states, rather than snapping
- reacts to **commands** from outside ("fridge → open") without the rest of the app knowing its internals

The backend and vision model come later. Until then a fake command source stands in for them.

## My role

I'm acting as a senior engineer / guide, **not** the one writing the solution.

- **You** design and write the code. **I** ask questions, review, point out trade-offs, and flag problems early.
- When you're stuck I'll give hints, then a nudge, then a small example, in that order. I won't hand over a full implementation unless you ask for it.
- I'll push back when something will hurt later (tight coupling, state in the wrong place, hard-to-test code) and explain why.
- We go **one step at a time**. I won't jump ahead or build things you didn't ask for.
- Reviews: when you finish a step, ask me to review it. I'll look at correctness, structure, and whether it sets up the next step well.

## Phases

Each phase ends with something you can see working. Don't start the next phase until the current one runs.

### Phase 0 — Pick the tools, get pixels on screen
Choose how you'll render, then draw one static sprite.

Questions to answer:
- Canvas 2D, a 2D library (PixiJS, Phaser, …), DOM/CSS, or something else? What does each give you for sprites, animation, and depth sorting?
- Do you need a UI framework at all, or just a render loop?
- How do pixel-art sprites stay crisp when scaled?

### Phase 1 — One asset, two states, no animation
Pick the simplest object (fridge: open/closed). Make it switch states from a button or keyboard key.

Questions to answer:
- What is an "asset" in code? A class, a factory function, a config object plus a generic runner?
- Where does the list of valid states live, and how does TypeScript stop you sending `"opne"`?
- What should happen when it gets a command for the state it's already in?

### Phase 2 — Transitions
Add the animation between states (door swinging open).

Questions to answer:
- Is a transition its own state (`opening`) or something that happens *between* states?
- What happens if a new command arrives mid-animation? Queue it, interrupt, or ignore?
- Are transitions defined per pair (`empty → mid`) or can `empty → full` reuse others?
- Does the art come as a spritesheet, separate frames, or tweened properties (position, alpha)?

> This is where a small **state machine** idea comes in. Think about it before reaching for a library.

### Phase 3 — Make it generic
Add a second, different asset (laundry: three states). Whatever you had to copy-paste from the fridge is the shared part.

Questions to answer:
- Can a new asset be added mostly by writing data (states, frames, transitions) instead of code?
- What's the smallest interface every asset must expose to the rest of the app?

### Phase 4 — The room
Place several assets in an isometric scene.

Questions to answer:
- How do you turn grid coordinates into isometric screen positions?
- How do you decide what draws in front of what (depth sorting)?
- Where is the room layout described, in code or a data file?

### Phase 5 — Commands from outside
Build a fake command source (timer, keyboard, or dev panel) that sends messages like `{ asset: "fridge", state: "open" }`.

Questions to answer:
- What does a command look like? Make it the same shape the real backend will send.
- Who routes a command to the right asset? (A registry? An event bus?)
- What happens with an unknown asset or invalid state?
- On page load, how does the room get the *current* state, not just future changes?

### Phase 6 — Real backend connection
Swap the fake source for a real backend (stack still to decide; WebSocket or SSE for the connection). If Phase 5 was done well, this is a small change.

### Later
Avatar, vision model, camera hardware, art pipeline.

## Principles to keep in mind

- **Assets don't know about the network.** They take commands; something else turns messages into commands.
- **State is truth, animation is decoration.** The asset's logical state should be correct even if an animation is skipped or interrupted.
- **Build the boring version first.** Snap between states before animating; one asset before ten.
- **Every phase should be demoable.** If you can't see it working, it isn't done.

## Next step

Phase 0. Before writing code, tell me which rendering options you're weighing and why, and we'll talk it through.
