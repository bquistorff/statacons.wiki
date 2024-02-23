# Part 1. Sharing Code on GitHub

_Suppose that Users A and B are collaborating on the Introductory Example of Section 2. User A is working primarily on the dataprep task and User B is working primarily on analysis. We'll distinguish between User A and User B by using different schemes, User A will use gray-blue scheme and User B will use black-yellow scheme._

We give a demonstration of real time collaboration, following these steps:

1. User A makes edits to dataprep.do 
2. User A runs statacons
3. User A pushes the code to GitHub
4. User B gets the edited code from GitHub
5. User B runs the latest code using statacons
6. User B makes edits to analysis.do and runs statacons to update the outputs
7. User B pushes the code to GitHub
8. User A gets the latest code from GitHub and runs statacons to create the updated outputs

Our demonstration will show how this collaboration would go both with the cache and without the cache.

Throughout the tutorial, User A uses a lighter interface while User B has Stata and GitHub desktop on dark mode.


## 1.1  User A makes edits to dataprep.do

User A edits ‘dataprep.do’, creating a cubed variable

![part1 1 1](https://user-images.githubusercontent.com/92002881/183445307-5e4ff3b3-b89b-40fe-ab5d-6c0fd8f3d19e.png)
![part1 1 2](https://user-images.githubusercontent.com/92002881/183445700-0869fd06-934e-47e5-a03e-b88f8ff31061.png)

## 1.2 User A runs statacons, debug(explain) 

User A’s `statacons` rebuilds ‘auto-modified.dta’ and parts of the signature of ‘auto-modified.dta’ were changed due to editing, so `statacons` re-runs ‘analysis.do’ to re-build the final outputs.

![part1 2 1](https://user-images.githubusercontent.com/92002881/183446661-0c66ce25-eff4-44c0-8091-bd260dca399a.png)
![part1 2 2](https://user-images.githubusercontent.com/92002881/183446663-b9c3cc2a-23b4-48ed-8746-a86b414d5179.png)

## 1.3 User A pushes edits to GitHub

The GitHub desktop should now look like this for User A. The yellow box next to ‘dataprep.do’ under the changes tab indicates that ‘dataprep.do’ was changed, while the green highlighting shows which lines were added to the `.do` file. Removed lines would be highlighted in red. 

![part1 3 1](https://user-images.githubusercontent.com/92002881/183446664-5221963b-bc51-4aca-aeed-a9d3d6dd66c1.png)

In the bottom left corner, a user can name the commit, and commit the changes. We recommend using a descriptive name rather than simply “update _filename_” like GitHub suggests, in order to more accurately be able to go back and understand the purpose of the changes.

![part1 3 2](https://user-images.githubusercontent.com/92002881/183446665-4a882f21-a63b-4253-b903-9fccb11b4b65.png)

 
After committing, User A sees this screen. User A still needs to push the code before collaborators will be able to see it. The button to push to the origin is located in the center of the top taskbar.

![part1 3 3](https://user-images.githubusercontent.com/92002881/183446667-fb6fe336-71e6-4a40-a71a-76dc784890ac.png)



## 1.4 User B gets edited code from GitHub

When User B pulls up the GitHub desktop, they will see an option to fetch the origin. Fetching the origin tells you if there have been any changes uploaded by collaborators.

![part1 4 1](https://user-images.githubusercontent.com/92002881/183446669-f02b2026-7a85-4e49-a8b6-f1530562028e.png)


After fetching the origin, User B will see the option to pull the changes that were uploaded by User A. 

![part1 4 2](https://user-images.githubusercontent.com/92002881/183446670-ca85b866-48d5-4d14-abca-a6da0868352b.png)


These changes automatically update where the GitHub repository is stored locally.


## 1.5 User B runs the latest code using statacons

We’re assuming that User B had been up to date before the change to ‘dataprep.do’. The tree shows that ‘auto-modified.dta’ is no longer current.

![part1 5 1](https://user-images.githubusercontent.com/92002881/183446673-15496804-74a4-4619-979b-ad70116db44d.png)


Now, User B runs `statacons` with the updated ‘dataprep.do’ file**. \

![part1 5 2](https://user-images.githubusercontent.com/92002881/183446675-9d8c0f93-4fae-46a1-8e29-4144c9f6c329.png)

**Note that stata reruns ‘dataprep.do’ to recreate ‘auto-modified.dta’, then runs ‘analysis.do’ because ‘auto-modified.dta’ has now changed. 



** **


## 1.6 User B makes edits to analysis.do and runs `statacons`
Now, User B edits ‘analysis.do’. 

User B’s original ‘analysis.do’ is here.

![part1 6 1](https://user-images.githubusercontent.com/92002881/183446677-352c08d0-a1c4-40be-8896-fe639a179363.png)

User B adds a title to the scatter plot.

![part1 6 2](https://user-images.githubusercontent.com/92002881/183446678-9ff1442a-3a92-4b87-8392-03661a5b076f.png)

User B now runs `statacons` again. Notice ‘analysis.do’ runs but ‘dataprep.do’ does not.

![part1 6 3](https://user-images.githubusercontent.com/92002881/183446679-ef1f92d2-39df-4993-891a-c0865c207e63.png)

## 1.7 User B pushes edits to GitHub

User B pushes the edited ‘analysis.do’ on github.

![part1 6 4](https://user-images.githubusercontent.com/92002881/183446680-c43688d8-0c53-4177-9c62-c17e12919daa.png)



## 1.8 User A gets edited ‘analysis.do’ code from GitHub and runs statacons

User A pulls the updated ‘analysis.do’ from GitHub and reruns `statacons`. ‘analysis.do’ has changed, so we expect that `statacons` will run it again. When using the `tree(status,prune)` option, notice that ‘scatterplot.pdf’ and ‘regressionTable.tex’ are not current. 

![part1 7 1](https://user-images.githubusercontent.com/92002881/183446682-b95ca074-072f-48dc-a876-dddd6770a388.png)
![part1 7 2](https://user-images.githubusercontent.com/92002881/183446659-f33ae7a4-55b1-43a4-b271-7b4a9bc274d8.png)

As expected, `statacons` re-built  ‘scatterplot.pdf’ because its source file ‘analysis.do’ changed.

## The issue: rebuilding outputs

Notice that this process involved some rebuilding of outputs. Specifically, in Step 1.5, User B had to run `datatprep.do` to build `auto-modified.dta`, which User A had already built in Step 1.2. Similarly, in Step 1.9, User A had to run `analysis.do` to build its targets, which User B had already done in Step 1.6.

In this example, rebuilding files does not take a long time. However, on a more complex project, you do not each collaborator to have to rebuild all targets. Using the SCons cache will eliminate this issue. We add the cache to this worked example in [Part 2: Shared outputs using the SCons cache](Collaboration-with-Statacons,-Part-2,-Shared-outputs-using-the-SCons-cache).


## Caveats and Best Practices When Sharing Code on GitHub

End-of-line (EOL) and tab characters

Different operating systems have different conventions for how to demarcate the end of a line of text. GitHub usually handles this smoothly but if you are seeing SCons apparently “mistakenly” detecting that a code file has changed, this may be the cause.

Similarly, different text editors (including the Stata do-file editor) may handle tabs and other “invisible” characters differently, so you may want to coordinate with your collaborators on what editor to use and make sure your editors’ settings are not conflicting.

For the Stata do-file editor, see “Edit - Preferences - General - Indentation” and “Edit - Preferences - Advanced - Line Endings”


