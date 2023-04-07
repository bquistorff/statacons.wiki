These are not intended to be complete sets of replication files. Rather, they contain the materials related to `statacons`. These consist primarily of  SConstructs and SConscripts, as well as auxilliary files, including Stata profiles (`profile.do`), configuration files (`config_local.ini`, `config_project.ini`), etc.

* [Shumway and Wilson, JPubE, 2022](https://economics.byu.edu/00000176-0148-d489-a77f-a97ce0e30001/ssdi-judgeresponse-shumway-wilson-nov2020-pdf): [appliedExample.zip](https://github.com/bquistorff/statacons/raw/main/examples/appliedExample.zip). This is the Applied Example presented in Section 4 of the statacons Stata Journal paper. Features used:
  * Downloads and unzips zip-file from Dropbox
  * Conduct dataprep (build) and analysis separately, transfers cleaned datasets from build to analysis
  * [Collaboration using GitHub and the SCons cache](https://github.com/bquistorff/statacons/wiki/Cache-with-cache-disabled-as-default)
  * [Parallel builds](https://bquistorff.github.io/statacons/appendix-A-OtherAdvanced.html#a-2-parallel-builds) (currently not available in Statacons, requires SCons in terminal)

* [Bakhtiar, Guiteras, Levinsohn and Mobarak, "Social and Financial Incentives for Overcoming a Collective Action Problem," JDE, 2023](https://go.ncsu.edu/rpguiter.bgd-san-soc): [BGD-San-Soc-statacons.7z](https://github.com/bquistorff/statacons/raw/main/examples/BGD-San-Soc-statacons.7z). Features used:
  * [Collaboration using GitHub and the SCons cache](https://github.com/bquistorff/statacons/wiki/Cache-with-cache-disabled-as-default)
  * [Cache with cache disabled by default](https://github.com/bquistorff/statacons/wiki/Cache-with-cache-disabled-as-default)
  * [Hierarchical build](https://bquistorff.github.io/statacons/appendix-A-OtherAdvanced.html#a-1-sconscripts-and-hierarchical-builds), i.e., "master" SConstruct with several SConscripts 
  * Post outputs to Overleaf
  * [Compiling a PDF from LaTeX](https://github.com/bquistorff/statacons/wiki/Compiling-a-PDF-from-LaTeX)

* We produced our [web tutorial](https://bquistorff.github.io/statacons/swc.html) using `statacons` together with Stata's `dyntext` command.  See [Example 1: dyndoc](https://github.com/bquistorff/statacons/wiki/Statacons-and-literate-programming#example-1-dyndoc) on the [Statacons and literate programming](https://github.com/bquistorff/statacons/wiki/Statacons-and-literate-programming) wiki page. Features used:
  * Integration of statacons with literate programming, specifically dyndoc and dyntext 

* `introExample.texdoc` creates `Sec-IntroByExample.tex` for the main paper (Section 2, "Introduction by example"). See [Example 2: texdoc](https://github.com/bquistorff/statacons/wiki/Statacons-and-literate-programming#example-2-texdoc) on the [Statacons and literate programming](https://github.com/bquistorff/statacons/wiki/Statacons-and-literate-programming) wiki page. Features used:
  * Integration of statacons with literate programming, specifically texdoc ([Jann, Stata Journal, 2016](http://journals.sagepub.com/doi/10.1177/1536867X1601600201))
  * Post outputs to Overleaf
  * [Compiling a PDF from LaTeX](https://github.com/bquistorff/statacons/wiki/Compiling-a-PDF-from-LaTeX)
