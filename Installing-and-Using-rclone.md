# Installing `rclone`

Before using `rclone` for the first time, you must set up one or more *remotes* (cloud locations). For our lab, you'll need to set up Box as a remote. To do so, type `rclone config` and follow the instructions (see [this video](https://www.youtube.com/watch?v=vPs9K_VC-lg) for a walkthrough). To configure `rclone` on a computer cluster, it is easiest to first do so on your local machine and then directly copy the file `~/.config/rclone/rclone.conf` from your local machine to the cluster. Just make sure you don't accidentally share this file with anyone, as it contains your login credentials. 

# Using `rclone`

The main `rclone` commands are [`copy`](https://rclone.org/commands/rclone_copy/) and [`sync`](https://rclone.org/commands/rclone_sync/). For example,

`rclone copy -v sceptre Box:data/projects/sceptre`

copies the contents of the local `sceptre` directory to its corresponding location on Box (the `-v` flag is for verbose output, useful for tracking progress). Note that `sync` makes the destination look identical to the source (including deleting any files in the destination not present in the source), whereas `copy` does not. In this sense, `copy` is safer.

`rclone` can be called either directly from the command line (as one usually does with `git`) or integrated into a script. It's a good idea to include a call to `rclone` at the end of every raw data download script; see e.g. lines 103-107 [here](https://github.com/Katsevich-Lab/import-schraivogel-2020/blob/main/download_schraivogel_2020.R).