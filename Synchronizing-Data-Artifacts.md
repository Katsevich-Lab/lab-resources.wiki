Just like code is synchronized to the cloud (Github) using `git`, data is synchronized to the cloud (Box) using `rclone`. `rclone` is a command-line tool that allows pushing and pulling from any cloud data source, including Box as well as many others. 

# Principles of data synchronization

Each data artifact should map to a location on Box, and updates to data artifacts on any local machine should regularly be synced to Box. Furthermore, data artifacts should travel between machines and between lab members only via Box. For example, if you want to move a data artifact from machine 1 to machine 2, first push the data from machine 1 to Box and then pull the data from Box to machine 2. There should be no direct copying of data between machines (e.g. via `scp`) or direct exchange of data between lab members (e.g. via Slack or email).

# Using `rclone`

