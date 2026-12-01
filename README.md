# Divisor Wave Paper

**Divisor Wave Product Analysis of Prime and Composite Numbers**

- [📄 Current version (in active development)](new/Divisor_Waves_and_their_Connection_to_the_Riemann_Hypothesis.pdf)
- [📄 Legacy version](legacy/Divisor_Waves_and_their_Connection_to_the_Riemann_Hypothesis.pdf)

The plotting and research app is [divisor-wave-desktop](https://github.com/BlueberryMathematics/divisor-wave-desktop).

## Layout

```
new/              current LaTeX source, bibliography and built PDF
legacy/           the original version
plots_for_paper/  figures used in the paper
```

## Building

```bash
cd new
latexmk -pdf Divisor_Waves_and_their_Connection_to_the_Riemann_Hypothesis.tex
```

History before this repo is in [divisor-wave](https://github.com/BlueberryMathematics/divisor-wave) under `latex-divisor-wave-paper/`.

## License

Apache 2.0, see [LICENSE](LICENSE).
