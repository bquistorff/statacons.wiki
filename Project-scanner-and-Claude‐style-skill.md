We have experimented with a python-based scanner `scan_project.py` to identify source files (primarily do-files), dependencies and targets, and a python script `gen_sconstruct.py` to create a **draft** `SConstruct` based on the findings of `scan_project.py`. We also provide a Claude-style `SKILL.md` that suggests and then runs a workflow using these scripts.

None of these are officially supported and are very much user-beware. In limited experimentation, these have been successful at creating good first drafts, but require some user intervention, checking and editing.

We welcome feedback and improvements.

These materials are in the [examples](https://github.com/bquistorff/statacons/tree/main/examples) section of the repo, under [skills/create-sconstruct](https://github.com/bquistorff/statacons/tree/main/examples/skills/create-sconstruct):

- SKILL.md: detailed workflow (auto-generate via scanner or manual), scanner/generator usage, configuration and troubleshooting guidance. The skill is named `create-sconstruct`.
- assets/SConstruct-template.py: minimal SConstruct template for mixed Stata/Python pipelines.
- references/: in-depth docs for SCons (general and Python) and Statacons (general and habits/style). These are primarily intended as references for an LLM implementing the `create-sconstruct` skill, but may be useful to human readers as well.
- scripts/: README plus scan_project.py and gen_sconstruct.py to scan projects and generate SConstruct drafts/fragments (supports draft/overwrite/fragment modes and ado tracking flags).

These files provide an automated scanner->generator path (scan_results.yaml -> SConstruct.draft) and best-practice guidance for encoding do-file build order, dependency tracking, and mixing Python and Stata tasks.

Using the scripts requires Python 3.10 or more recent and the `pyyaml` Python package. To install `pyyaml`, enter the following at the appropriate command prompt:

~~~
pip install pyyaml
~~~

To confirm that the installation was successful (or to see if `pyyaml` is already available to you), enter the following at the appropriate command prompt:

~~~
pip show pyyaml
~~~
