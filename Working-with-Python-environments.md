If you are using statacons only to build a Stata project, you don't need to
worry about Python environments -- statacons will just work.

But many projects combine a statacons build with *other* Python work: maybe you
also make maps with GeoPandas, clean data with pandas, or call Python from
inside Stata. As soon as that happens, it is a very good idea to set up a
dedicated **Python environment** for your project.

An environment is just a self-contained bundle of Python and the packages your
project needs. Keeping one per project means:

- everyone working on the repo uses the *same* Python and the *same* package
  versions, so the build behaves the same on every computer, and
- your project's packages don't clash with packages you use for other work.

## Describe your environment in an `environment.yml` file

The cleanest way to set this up (with conda/miniconda) is to write a small text
file called `environment.yml` and commit it to your repository. Because it lives
in the repo, it is kept under version control and shared automatically with
anyone who clones the project.

Here is a simple example. Save it as `environment.yml` in the top folder of your
project:

```yaml
name: myproject

channels:
  - conda-forge

dependencies:
  - python=3.12

  # the build tool
  - scons

  # any other packages your project needs, for example:
  - pandas
  - geopandas

  # packages that are only available via pip
  - pip
  - pip:
      - pystatacons
```

Change `name:` to whatever you want to call your environment, and add or remove
packages under `dependencies:` to match your project.

## Create the environment

Open a terminal (Anaconda Prompt on Windows), go to your project folder, and run
this **once**:

```
conda env create -f environment.yml
```

From then on, **activate** the environment each time you sit down to work on the
project, before you run your build:

```
conda activate myproject
```

If you later edit `environment.yml` (for example to add a package), update the
environment with:

```
conda env update -f environment.yml --prune
```

For more detail on conda environments, see the official guide:
<https://conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html>

## Tell Stata to use this environment

When statacons runs your build, it does so through Stata -- so we want to make
sure Stata uses *this* Python environment, and not whatever default Python
happens to be installed on the computer. Pointing Stata at your project
environment keeps the build consistent with the packages you listed in
`environment.yml`.

An additional reason is that your project may call Python *from inside Stata*
directly (for example with the `python:` command) for other tasks. Pointing
Stata at the environment means those calls use the same Python and the same
packages too.

### Single user

The easiest way is to add two lines to your project's `profile.do` (the file
Stata runs automatically when it starts up in your project folder). Add these,
adjusting the paths to match where your environment lives on your computer:

```
python set exec C:\Users\jsmith\miniconda3\envs\myproject\python.exe
python set userpath C:\Users\jsmith\miniconda3\envs\myproject\Lib\site-packages
```

To find the correct path on your machine, activate the environment and run:

```
conda info --envs
```

The path shown next to your environment name is the folder to use (add
`\python.exe` and `\Lib\site-packages` as above).

### Shared project / version control

Many teams keep `profile.do` under version control so that everyone working on
the repo shares the same Stata settings. In that case you should **not** put a
path like the one above directly in `profile.do` -- each user's environment
lives in a different place (different user name, different install folder), so a
hard-coded path would only work for one person.

The simplest fix is to keep the shared `profile.do` free of personal paths, and
have it pull in a small **local** file that each user creates for themselves.

First, add this one line to the shared, version-controlled `profile.do`:

```stata
capture noisily include profile_local.do
```

Then each user creates their own `profile_local.do` in the project folder,
containing just their two lines:

```
python set exec C:\Users\jsmith\miniconda3\envs\myproject\python.exe
python set userpath C:\Users\jsmith\miniconda3\envs\myproject\Lib\site-packages
```

Finally, add `profile_local.do` to your `.gitignore` so it is never tracked:

```
profile_local.do
```

This is the same idea as keeping project-wide settings in a shared file while
each person keeps their own personal settings in a separate, untracked file
(just like statacons' own `config_project.ini` vs `config_local.ini`). The
`capture` at the start means nothing breaks if a user hasn't created their
`profile_local.do` yet.

## A heads-up: switching environments can trigger rebuilds

Once you have an environment set up, try to stick with it. If you build your
project in one environment and then run the build again from a *different*
environment, statacons may decide it needs to rebuild everything -- even if you
haven't changed any code or data, and even if both environments have the exact
same versions of statacons and pystatacons installed.

This is expected behavior, not a bug, and it is easy to avoid. See
[Everything rebuilds after switching Python environments](Common-errors#everything-rebuilds-after-switching-python-environments)
on the Common errors page for the explanation and what to do about it.
