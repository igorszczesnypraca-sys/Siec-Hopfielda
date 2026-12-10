# 🧠 Hopfield Network: pattern recall

A **Hopfield neural network** written from scratch in Java, with a Swing GUI. You draw a noisy or incomplete pattern on an 8×8 grid and the network recalls the closest pattern it has memorised.

<!-- TODO: add a screenshot or GIF: noisy pattern → recalled pattern, e.g. docs/demo.gif -->

## How it works

- Single-layer **recurrent** network with 64 neurons (8×8 grid)
- Trained with the **Hebbian learning rule**
- Recall uses **random asynchronous updates** of single neurons (2000 steps), run on a **background thread** so you can watch the grid change live
- GUI: click cells to draw, **"Odtwórz obraz"** (recall image) runs the network, **"Wyczyść"** (clear) resets the grid

## Tech stack

`Java` · `Swing`

## How to run

```bash
cd hopfield/src
javac src/*.java
java src.HopfieldGUI
```

Or import the `hopfield` folder into Eclipse and run `HopfieldGUI`.
