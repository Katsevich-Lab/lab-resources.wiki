# Synchronizing code

All code artifacts are version-controlled via `git` and synchronized to GitHub. See [this tutorial](https://kbroman.org/github_tutorial/) if you need to brush up on `git` and GitHub.

# Synchronizing data

Just like code is synchronized to the cloud (GitHub) using `git`, data is synchronized to the cloud (HPCC) using the command-line tool `rsync`. In order to push a file from local to HPCC, type the following command:

```
rsync -avP $LOCAL_DIR_NAME $REMOTE_DIR_NAME
``` 
Here, `LOCAL_DIR_NAME` and `REMOTE_DIR_NAME` are defined in your config file. In order to pull a file from HPCC to local, simply reverse the order of the source and target: 
```
rsync -avP $REMOTE_DIR_NAME $LOCAL_DIR_NAME
```
See this [video tutorial](https://www.youtube.com/watch?v=qE77MbDnljA) if you'd like to learn more about `rsync`.

Each data artifact should map to a location on HPCC, and updates to data artifacts on any local machine should regularly be synced to HPCC. Furthermore, data artifacts should travel between machines and between lab members only via HPCC. For example, if you want to move a data artifact from machine 1 to machine 2, first push the data from machine 1 to HPCC and then pull the data from HPCC to machine 2. There should be no direct copying of data between machines (e.g. via `scp`) or direct exchange of data between lab members (e.g. via Slack or email).

