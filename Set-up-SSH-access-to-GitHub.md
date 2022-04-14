Open a web browser and navigate to [https://github.com/settings/keys](https://github.com/settings/keys). Click the green button `New SSH key`. Create a title for your SSH key, like "My MacBook Pro" or "Wharton HPCC". To get the key itself, type 
```
cat ~/.ssh/id_ed25519.pub
```
at the command line of the machine you want to set up, and then copy-and-paste the resulting string into the `Key` box on GitHub. Then click `Add SSH key`. To test whether you have successfully set up SSH access to GitHub, go back to your Terminal and type
```
ssh -T git@github.com
```
If successful, you should see a message like `Hi ekatsevi! You've successfully authenticated, but GitHub does not provide shell access.`.