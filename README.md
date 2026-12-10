# 🧠 Sieć Hopfielda / Hopfield Network

🇵🇱 Polski · [🇬🇧 English version below](#-english-version)

**Sieć neuronowa Hopfielda** napisana od zera w Javie, z interfejsem w Swingu. Rysujesz zaszumiony albo niepełny wzór na siatce 8×8, a sieć odtwarza najbliższy wzór, który zapamiętała.

<!-- TODO: dodaj zrzut ekranu albo GIF: zaszumiony wzór → odtworzony wzór, np. docs/demo.gif -->

### Jak to działa

- Jednowarstwowa sieć **rekurencyjna** z 64 neuronami (siatka 8×8)
- Uczenie **regułą Hebba**
- Odtwarzanie przez **losową, asynchroniczną aktualizację** pojedynczych neuronów (2000 kroków) na **osobnym wątku**, więc widać, jak siatka zmienia się na żywo
- Interfejs: klikanie w pola rysuje wzór, **„Odtwórz obraz”** uruchamia sieć, **„Wyczyść”** czyści siatkę

### Technologie

`Java` · `Swing`

### Jak uruchomić

```bash
cd hopfield/src
javac src/*.java
java src.HopfieldGUI
```

Albo zaimportuj folder `hopfield` do Eclipse i uruchom `HopfieldGUI`.

---

## 🇬🇧 English version

A **Hopfield neural network** written from scratch in Java, with a Swing GUI. You draw a noisy or incomplete pattern on an 8×8 grid and the network recalls the closest pattern it has memorised.

### How it works

- Single-layer **recurrent** network with 64 neurons (8×8 grid)
- Trained with the **Hebbian learning rule**
- Recall uses **random asynchronous updates** of single neurons (2000 steps), run on a **background thread** so you can watch the grid change live
- GUI: click cells to draw, **"Odtwórz obraz"** (recall image) runs the network, **"Wyczyść"** (clear) resets the grid

### Tech stack

`Java` · `Swing`

### How to run

```bash
cd hopfield/src
javac src/*.java
java src.HopfieldGUI
```

Or import the `hopfield` folder into Eclipse and run `HopfieldGUI`.
