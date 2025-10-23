Based on http://repec.org/bocode/e/estout/installation.html 

If you cannot use `net install` due to firewall issues or a non-networked computer, you may install statacons as follows:

1. Download [statacons-main.zip](https://github.com/bquistorff/statacons/archive/refs/heads/main.zip) from https://github.com/bquistorff/statacons/archive/refs/heads/main.zip

2. Extract statacons-main.zip to a temporary directory on your hard disk, e.g., `C:/temp/statacons-main`.

3. Start Stata and type 

~~~
net from "c:/temp/statacons-main"
~~~

where `c:/temp/statacons-main` stands for the directory with the files extracted from statacons.zip. This must be the directory containing `stata.toc` and `stata.pkg`. You must provide the full, absolute path.

4. Type 
~~~
net install statacons, force replace 
~~~


5. Type 

~~~
which statacons
~~~

to confirm statacons has been installed where you expect.

6. (Optional) Erase the temporary files (in this example, in `C:\Temp\statacons-main`)

