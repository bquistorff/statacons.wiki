# Example 1: Introductory Example from paper

See the example from Section 2 / Appendix B of the paper:

[https://bquistorff.github.io/statacons/appendix-C-CompilingPDF.html](https://bquistorff.github.io/statacons/appendix-C-CompilingPDF.html)

Files in introExampleTexDoc.zip:

[https://github.com/bquistorff/statacons/raw/main/examples/introExampleTexdoc.zip](https://github.com/bquistorff/statacons/raw/main/examples/introExampleTexdoc.zip)

See especially `SConstructCompilePDF`, `code/results.tex` and `code/results.bibtex`.

Output here: [results.pdf](https://bquistorff.github.io/statacons/_downloads/b5b5ee4e28c14eb2e16082f59c2cec6d/results.pdf)

# Example 2: Bakhtiar, Guiteras, Levinsohn and Mobarak, JDE, 2023

See SConscripts in [BGD-San-Soc-statacons.7z](https://github.com/bquistorff/statacons/raw/main/examples/BGD-San-Soc-statacons.7z)

For example, in `SConscript-AllVill`:

~~~~

# ** compile PDFs

# *** setup
env.Tool("pdftex")
env.AppendUnique(PDFLATEXFLAGS='-quiet')

# *** main
pdf_output_AllVill = env.PDF(
    target='output/docs/pdf/basicProgramEffects-AllVill-groupLevel-tabfig.pdf',
    source='output/docs/tex/basicProgramEffects-AllVill-groupLevel-tabfig.tex'
)


~~~~

.tex file and .pdf outputs here: [https://github.com/bquistorff/statacons/raw/main/examples/BGLM-San-Soc-example-PDF.zip](https://github.com/bquistorff/statacons/raw/main/examples/BGLM-San-Soc-example-PDF.zip)