Based on http://repec.org/bocode/e/estout/installation.html 

If you cannot use `net install` due to firewall issues or a non-networked computer, you may install statacons as follows:

1. Download [statacons.zip](https://github.com/user-attachments/files/23102419/statacons.zip)

2. Extract statacons.zip to a temporary directory on your hard disk, e.g., `C:/temp`.

3. Start Stata and type 

~~~
net from "c:/temp"
~~~

where `c:/temp` stands for the temporary directory where you have extracted the files from statacons.zip. You must provide the full, absolute path.

4. Type 
~~~
net install statacons, force replace 
~~~


5. Type 

~~~
which statacons
~~~

to confirm statacons has been installed where you expect.



[statacons.zip](https://github.com/user-attachments/files/23102419/statacons.zip)