These instructions assume you have already [generated an SSH key on your local machine](https://github.com/Katsevich-Lab/lab-resources/wiki/Generate-an-SSH-key).

Copy your SSH public key from your local machine to Wharton HPCC by typing
```
ssh-copy-id username@hpcc.wharton.upenn.edu
```
at the Terminal of your local machine and then entering your HPCC login credentials. At this point, you should be able to SSH into HPCC without entering your password; try it out by typing
```
ssh username@hpcc.wharton.upenn.edu
```
at the Terminal of your local machine.