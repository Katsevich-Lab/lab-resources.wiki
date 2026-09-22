# Install Nextflow locally

Check the [current Nextflow installation requirements and instructions](https://docs.seqera.io/nextflow/install) first. Nextflow needs a compatible Java installation and Bash to run; your login shell may still be Bash or zsh. Check Java with `java -version`.

The official self-install method downloads `nextflow`, makes it executable, and places it in a directory on your `PATH`. For example:

```sh
curl -s https://get.nextflow.io | bash
chmod +x nextflow
mkdir -p "$HOME/.local/bin"
mv nextflow "$HOME/.local/bin/"
```

If `~/.local/bin` is not already on your `PATH`, add `export PATH="$HOME/.local/bin:$PATH"` to the startup file for **your** shell (for example, `~/.zshrc` for zsh, or the Bash startup file your terminal reads, such as `~/.bash_profile` or `~/.bashrc`), then open a new shell. Verify with `nextflow info`.

On PARCC Betty, install Nextflow in your own account and link `~/.nextflow/config` to the [shared Betty configuration](https://github.com/Katsevich-Lab/lab-resources/wiki/Getting-Started#set-up-parcc-betty). Do not use the Betty/Slurm config for runs on your laptop.
