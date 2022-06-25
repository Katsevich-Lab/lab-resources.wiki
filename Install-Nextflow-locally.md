Please type the following commands in the Terminal to get Nextflow set up:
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