A build tool like `statacons` can complement literate programming. 

As an example, we produced our [web tutorial](https://bquistorff.github.io/statacons/swc.html) using Stata's `dyntext` command, with one `.dyndoc` file producing each `.md` web page. We used an `SConstruct` to manage this process. Note that many of these `.dyndoc` files themselves called `SConstruct`s that managed Stata processes, and `statacons` handled this complex process (Stata calls python to run an SConstruct, which calls Stata's batch mode to process a `.dyndoc` file using the `dyntext` command (and arguments), during which Stata calls python to run another SConstruct, which calls Stata's batch mode to process a `.do` file) with no hiccups.

We have provided the `dyndoc` and `SConstruct` files here. The ``master'' SConstruct is `SConstruct-compile`.

[SConstructs (zip file)](https://github.com/bquistorff/statacons/blob/main/examples/webTutorial-SConstructs.zip)

[dyndocs (zip file)](https://github.com/bquistorff/statacons/blob/main/examples/webTutorial-dyndocs.zip)
