A build tool like `statacons` can complement literate programming. 

Note that the examples below do not provide complete replication archives and likely will not work "out of the box." Rather, they are intended to give some ideas and model code.

## Example 1: dyndoc 

We produced our [web tutorial](https://bquistorff.github.io/statacons/swc.html) using Stata's `dyntext` command, with one `.dyndoc` file producing each `.md` web page. We used an `SConstruct` to manage this process. Note that many of these `.dyndoc` files themselves called `SConstruct`s that managed Stata processes, and `statacons` handled this complex process (Stata calls python to run an SConstruct, which calls Stata's batch mode to process a `.dyndoc` file using the `dyntext` command (and arguments), during which Stata calls python to run another SConstruct, which calls Stata's batch mode to process a `.do` file) with no hiccups.

We have provided the `dyndoc` and `SConstruct` files here. The ``master'' SConstruct is `SConstruct-compile`.

[SConstructs (zip file)](https://github.com/bquistorff/statacons/raw/main/examples/webTutorial-SConstructs.zip)

[dyndocs (zip file)](https://github.com/bquistorff/statacons/raw/main/examples/webTutorial-dyndocs.zip)

## Example 2: texdoc

We used `texdoc` ([Jann, Stata Journal, 2016](http://journals.sagepub.com/doi/10.1177/1536867X1601600201)) to write Section 2 of our paper ("Introduction by Example"). We provide the main files, in particular `introExample.texdoc` and several associated SConstructs, in the zip-file below. 

[introExampleTexdoc.zip](https://github.com/bquistorff/statacons/raw/main/examples/introExampleTexdoc.zip)
