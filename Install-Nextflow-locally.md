Check whether you have Java version 17 or higher installed via
```
java -version
```
If not, install a supported JDK before installing Nextflow; see the [Nextflow installation requirements](https://www.nextflow.io/docs/latest/install.html).

Next, type the following commands in the Terminal to get Nextflow set up:
```
cd ~
mkdir bin
cd bin
curl -s https://get.nextflow.io/ | bash
```

In addition, add the following line to your local `~/.bash_profile`:
```export PATH="$HOME/bin:$PATH"```

Finally, either restart your Terminal window or source your `.bash_profile`:
```source ~/.bash_profile```

To check whether you’ve installed Nextflow properly, you can type `nextflow run hello` to run a small “Hello World” pipeline.

Note for PARCC Betty: install your own Nextflow executable, then link `~/.nextflow/config` to `/vast/projects/ekatsevi/wharton/config/nextflow.config` as described in [Getting Started](https://github.com/Katsevich-Lab/lab-resources/wiki/Getting-Started#set-up-parcc-betty). Do not use this Betty/Slurm config for runs on your laptop. For current Java and installation requirements, check the [Nextflow documentation](https://www.nextflow.io/docs/latest/install.html).
