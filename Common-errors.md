Contribute common errors with diagnosis and treatment here.

# Error when computing dta-signature

There was a bug in early versions of `complete_datasignature.ado` that caused errors when data labels or notes included double-quotes.

Update `complete_datasignature.ado`:

~~~~
net install statacons, from(https://raw.github.com/bquistorff/statacons/main/) force replace
~~~~

If you have `statacons` and `complete_datasignature` installed in multiple locations, you may need to update both the "local" and "default" locations. The explanation is a bit complex, but essentially the problem is that when Python opens Stata for the purpose of creating file signatures, it may not see a local `profile.do` directing it to the local version of `complete_datasignature`.

# File conflicts (Error 608)

scons or statacons may fail if you do not have write access to a file. One way for this to happen is if you have been working directly in Stata and Stata still has a file open.

Stata screen output:
~~~~
Running: "C:\Program Files\Stata16\StataMP-64.exe" /e do "code\basicProgramEffects-Lin-AllVill-groupLevel-tabfig.do".
  Starting in hidden desktop (pid=79904).
scons: *** [output\tab\tex\grSh_r5HygOwn_Lin_AllVill_wtd.tex] Error 608
scons: building terminated because of errors.
Error from Python: 2
r(7103);
~~~~

log-file:
~~~~
file W:\bd_sanitation_social\analysis\temp/basicProgramEffects-Lin-AllVill-groupLevel-tabfig-TEMP.smcl
    cannot be modified or erased; likely cause is read-only directory or file
r(608);

end of do-file
r(608);

~~~~

Solution: instruct Stata to close the relevant files (e.g., `log close _all` or `file close _all`), if this fails exit and restart Stata.

~~~~
. log close _all
      name:  local_log
       log:  w:\BD_Sanitation_Social\analysis\temp/basicProgramEffects-Lin-AllVill-groupLevel-tabfig-TEMP.smcl
  log type:  smcl
 closed on:  27 May 2022, 12:18:50
~~~~

# do-files take much longer than expected

Check that you have installed the Python package `pywin32`. To install, open the relevant command prompt (e.g., Powershell, Anaconda Powershell Prompt):

~~~~
pip install pywin32
~~~~

You may have to run the terminal app in Administrator mode.

# deprecation warnings 

If you get a warning message such as

~~~
C:\ado\plus/py/runscons.py:40: DeprecationWarning: pkg_resources is deprecated as an API. 
See https://setuptools.pypa.io/en/latest/pkg_resources.html
  from pkg_resources import packaging
~~~

be sure you have [updated](https://bquistorff.github.io/statacons/installation.html#updating-statacons) to the latest version of `statacons`, including the `.py` modules:

~~~
net install statacons, from(https://raw.github.com/bquistorff/statacons/main/) force replace
~~~

