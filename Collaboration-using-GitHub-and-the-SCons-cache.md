See Section 7 of the published paper ([Appendix B](https://bquistorff.github.io/statacons/appendix-B-CollaborativeWorkflows.html) of the pre-publication drafts) for a general discussion of using `statacons` in collaborations: [Collaborative Workflows](https://bquistorff.github.io/statacons/appendix-B-CollaborativeWorkflows.html).

Here, we provide a worked example of a collaborative workflow using `statacons`, GitHub and the SCons cache.

The goals of this exercise are to

1. Show how to collaborate just with shared code on github

2. Show that the issue with this is that each user has to rebuild files every time

3. Show how to add a shared scons cache on Dropbox to fix this issue

In [Part 1: Shared Code on GitHub](Collaboration-with-Statacons,-Part-1,-Shared-code-on-GitHub), we address goals 1 and 2.

In [Part 2: Shared outputs using the SCons cache](Collaboration-with-Statacons,-Part-2,-Shared-outputs-using-the-SCons-cache), we address goal 3.

