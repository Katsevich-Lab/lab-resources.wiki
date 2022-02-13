Here's how to get up to speed if you're just starting out!

# Get plugged into the lab

**Join the Slack workspace.** Create a Slack account and download the Slack desktop client if you haven't already. Ask Gene to invite you to join the Slack workspace.

**Join the Github organization.** Create a Github account if you haven't already. Ask Gene to invite you to join the Github organization.

**Join Mendeley group(s).** Create a Mendeley account online, and ask Gene to invite you to join any relevant Mendeley groups.

**Get a Wharton HPCC account.** Follow the instructions [online](https://research-it.wharton.upenn.edu/documentation/getting-an-account/) to get an HPCC account. 

# Read the wiki

Read through the "General", "Data and Code", and "Papers" sections of this wiki to get familiar with the lab infrastructure. Follow up with Gene (via Slack or Zoom) if you have any questions.

# Set up your laptop

**Organize your directories.** After having read [Organizing Data and Code](https://github.com/Katsevich-Lab/lab-resources/wiki/Organizing-Data-and-Code) and looked at the [sample directory structure](https://github.com/Katsevich-Lab/lab-resources/tree/main/sample-dir-structure), organize the directories on your local machine.

**Set up project and data directories.** Create top-level directories on your local machine corresponding to each [project](https://github.com/Katsevich-Lab/lab-resources/wiki/Organizing-Data-and-Code#data-artifacts-from-our-projects) and [external paper](https://github.com/Katsevich-Lab/lab-resources/wiki/Organizing-Data-and-Code#data-artifacts-from-external-papers) relevant to you. Note that all lower-level directories are created programmatically rather than by hand.

**Set up your config file.** Set up your config file to point to the project and data directories by following [these instructions](https://github.com/Katsevich-Lab/lab-resources/wiki/Organizing-Data-and-Code#paths-to-data-artifacts). ADD LINE TO BASH_PROFILE

**Install and set up Mendeley.** Download the Mendeley Desktop software if you haven't already, and set it up by following the instructions on [this page](https://github.com/Katsevich-Lab/lab-resources/wiki/Organizing-Papers).

**Install R and RStudio.** If you don't already have R or RStudio, follow the instructions [here](https://www.rstudio.com/products/rstudio/download/). 

**Install a LaTeX distribution and a LaTeX editor.** If you don't already have a LaTeX distribution installed, install [TeX Live](https://www.tug.org/texlive/). If you don't already have a LaTeX editor, install [TeXstudio](https://www.texstudio.org/).

**Generate an SSH key.** Generate an SSH key with a passphrase and set up your MacOS Keychain to cache your passphrase by following [these instructions](https://github.com/Katsevich-Lab/lab-resources/wiki/Generate-an-SSH-key).

**Set up SSH access to GitHub** by following [these instructions](https://github.com/Katsevich-Lab/lab-resources/wiki/Set-up-SSH-access-to-GitHub). 

**Install and set up git.** If you haven't already, install and set up git by following [these instructions](https://kbroman.org/github_tutorial/pages/first_time.html).


# Set up Wharton HPCC

**Gain access to HPCC.** Follow the [instructions](https://research-it.wharton.upenn.edu/documentation/access/) to gain access to HPCC. This will require first [setting up a VPN](https://research-it.wharton.upenn.edu/documentation/access/vpn/) if you'd like to access HPCC from off-campus.

**Set up password-less access to HPCC.** Copy your SSH public key to Wharton HPCC by typing
```
ssh-copy-id username@hpcc.wharton.upenn.edu
```
at the Terminal of your local machine and then entering your HPCC login credentials. At this point, you should be able to SSH into HPCC without entering your password; try it out by typing
```
ssh username@hpcc.wharton.upenn.edu
```
at the Terminal of your local machine.

Get an account on an HPC cluster, and repeat the above steps (setting up directories, config file, git, and rclone). If you don't already have an HPC account and/or haven't yet worked with a computer cluster, consult with Gene first.