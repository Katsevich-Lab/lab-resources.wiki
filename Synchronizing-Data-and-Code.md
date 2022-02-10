# Synchronizing code

All code artifacts are version-controlled via `git` and synchronized to GitHub. See [this tutorial](https://kbroman.org/github_tutorial/) if you need to brush up on `git` and GitHub.

# Synchronizing data

Just like code is synchronized to the cloud (Github) using `git`, data is synchronized to the cloud (Box) using `rclone`. `rclone` is a command-line tool that allows pushing and pulling from any cloud data source, including Box as well as many others. Instructions for installing and using `rclone` are available [here](https://github.com/Katsevich-Lab/lab-resources/wiki/Installing-and-Using-rclone).

Each data artifact should map to a location on HPCC, and updates to data artifacts on any local machine should regularly be synced to HPCC. Furthermore, data artifacts should travel between machines and between lab members only via HPCC. For example, if you want to move a data artifact from machine 1 to machine 2, first push the data from machine 1 to HPCC and then pull the data from HPCC to machine 2. There should be no direct copying of data between machines (e.g. via `scp`) or direct exchange of data between lab members (e.g. via Slack or email).

