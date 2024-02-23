# Part 2: Shared outputs using the SCons cache

Recall from [Part 1: Shared Code on GitHub](Collaboration-with-Statacons,-Part-1,-Shared-code-on-GitHub), the [issue](Collaboration-with-Statacons,-Part-1,-Shared-code-on-GitHub#the-issue-rebuilding-outputs) was unnecessary rebuilding of outputs:

> Notice that this process involved some rebuilding of outputs. Specifically, in Step 1.5, User B had to run `datatprep.do` to build `auto-modified.dta`, which User A had already built in Step 1.2. Similarly, in Step 1.9, User A had to run `analysis.do` to build its targets, which User B had already done in Step 1.6.

> In this example, rebuilding files does not take a long time. However, on a more complex project, you do not each collaborator to have to rebuild all targets. Using the SCons cache will eliminate this issue.

Here, we add the cache to this worked example.

## User A and B designate a shared cache directory

Now, User A and User B repeat the process of Part 1 with a shared cache directory. 

In the SConstruct, we can designate a shared folder to store the cache: 

(In this case, dropbox is used for sharing.)

Here is an example of designating a cache directory directly in a SConstruct file. This is also called hard-coding. 

`CacheDir(“ shared folder path ”)`

![part2 0 1](https://user-images.githubusercontent.com/92002881/183453711-dd702bdf-6f7c-4407-bc60-06af9fd1d286.png)

You can also set this up in the `config_local file`. This is preferable, especially for projects with multiple collaborators with different paths to the location of the shared cache folder (e.g., Dropbox) because you can update the SConstruct without needing to replace the hard coded directory file each time the SConstruct changes. 


![part2 0 2](https://user-images.githubusercontent.com/92002881/183453712-8acf7c50-d322-48cf-ab6f-83d4cfe6f4f3.png)


In the Sconstruct, you add these lines. (The last line in the important one, the rest are commented out.)

![part2 0 3](https://user-images.githubusercontent.com/92002881/183453713-4804fe42-cdb4-4201-9fc8-7d2a6660dde9.png)


Initially, `scons_cache` directory is empty.


![part2 0 4](https://user-images.githubusercontent.com/92002881/183453714-286c689c-84ca-4359-8f5e-57575887bd1f.png)


## 2.1 User A makes edits to dataprep.do

This will be the same edit as above. Similarly, User B starts with `statacons` having most recently run the unedited version of ‘dataprep.do’. 


## 2.2 User A runs statacons, debug(explain) but uses the cache

Next, User A runs the updated ‘dataprep.do’ file.


![part2 2 1](https://user-images.githubusercontent.com/92002881/183453716-76b7224d-7276-410f-a175-743896793cf0.png)


The outputs show up in the cache folder for User A.


![part2 2 2](https://user-images.githubusercontent.com/92002881/183453717-cf09a4e2-960f-4199-b496-a0af63f4a2d1.png)


As well as for User B.


![part2 2 3](https://user-images.githubusercontent.com/92002881/183453690-304a910d-5c58-4751-a9a3-122139c16ebe.png)


## 2.3 User A posts code to GitHub

User A posts the code to GitHub. This process is the same as before.


## 2.4 User B pulls edited dataprep.do from GitHub, runs statacons

User B pulls the edited ‘dataprep.do’ file over GitHub. 


![part2 4 1](https://user-images.githubusercontent.com/92002881/183453694-d79d32bd-f18a-46ef-a5d7-79015b009fb3.png)


User B  runs `statacons`, and is able to retrieve the output files.  

`cache_debug(-)` shows which outputs `statacons` wants to pull from the cache and which are successfully pulled. In this case, all three are a success.


![part2 4 2](https://user-images.githubusercontent.com/92002881/183454247-d1b25a43-e5b7-4f9f-906d-f926b09ecd20.png)


Notice that none of the `.do` files need to run, `statacons` simply pulls the outputs from the cache.

![part2 4 3](https://user-images.githubusercontent.com/92002881/183454245-76ac3657-e370-4305-ba3f-5cfc9e16749a.png)

## 2.5 User B makes edits to analysis.do and runs statacons

Now, User B edits ‘analysis.do’ and  reruns `statacons`. Notice only ‘analysis.do’ is running now. The outputs are defined as misses because they haven’t been built using the updated code.


![part2 5 1](https://user-images.githubusercontent.com/92002881/183453701-bd4a3bba-67ed-4729-9291-63c61fa8950e.png)


User A sees the new outputs appear in the cache. Here is the before:


![part2 5 2](https://user-images.githubusercontent.com/92002881/183453702-b3204332-0859-41c5-9756-9a05b5c385a8.png)


And the after:

![part2 5 3](https://user-images.githubusercontent.com/92002881/183453704-62025364-e84f-417b-ab73-1f1ac06c8c86.png)


User B

![part2 5 4](https://user-images.githubusercontent.com/92002881/183453705-661ea7b6-f3ed-4dc3-b2cd-b9eb5a987e20.png)


Notice there are now 5 files in the cache. The old versions of ‘scatterplot.pdf’ and ‘regressionTable.tex’ are still present. 


## 2.6 User B pushes code to GitHub

User B shares the new code file with User A on the GitHub repository. 


## 2.7 User A pulls edited analysis.do


## 2.8 User A runs statacons

User A pulls the new ‘analysis.do’ and runs `statacons` again. User A’s `statacons` recognizes the cache outputs (‘scatterlot.pdf’ and ‘resgressionTable.tex’) of ‘analysis.do’ and does not rebuild the outputs. 


![part2 8 1](https://user-images.githubusercontent.com/92002881/183453708-5b7ab82f-0c95-4a8f-8360-0ca1cec3adce.png)


User A’s outputs have updated locally, even though ‘analysis.do’ didn’t run.


![part2 8 2](https://user-images.githubusercontent.com/92002881/183453710-a7a071fe-c58e-42ef-b7c9-53deb329d683.png)



## Caveats and Best Practices when using the SCons cache

Users should take care not to update the cache unnecessarily, and only update the cache when work is complete. Repeatedly pushing work in progress to the cache will cause the cache to get bloated. See the discussion in Appendix B on the `cache_readonly`, `cache_disable` and `cache_force options`, and the Wiki page on disabling the cache by default ([https://github.com/bquistorff/statacons/wiki/Cache-with-cache-disabled-as-default](https://github.com/bquistorff/statacons/wiki/Cache-with-cache-disabled-as-default)). 


---

**SCons cache** options from Appendix B

`cache_debug(-)` prints information on the cache files being used to the screen

   SCons equivalent: `--cache-debug=-`

`cache_debug(_file_)` saves information on the cache files being used to _file_

   SCons equivalent: `--cache-debug=_file_`

`cache_disable` tells `statacons` to not write files to the cache, nor use files from the cache

   SCons equivalent: `--cache-disable`, `--no-cache`

`cache_force` writes all derived files to the cache, whether they are built in this call to SCons or have previously been built. This overrides the default, which is to write only files that are built or rebuilt in the current call to SCons

   SCons equivalent: `--cache-force`, `--cache-populate`

`cache_readonly` will use files from the cache but will not write files to the cache

   SCons equivalent: `--cache-readonly`

`cache_show` by default, SCons will print “ **retrieved _file _from cache** ” to the screen when it pulls a file from the cache rather than building it. With `cache_show` enabled, SCons will instead print what it _would have done_ to build the file if it had not used the cache

   SCons equivalent: `--cache-show`