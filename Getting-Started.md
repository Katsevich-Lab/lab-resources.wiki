Here's how to get up to speed if you're just starting out!

# Get plugged into the lab

<details>
    <summary>[Click to expand]</summary>

**Join the Slack workspace.** Create a Slack account and download the Slack desktop client if you haven't already. Ask Gene to invite you to join the Slack workspace.

**Join the Github organization.** Create a Github account if you haven't already. Ask Gene to invite you to join the Github organization.

**Join Mendeley group(s).** Create a Mendeley account online, and ask Gene to invite you to join any relevant Mendeley groups.

**Get a Wharton HPCC account.** Follow the instructions [online](https://research-it.wharton.upenn.edu/documentation/getting-an-account/) to get an HPCC account. 

</details>


# Read the wiki

<details>
    <summary>[Click to expand]</summary>

Read through the "General", "Data and Code", and "Papers" sections of this wiki to get familiar with the lab infrastructure. Follow up with Gene (via Slack or Zoom) if you have any questions. Read through the [computing tutorials](https://github.com/Katsevich-Lab/lab-resources/wiki/Computing-Tutorials) that are relevant to you.

</details>


# Set up your laptop

<details>
    <summary>[Click to expand]</summary>

**Organize your directories.** After having read [Organizing Data and Code](https://github.com/Katsevich-Lab/lab-resources/wiki/Organizing-Data-and-Code) and looked at the [sample directory structure](https://github.com/Katsevich-Lab/lab-resources/tree/main/sample-dir-structure-local), organize the directories on your local machine.

**Set up project and data directories.** Create top-level data directories on your local machine corresponding to each [project](https://github.com/Katsevich-Lab/lab-resources/wiki/Organizing-Data-and-Code#data-artifacts-from-our-projects) and [external paper](https://github.com/Katsevich-Lab/lab-resources/wiki/Organizing-Data-and-Code#data-artifacts-from-external-papers) relevant to you. Note that all lower-level directories are created programmatically rather than by hand.

**Set up your local config file.** Set up your config file to point to the project and data directories by following [these instructions](https://github.com/Katsevich-Lab/lab-resources/wiki/Organizing-Data-and-Code#paths-to-data-artifacts). 

**Set up your Terminal.** If you do not have a file named `.bash_profile` in your home directory, then copy [.bash_profile](https://github.com/Katsevich-Lab/lab-resources/blob/main/sample-dir-structure-local/.bash_profile) there. Otherwise, paste the contents of the above file at the end of your existing `.bash_profile`. Make `bash` your default shell by executing the command
```
chsh -s /bin/bash
```
from your Terminal. Finally, set up Terminal command history search by following [these instructions](https://github.com/Katsevich-Lab/lab-resources/wiki/Terminal-command-history-search) (optional but useful).

**Install and set up Mendeley.** Download the Mendeley Desktop software if you haven't already, and set it up by following the instructions on [this page](https://github.com/Katsevich-Lab/lab-resources/wiki/Organizing-Papers).

**Install R and RStudio.** If you don't already have R or RStudio, follow the instructions [here](https://www.rstudio.com/products/rstudio/download/). 

**Set up your `.Rprofile`.** Copy this [.Rprofile](https://github.com/Katsevich-Lab/lab-resources/blob/main/sample-dir-structure-local/.Rprofile) to your home directory.

**Install a LaTeX distribution and a LaTeX editor.** If you don't already have a LaTeX distribution installed, install [TeX Live](https://www.tug.org/texlive/). If you don't already have a LaTeX editor, install [Visual Studio Code and LaTeX Workshop](https://mathjiajia.github.io/vscode-and-latex/).

**Generate an SSH key.** Generate an SSH key with a passphrase and set up your MacOS Keychain to cache your passphrase by following [these instructions](https://github.com/Katsevich-Lab/lab-resources/wiki/Generate-an-SSH-key).

**Set up SSH access to GitHub** by following [these instructions](https://github.com/Katsevich-Lab/lab-resources/wiki/Set-up-SSH-access-to-GitHub). 

**Install and set up git.** If you haven't already, install and set up git by following [these instructions](https://kbroman.org/github_tutorial/pages/first_time.html).

**Clone relevant repositories** onto your local machine by navigating in the Terminal to the directory where you'd like code to be and running commands like 
```
git clone git@github.com:Katsevich-Lab/symcrt-project.git
```

</details>


# Set up Wharton HPCC

<details>
    <summary>[Click to expand]</summary>

**Gain access to HPCC.** Follow the [instructions](https://research-it.wharton.upenn.edu/documentation/access/) to gain access to HPCC, if you don't already have it. This will require first [setting up a VPN](https://research-it.wharton.upenn.edu/documentation/access/vpn/) if you'd like to access HPCC from off-campus.

**Log onto HPCC and get onto a compute node.** Log onto HPCC (by typing `ssh <username>@hpc3.wharton.upenn.edu` in your laptop's Terminal if you are on Mac or by using [MobaXterm](https://research-it.wharton.upenn.edu/tools/Mobaxterm/) if you are on Windows). When you first enter HPCC, you land in a *login node,* which is like a lobby area. Pretty much always, you'll want to get onto a "compute node", which is where the computing action takes place. To get onto a compute node, type `qlogin` at the HPCC terminal.

**Make sure you are part of the `ekatsevi` team.** To this end, type `getent group ekatsevi` and `qconf -su stat_ekatsevi_team` at the HPCC Terminal and make sure that your username shows up in both places. If not, let Gene know. 

**Create `data` and `code` directories.** Create your `code` directory by typing the following at the HPCC terminal:
```
mkdir ~/code
```
Link your `data` directory to Gene's by typing the following at the HPCC terminal:
```
ln -sf /home/stat/ekatsevi/data ~/data
```
The `data` directory links to Gene's `data` directory, which already contains many files relevant to our work. The `code` directory will house git repositories relevant to your work. 

**Set up password-less access to HPCC** by following [these instructions](https://github.com/Katsevich-Lab/lab-resources/wiki/Set-up-password-less-access-to-HPCC).

**Generate an SSH key** without a passphrase (and therefore no need to cache the passphrase) by following [these instructions](https://github.com/Katsevich-Lab/lab-resources/wiki/Generate-an-SSH-key).

**Set up SSH access to GitHub** by following [these instructions](https://github.com/Katsevich-Lab/lab-resources/wiki/Set-up-SSH-access-to-GitHub). 

**Install Nextflow** if you need Nextflow for your work. To do so, execute the following lines on HPCC:
```
mkdir ~/bin
cd ~/bin
wget https://github.com/nextflow-io/nextflow/releases/download/v22.10.8/nextflow
chmod u+x nextflow
mkdir ~/.nextflow
```

**Point your configuration files to Gene's.** Each user has several important configuration files on HPCC. You should define yours by simply pointing to Gene's by executing the following lines on HPCC (if you are curious, you can read about symbolic links [here](https://www.freecodecamp.org/news/symlink-tutorial-in-linux-how-to-create-and-remove-a-symbolic-link/).)

```
ln -sf /home/stat/ekatsevi/.inputrc ~/.inputrc
ln -sf /home/stat/ekatsevi/.bashrc ~/.bashrc
ln -sf /home/stat/ekatsevi/.nextflow/config ~/.nextflow/config
ln -sf /home/stat/ekatsevi/.research_config ~/.research_config
ln -sf /home/stat/ekatsevi/.Rprofile ~/.Rprofile
```

**Clone relevant repositories** onto HPCC by navigating to `~/code` via 
```
cd ~/code
```
and then running commands like 
```
git clone git@github.com:Katsevich-Lab/symcrt2-project.git
```

</details>
