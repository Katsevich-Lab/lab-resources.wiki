# Synchronizing code

All code artifacts are version-controlled via `git` and synchronized to GitHub. See [this tutorial](https://kbroman.org/github_tutorial/) if you need to brush up on `git` and GitHub. Be sure to use the SSH protocol when cloning a Github repository.

# Synchronizing data

Just like code is synchronized to the cloud (GitHub) using `git`, data is synchronized to the cloud (HPCC) using the command-line tool `rsync`. We've wrapped around `rsync` to create a command `hpcc` that works very similarly to `git` (see [.bash_profile](https://github.com/Katsevich-Lab/lab-resources/blob/main/sample-dir-structure-local/.bash_profile)). Once you have this `.bash_profile`, you'll be able to push and pull data directories with simple commands like
```
hpcc push SYMCRT
``` 
and
```
hpcc pull SYMCRT
``` 
Here, `SYMCRT` is an example of a data directory name, as defined in your config file. If you'd like to first see which files will be updated before actually doing the update, you can add the `dry-run` option at the end, e.g.
```
hpcc push SYMCRT --dry-run
``` 
or
```
hpcc pull SYMCRT --dry-run
``` 
Optionally, see this [video tutorial](https://www.youtube.com/watch?v=qE77MbDnljA) if you'd like to learn more about `rsync`.

Each data artifact should map to a location on HPCC, and updates to data artifacts on any local machine should regularly be synced to HPCC. Furthermore, data artifacts should travel between machines and between lab members only via HPCC. For example, if you want to move a data artifact from machine 1 to machine 2, first push the data from machine 1 to HPCC and then pull the data from HPCC to machine 2. There should be no direct copying of data between machines (e.g. via `scp`) or direct exchange of data between lab members (e.g. via Slack or email).

