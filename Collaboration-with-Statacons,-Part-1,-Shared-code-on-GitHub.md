# Wiki: Collaborative workflows


# Goal

**1. Show how to collaborate just with shared code on github**

**2. Show that the issue with this is that each user has to rebuild files every time**

**3. Show how to add a shared scons cache on Dropbox to fix this issue**

_Suppose that Users A and B are collaborating on the Introductory Example of Section 2. User A is working primarily on the dataprep task and User B is working primarily on analysis. We'll distinguish between User A and User B by using different schemes, User A will use gray-blue scheme and User B will use black-yellow scheme._


# Part 1. Sharing Code on GitHub

We give a demonstration of real time collaboration, following these steps:



1. User A makes edits to dataprep.do and runs statacons
2. User A pushes the code to GitHub
3. User B gets the edited code from GitHub
4. User B runs the latest code using statacons
5. User B makes edits to analysis.do and runs statacons to update the outputs
6. User B pushes the code to GitHub
7. User A gets the latest code from GitHub
8. User A runs statacons to get the updated outputs

Our demonstration will show how this collaboration would go both with the cache and without the cache.

Throughout the tutorial, User A uses a lighter interface while User B has Stata and GitHub desktop on dark mode.


## 1.1  User A makes edits to dataprep.do

User A edits ‘dataprep.do’, creating a cubed variable, then reruns statacons and sees the changes.
![part1 1 1](https://user-images.githubusercontent.com/92002881/183445307-5e4ff3b3-b89b-40fe-ab5d-6c0fd8f3d19e.png)

## 1.2 User A runs statacons, debug(explain) 

User A’s Statacons rebuilds ‘auto-modified.dta’ and parts of the signature of ‘auto-modified.dta’ were changed due to editing, so statacons re-runs analysis.do to re-build the final outputs.





## 1.3 User A pushes edits to GitHub

The GitHub desktop should now look like this for User A. The yellow box next to dataprep.do under the changes tab indicates that dataprep.do was changed, while the green highlighting shows which lines were added to the do-file. Removed lines would be highlighted in red. 


In the bottom left corner, a user can name the commit, and commit the changes. We recommend using a descriptive name rather than simply “update _filename_” like GitHub suggests, in order to more accurately be able to go back and understand the purpose of the changes.

 
After committing, User A sees this screen. User A still needs to push the code before collaborators will be able to see it. The button to push to the origin is located in the center of the top taskbar.




## 1.4 User B gets edited code from GitHub

When User B pulls up the GitHub desktop, they will see an option to fetch the origin. Fetching the origin tells you if there have been any changes uploaded by collaborators.




After fetching the origin, User B will see the option to pull the changes that were uploaded by User A. 


These changes automatically update where the GitHub repository is stored locally.


## 1.5 User B runs the latest code using statacons

We’re assuming that User B had been up to date before the change to dataprep.do. The tree shows that ‘auto-modified.dta' is no longer current.


Now, User B runs statacons with the updated dataprep.do file**. 

**Note that stata reruns dataprep.do to recreate ‘auto-modified.dta’, then runs analysis.do because ‘auto-modified.dta’ has now changed. 



** **


## 1.6 User B makes edits to analysis.do, runs statacons, and pushes edits to GitHub

Now, User B edits ‘analysis.do’ User B’s original analysis.do is here.







User B adds a title to the scatter plot.




User B now runs statacons again. Notice analysis.do runs but dataprep.do does not.





User B pushes the edited analysis.do on github.



## 1.7 User A gets edited ‘analysis.do’ code from GitHub and runs statacons

User A pulls the updated analysis.do from GitHub and reruns statacons. analysis.do has changed, so we expect that statacons will run it again. When using the tree(status,prune) option, notice that scatterplot.pdf and regressionTable.tex are not current. 






As expected, statacons re-built scatterplot.pdf because its source file analysis.do changed.

This task had a relatively simple dependency tree, and was not costly as far as time. However, on a more involved project, you do not want to be rerunning everything after each minor edit to a do-file. Using the cache will eliminate this issue. 


## Caveats and Best Practices When Sharing Code on GitHub

End-of-line (EOL) and tab characters

Different operating systems have different conventions for how to demarcate the end of a line of text. GitHub usually handles this smoothly but if you are seeing SCons apparently “mistakenly” detecting that a code file has changed, this may be the cause.

Similarly, different text editors (including the Stata do-file editor) may handle tabs and other “invisible” characters differently, so you may want to coordinate with your collaborators on what editor to use and make sure your editors’ settings are not conflicting.

For the Stata do-file editor, see “Edit - Preferences - General - Indentation” and “Edit - Preferences - Advanced - Line Endings”


