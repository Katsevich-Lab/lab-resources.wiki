Here's how to get up to speed if you're just starting out!

# Get plugged into the lab

<details>
    <summary>[Click to expand]</summary>

**Join the Slack workspace.** Create a Slack account and download the Slack desktop client if you haven't already. Ask Gene to invite you to join the Slack workspace.

**Join the Github organization.** Create a Github account if you haven't already. Ask Gene to invite you to join the Github organization.

**Set up Zotero.** Create a Zotero account and ask Gene which library or collection your project uses and whether you need an invitation to a shared group library.

**Get access to PARCC Betty.** Ask Gene to add your PennKey to the lab's Betty compute and VAST storage allocations in ColdFront. Follow [PARCC's getting-started guide](https://parcc.upenn.edu/training/getting-started/) to activate your account.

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

**Set up your Terminal.** Use your preferred shell; changing your default shell to Bash is not required for Betty. The sample `.bash_profile` in the repository contains an older HPCC synchronization helper and should not be copied as Betty setup. The optional [`.inputrc` history-search setup](https://github.com/Katsevich-Lab/lab-resources/wiki/Terminal-command-history-search) applies to Bash and other shells that use GNU Readline; other shells have their own key-binding settings.

**Install and set up Zotero.** Install the desktop app and browser connector, enable syncing, and follow [Organizing Papers](https://github.com/Katsevich-Lab/lab-resources/wiki/Organizing-Papers). For LaTeX work, install Better BibTeX if your project uses an automatically updated bibliography export.

**Install R and RStudio.** If you don't already have R or RStudio, follow the instructions [here](https://www.rstudio.com/products/rstudio/download/). 

**Set up your `.Rprofile`.** If you need the `.get_config_path()` helper on your laptop, copy the [sample `.Rprofile`](https://github.com/Katsevich-Lab/lab-resources/blob/main/sample-dir-structure-local/.Rprofile) to your home directory, after checking for an existing file. It does not need to load `devtools` or `conflicted` at every R startup. On Betty, use the shared `.Rprofile` below instead.

**Install a LaTeX distribution and a LaTeX editor.** If you don't already have a LaTeX distribution installed, install [TeX Live](https://www.tug.org/texlive/). If you don't already have a LaTeX editor, install [Visual Studio Code and LaTeX Workshop](https://mathjiajia.github.io/vscode-and-latex/).

**Generate an SSH key.** Generate an SSH key with a passphrase and set up your MacOS Keychain to cache your passphrase by following [these instructions](https://github.com/Katsevich-Lab/lab-resources/wiki/Generate-an-SSH-key).

**Set up SSH access to GitHub** by following [these instructions](https://github.com/Katsevich-Lab/lab-resources/wiki/Set-up-SSH-access-to-GitHub). 

**Install and set up git.** If you haven't already, install and set up git by following [these instructions](https://kbroman.org/github_tutorial/pages/first_time.html).

**Clone relevant repositories** onto your local machine by navigating in the Terminal to the directory where you'd like code to be and running commands like 
```
git clone git@github.com:Katsevich-Lab/symcrt-project.git
```

</details>


# Set up PARCC Betty

<details>
    <summary>[Click to expand]</summary>

**Confirm access.** Gene must add your PennKey to the lab's Betty compute and VAST storage allocations in [ColdFront](https://parcc.upenn.edu/training/faculty-info/coldfront/). PARCC says new accounts and memberships can take up to an hour to propagate. You need both login/compute access and permission to the lab's project storage. If you cannot log in or read the expected data directories, contact Gene rather than using someone else's account.

**Log in.** Connect to Penn GlobalProtect VPN when off campus, then follow [PARCC's Betty login instructions](https://parcc.upenn.edu/training/getting-started/logging-in/). One supported route is:

```sh
kinit <PennKey>@UPENN.EDU
ssh <PennKey>@login.betty.parcc.upenn.edu
```

The login node is for editing, inspecting files, and submitting jobs. Use Slurm (`srun`, `salloc`, or `sbatch`) for computation; `qlogin` and `qsub` were HPC3 commands and do not apply on Betty. See [PARCC's Slurm guide](https://parcc.upenn.edu/training/slurm/).

**Find the lab data.** The lab's VAST allocation is `/vast/projects/ekatsevi/wharton`. Project-generated data live in `data/projects/`; shared imported datasets live in `data/external/`. Use the directories you have been granted access to. If you want the familiar `~/data` shortcut and do not already have a directory with that name, run:

```sh
ln -s /vast/projects/ekatsevi/wharton/data ~/data
mkdir -p ~/code
```

Keep your Git clones in `~/code`; clone only repositories relevant to your work. Do not copy repositories from HPC3 just to preserve old checkout state.

**Use the shared lab configuration.** The files in `/vast/projects/ekatsevi/wharton/config/` contain the Betty-specific paths and Nextflow settings. Their source is version-controlled in [`lab-resources/betty-config`](https://github.com/Katsevich-Lab/lab-resources/tree/main/betty-config); Gene updates the shared Betty checkout after changes are pushed. Inspect any existing dotfiles before creating these links; `ln -s` will refuse to replace them. Do **not** link to Gene's private home directory or copy his `.bashrc`.

```sh
mkdir -p ~/.nextflow
ln -s /vast/projects/ekatsevi/wharton/config/.research_config ~/.research_config
ln -s /vast/projects/ekatsevi/wharton/config/.inputrc ~/.inputrc
ln -s /vast/projects/ekatsevi/wharton/config/.Rprofile ~/.Rprofile
ln -s /vast/projects/ekatsevi/wharton/config/.Renviron ~/.Renviron
ln -s /vast/projects/ekatsevi/wharton/config/nextflow.config ~/.nextflow/config
```

For Bash, the default `~/.bashrc` already sources `~/.bash_aliases`. If you do not have that file, link it to the shared lab fragment to load the data-path variables from `~/.research_config` into interactive shells:

```sh
ln -s /vast/projects/ekatsevi/wharton/config/.bash_aliases ~/.bash_aliases
```

If you already have a `~/.bash_aliases`, keep it and add `. /vast/projects/ekatsevi/wharton/config/.bash_aliases` on a new line there. Keep your existing `.bashrc` and login startup files. Open a new terminal after setup. Batch scripts should explicitly source `~/.research_config` when needed and load their required modules; they should not rely on interactive `.bashrc` startup. If you previously linked to `config/inputrc` or `config/Renviron.shared`, update those links to the dotted filenames above after inspecting them.

To propose a change to shared configuration, edit `betty-config/` in your own clone of `lab-resources` and push the change for review. Do not edit the shared Betty checkout directly or add credentials to these files.

The shared `.inputrc` enables prefix search through command history in Bash and other GNU Readline shells. The shared `.Renviron` expands `${USER}` so each person has a **separate** renv cache at `/vast/projects/ekatsevi/wharton/renv-cache-<PennKey>`. The Nextflow config similarly gives each user a separate VAST work directory. Neither setting points to Gene's private cache or work directory.

**Set up Git and software in your own account.** Set your own Git name and email with `git config --global user.name "Your Name"` and `git config --global user.email "you@example.edu"`. [Register your own SSH key with GitHub](https://github.com/Katsevich-Lab/lab-resources/wiki/Set-up-SSH-access-to-GitHub) and verify with `ssh -T git@github.com`. Use `module spider r` to inspect the available R modules; the current shared Nextflow config uses `arch/zen4` and `r/4.5.2`. Load the architecture module on its own line before loading R. Install your own Nextflow executable if you use Nextflow, following the [official installation instructions](https://www.nextflow.io/docs/latest/install.html), and check `nextflow -version`.

**Run a small test on a compute node** before a real pipeline. Check that you can read the needed data and write in your assigned project directory. Load the modules on separate lines, then check that the renv path resolves to your username:

```sh
module load arch/zen4
module load r/4.5.2
Rscript -e 'cat(Sys.getenv("RENV_PATHS_CACHE"), "\n")'
```

Nextflow's `standard` profile submits tasks through Slurm; use its `local` profile only inside a Slurm allocation. If anything is denied, report the exact path and command to Gene.

</details>
