# Part 2: Shared outputs using the SCons cache


## User A and B designate a shared cache directory

Now, User A and User B repeat the process of Part 1 with a shared cache directory. 

In the SConstruct, we can designate a shared folder to store the cache: 

(In this case, dropbox is used for sharing.)

Here is an example of designating a cache directory directly in a SConstruct file. This is also called hard-coding. 

`CacheDir(“_shared folder path_”) \`


![alt_text](images/image18.png "image_tooltip")


You can also set this up in the config_local file. This is preferable, especially for projects with multiple collaborators with different paths to the location of the shared cache folder (e.g., Dropbox) because you can update the SConstruct without needing to replace the hard coded directory file each time the SConstruct changes. 


![alt_text](images/image19.png "image_tooltip")


In the Sconstruct, you add these lines. (The last line in the important one, the rest are commented out.)

![alt_text](images/image20.png "image_tooltip")


Initially, scons_cache directory is empty.


![alt_text](images/image21.png "image_tooltip")


## 2.1 User A makes edits to dataprep.do

This will be the same edit as above. Similarly, User B starts with statacons having most recently run the unedited version of dataprep.do. 


## 2.2 User A runs statacons, debug(explain) but uses the cache

Next, User A runs the updated dataprep file.


![alt_text](images/image22.png "image_tooltip")


The outputs show up in the cache folder for User A.


![alt_text](images/image23.png "image_tooltip")


As well as for User B.


![alt_text](images/image24.png "image_tooltip")


## 2.3 User A posts code to GitHub

User A posts the code to GitHub. This process is the same as before


## 2.4 User B pulls edited dataprep.do from GitHub, runs statacons

User B pulls the edited dataprep.do file over GitHub. 


![alt_text](images/image25.png "image_tooltip")


User B  runs statacons, and is able to retrieve the output files.  

`cache_debug(-)` shows which outputs statacons wants to pull from the cache and which are successfully pulled. In this case, all three are a success.


![alt_text](images/image26.png "image_tooltip")


Notice that none of the do-files need to run, statacons simply pulls the outputs from the cache.


## 2.5 User B makes edits to analysis.do and runs statacons

Now, User B edits ‘analysis.do’ and  reruns statacons. Notice only analysis is running now. The outputs are defined as misses because they haven’t been built using the updated code.


![alt_text](images/image27.png "image_tooltip")


User A sees the new outputs appear in the cache. Here is the before:


![alt_text](images/image28.png "image_tooltip")


And the after:

![alt_text](images/image29.png "image_tooltip")


User B

![alt_text](images/image30.png "image_tooltip")


Notice there are now 5 files in the cache. The old versions of scatterplot.pdf and regressionTable.tex are still present. 


## 2.6 User B pushes code to GitHub

User B shares the new code file with User A on the GitHub repository. 


## 2.7 User A pulls edited analysis.do


## 2.8 User A runs statacons

User A pulls the new `analysis.do’ and runs ‘statacons’ again. User A’s statacons recognizes the cache outputs (scatterlot.pdf and resgressionTable.tex”) of ‘analysis.do’ and does not rebuild the outputs. 


![alt_text](images/image31.png "image_tooltip")


User A’s outputs have updated locally, even though analysis.do didn’t run.


![alt_text](images/image32.png "image_tooltip")



## Caveats and Best Practices when using the SCons cache

Users should take care not to update the cache unnecessarily, and only update the cache when work is complete. Repeatedly pushing work in progress to the cache will cause the cache to get bloated. See the discussion in Appendix B on the cache_readonly, cache_disable and cache_force options, and the Wiki page on disabling the cache by default ([https://github.com/bquistorff/statacons/wiki/Cache-with-cache-disabled-as-default](https://github.com/bquistorff/statacons/wiki/Cache-with-cache-disabled-as-default)). 


---

**SCons cache** options from Appendix B

**cache_debug(-) **prints information on the cache files being used to the screen

   SCons equivalent: --cache-debug=-

**cache_debug(_file_) **saves information on the cache files being used to _file_

   SCons equivalent: --cache-debug=_file_

**cache_disable **tells statacons to not write files to the cache, nor use files from the cache

   SCons equivalent: --cache-disable, --no-cache

**cache_force **writes all derived files to the cache, whether they are built in this call to SCons or have previously been built. This overrides the default, which is to write only files that are built or rebuilt in the current call to SCons

   SCons equivalent: --cache-force, --cache-populate

**cache_readonly **will use files from the cache but will not write files to the cache

   SCons equivalent: --cache-readonly

**cache_show **by default, SCons will print “**retrieved _file _from cache**”** **to the screen when it pulls a file from the cache rather than building it. With **cache_show **enabled, SCons will instead print what it _would have done_ to build the file if it had not used the cache

   SCons equivalent: --cache-show