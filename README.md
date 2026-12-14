# Film Strip Explorer

**See factors appear where two sequences of squares align.**

Film Strip Explorer is an interactive desktop tool inspired by [Brickie Sort](https://github.com/Rod-Vadar/brickie-sort). It turns a difference of squares into a visual puzzle: two strips of coloured blocks mark square-number boundaries, and shifting one strip reveals where those boundaries meet.

![Two square-number strips aligned after a displacement of 87](film-strip-alignment.svg)

For example, set strip A to **0** and strip B to **87**, then go to position **256**. The square boundary on A is 16²; the boundary on B is 13², shifted by 87. Their alignment shows:

```text
16² − 13² = (16 − 13)(16 + 13) = 3 × 29 = 87
```

The strips let you explore these relationships directly, from small examples to very large integer positions. The program generates only the section currently on screen.

## Engineering highlights

- Python/Tkinter interactive canvas with panning, zooming and direct position navigation.
- On-demand generation of the visible strip section instead of allocating the entire integer range.
- Integer arithmetic for square boundaries and factor-pair visualisation.
- Automated tests for the explorer (see **Tests** below).

This is the visual companion to [Brickie Sort](https://github.com/Rod-Vadar/brickie-sort).

## Getting started

Install Python 3.14 with Tkinter, download this repository, and run:

```console
python film_strip_explorer.py
```

On Windows, `py film_strip_explorer.py` may also work. No third-party Python packages are required. Tkinter must be included in your Python installation.

## Explore the strips

- Set the two offsets independently; the upper unit strip stays fixed.
- Drag the canvas to pan. Use the mouse wheel to zoom around the pointer.
- Enter a position to jump there, or use **Origin** to return to zero.
- Hover over a coloured block to inspect its width, index and boundaries.
- Select a green alignment to see the square roots, their difference and sum, and their product.

Both odd strips start at their offsets and extend to the right. Equal offsets align corresponding squares; this special case is not a factorisation.

## The mathematics

The blocks have widths 1, 3, 5, 7, …, so their cumulative boundaries occur at 0, 1, 4, 9, 16, … . With offsets A and B, forward boundaries align when

```text
b² + A = a² + B
b² − a² = B − A = (b − a)(b + a)
```

For an odd positive offset difference, an alignment with `b − a = 1` is a trivial factorisation. The explorer also accepts zero, negative and even offsets.

See [Film Strip Sort](film-strip-sort.md) for the original physical analogy, research questions and limitations. This visualisation illustrates difference-of-squares factorisation; it does not establish a faster general factorisation algorithm.

## Tests

```console
python test_film_strip_explorer.py -v
```

## Licence

[MIT License](LICENSE). Copyright © 2026 Rod-Vadar.
