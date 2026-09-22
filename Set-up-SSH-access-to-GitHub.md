Open a web browser and navigate to [https://github.com/settings/keys](https://github.com/settings/keys). Click `New SSH key`. Create a title for your SSH key, like "My laptop" or "PARCC Betty". Use a separate key for each machine. To get the public key (adjust the filename if your key has a different name), type
```
cat ~/.ssh/id_ed25519.pub
```
at the command line of the machine you want to set up, and then copy-and-paste the resulting string into the `Key` box on GitHub. Then click `Add SSH key`. To test whether you have successfully set up SSH access to GitHub, go back to your Terminal and type
```
ssh -T git@github.com
```
If successful, you should see a message beginning `Hi <your GitHub username>!` and saying that GitHub does not provide shell access. Never paste or upload your private key.
